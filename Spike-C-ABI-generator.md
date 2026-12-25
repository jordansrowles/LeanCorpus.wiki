# Spike: C ABI generator

| | |
| --- | --- |
| **Question** | Can one general tool turn a .NET library into a C library? |
| **State** | In progress, December 2026. Working spike code, not a package. |
| **Answer so far** | Yes. The same generator built LeanCorpus and a small unrelated library. |
| **Issue** | [#210](https://github.com/jordansrowles/LeanCorpus/issues/210) |

This is the tool behind the [native C ABI spike](Spike-Native-C-ABI). You add a few attributes, and a Roslyn source generator writes the C functions, the header and a lock file that protects old callers. Native AOT then compiles it all into an ordinary native library.

Nothing in the generator or its support code mentions LeanCorpus. They come to 1,227 lines. The LeanCorpus part is 201 lines.

The names on this page are from the spike and could change.

## A small example

Take an ordinary .NET library that knows nothing about C:

```csharp
public enum Diet { Plants, Meat, Both }

public sealed class CageLockedException(string message) : Exception(message);

public sealed class Animal(string name, Diet diet)
{
    public string Name { get; } = name;
    public Diet Diet { get; set; } = diet;
    public void Release() => throw new CageLockedException($"The cage of {Name} is locked.");
}
```

In a separate project, say what to export:

```csharp
[assembly: NativeLibrary("zoo")]
[assembly: NativeStatusMap(typeof(CageLockedException), 100, "cage_locked")]
[assembly: NativeProject(typeof(Animal), "zoo_animal")]
```

Those three lines generate functions like these:

```c
int32_t zoo_animal_new(const char* name, size_t name_len, zoo_diet diet, zoo_animal** result, zoo_error** error);
int32_t zoo_animal_get_name(zoo_animal* self, zoo_buffer* result, zoo_error** error);
int32_t zoo_animal_release(zoo_animal* self, zoo_error** error);
```

Which a C program can use without .NET installed:

```c
#include <stdio.h>
#include "zoo.h"

int main(void) {
    zoo_animal* bear = NULL;
    zoo_error* error = NULL;

    zoo_animal_new("Bear", ZOO_NTS, ZOO_DIET_BOTH, &bear, &error);

    if (zoo_animal_release(bear, &error) == ZOO_STATUS_CAGE_LOCKED) {
        zoo_buffer message;
        zoo_error_message(error, &message, NULL);
        printf("%.*s\n", (int)message.len, message.data);
        zoo_buffer_free(&message, NULL);
        zoo_free(error, NULL);
    }

    zoo_free(bear, NULL);
    return 0;
}
```

It prints `The cage of Bear is locked.` The whole library is about 1.4 MB.

## The attributes

| Attribute | Goes on | What it does |
| --- | --- | --- |
| `NativeLibrary` | Assembly | Names the library and sets the prefix for every C name |
| `NativeProject` | Assembly, once per type | Exports a type's constructors, properties and methods |
| `NativeProjectAssembly` | Assembly | Exports every public type of a library, apart from the namespaces you leave out |
| `NativeExport` | Static method | Exports a method you wrote, under a fixed C name |
| `NativeStruct` | Struct | Passes a struct by value |
| `NativeHandle` | Class | Gives one of your own classes a C handle type |
| `NativeStatusMap` | Assembly, once per exception | Gives an exception type its own status code |

### Choosing what to export

`Only` limits a type to the members you name, where `"new"` means its constructors. `ClosedBy` names the function that must be used to close an object.

```csharp
[assembly: NativeProject(typeof(TextField), "lc_text_field", Only = ["new"])]
[assembly: NativeProject(typeof(LeanCorpusIndexHandle), "lc_index",
    Only = ["Open", "Exists", "Commit", "Refresh", "Path", "Mode"], ClosedBy = "lc_index_close")]
```

The attributes sit in the export project and not on the library's own classes. The library stays free of them, and you can export one you did not write.

### Writing a function by hand

Some calls need a different shape in C. Write a normal static method and the generator does the rest:

```csharp
/// <summary>A point that is passed in arrays, so it can never change.</summary>
[NativeStruct("zoo_point")] internal struct Point { public int X; public int Y; }

/// <summary>Measures a walk past every point.</summary>
[NativeExport("zoo_walk")]
public static double Walk(ReadOnlySpan<Point> path) { ... }
```

```c
int32_t zoo_walk(const zoo_point* path, size_t path_count, double* result, zoo_error** error);
```

## How .NET types cross into C

| .NET | C |
| --- | --- |
| Numbers and `bool` | The matching fixed-size type |
| `string` going in | Pointer and length. Pass `ZOO_NTS` as the length for normal C text. |
| `string` coming out | A buffer that the caller frees |
| Class | A handle |
| Enum | A 32-bit number with named values |
| Span or array of simple values | Pointer and count |
| `IReadOnlyList<T>` coming out | A list handle, with functions for its count and items |
| `TimeSpan` | Whole microseconds |
| `CancellationToken` | A cancel handle, which can be triggered from another thread |
| Tuple coming out | One result for each part, under its own name |
| Exception | A status code, and an error object with the message |

A member that cannot cross is skipped when exporting a whole type, and listed in a report with the reason. If you wrote the function yourself, the build fails instead.

## The rules it follows

- **Every function returns a status.** Results come back through pointers, and the last argument is always an optional error.
- **Handles are checked on every call.** Using one that was freed, or that belongs to another type, returns an error instead of crashing.
- **Overloads are named by their parameters,** such as `lc_phrase_query_new_with_field_slop_terms`. Adding another one never renames the first.
- **Documentation comes along.** XML comments become comments in the header.
- **Leaks can be tested.** A function returns the number of live handles.

## The lock file

The generator checks every build against `native-abi.lock`, which ties each C function to its .NET member:

```text
zoo_diet       T:Zoo.Diet             enum int32_t PLANTS=0 MEAT=1 BOTH=2
zoo_point      S:zoo_point            struct fixed size=8 align=4 x:int32_t@0 y:int32_t@4
zoo_animal_release  M:Zoo.Animal.Release  int32_t zoo_animal_release(zoo_animal* self, zoo_error** error)
```

Breaking an old caller fails the build. Adding something gives a warning, until you accept the new lock file.

Structs come in two kinds:

- **Fixed** structs can never change, because callers keep arrays of them.
- **Sized** structs start with their own size, so fields can be added at the end. Old programs with a new library work, and so do new programs with an old one.

```csharp
[NativeStruct("zoo_stats", Sized = true)]
internal struct Stats { public uint StructSize; public int Count; public long Food; }
```

18 kinds of change were tested. The [C ABI page](Spike-Native-C-ABI#keeping-old-programs-working) lists what each one does.

## What it cannot do yet

- Dictionaries, lists of tuples, callbacks, generics, `async`, and `ref` or `out` parameters.
- Tell who owns a returned object. It assumes that methods hand ownership over and properties only lend, which has to be checked for each type.
- Notice a change of meaning, such as new units or a new default.

## Could it become a package?

The code is general enough. It would still need:

- A name, a NuGet package and documentation
- Its own tests, instead of borrowing the LeanCorpus ones
- Windows, macOS and Arm, as only 64-bit Linux has been tried
- Faster builds, because it redoes all its work after every change
- A setting for where the XML documentation is, which is fixed in the code today

It would start as an incubating project under [Governance](Governance), with no promise to publish. That is not decided.
