| Table of Contents |
|-------------------|
| [Getting Started](#getting-started) |
| [Coding Style](#coding-style) |
| [Branching Information](#branching-information) |

# Coding Style #

* All block statements _must_ use braces (if/else, for, foreach, using, etc.)
  * Immediately nested usings do not need braces at the outer layers
* We use four spaces of indentation (no tabs).
* We use explicit types (no usages of `var`)
* We always specify the visibility, even if it's the default (i.e. private string _foo not string _foo). Visibility should be the first modifier (i.e. public abstract not abstract public).
* We avoid this. unless absolutely necessary.
* We use `_camelCase` for private fields and use readonly where possible. When used on static fields, readonly should come after static (i.e. static readonly not readonly static).
* Namespace imports should be specified at the top of the file, outside of namespace declarations and should be sorted alphabetically with the exception of `System.*` namespaces, which are placed first.
* We use language keywords instead of BCL types (i.e. `int`, `string`, `float` instead of `Int32`, `String`, `Single`, etc) for both type references as well as method calls (i.e. `int.Parse` instead of `Int32.Parse`).
* We use PascalCasing to name all our methods, properties, constant local variables, and static readonly fields.
* We use `nameof(...)` instead of `"..."` whenever possible and relevant.
* Fields should be specified at the top within type declarations.
[Top](#top)

# Branching information #

| Topic | Branch |
|-------|-------|
| Development | *rel/vs2017/post-rtw* |
| Build (No PRs) | *master* |

Past branches:
* rel/vs2017/rtw
[Top](#top)
