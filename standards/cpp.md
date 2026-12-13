# C++ standards

The common defaults for the Commit Collective's C++ projects. Each project adopts them on its own terms and
keeps its own architecture, compilers, build flags and real-time rules.

## The templates

`templates/cpp/` holds three files. A project copies them to its root and owns them from then on.

| File | What it sets |
|---|---|
| `.clang-format` | LLVM style, four spaces, Allman braces, 120 columns, left-aligned pointers and references. Include blocks stay as written. |
| `.editorconfig` | UTF-8, a final newline, no trailing spaces outside Markdown, four spaces for C++, Python and CMake, two for shell, JSON and YAML. Line endings are left to git. |
| `.clang-tidy` | Selected analyzer, bugprone and performance checks, without the ones that only flag style. |

Change a copied file when the project needs it, and say what differs and from which revision of the templates
in the project's README. Compare with the templates when upgrading.

## Tools

The pin is LLVM 19.1.0, the same on every system and in CI. The MSVC library in current Visual Studio 2022 refuses
an older clang, so clang-tidy needs at least 19 to read Windows code. clang-format and clang-tidy come as Python
wheels (`pip install clang-format==19.1.0 clang-tidy==19.1.0`), so no system install or `PATH` change is needed. A
check takes the tool from an environment variable, or else tries each one on the `PATH` until one has the pinned
version. It prints the path and version it uses, and fails on a missing tool or another version.

## Commands

A project exposes the same five commands through `tools/quality.py`, in plain Python 3.

| Command | What it does |
|---|---|
| `format` | Rewrites the project's own tracked sources, nothing else. |
| `format-check` | Reports the differences and writes nothing. |
| `lint` | Runs clang-tidy on a build's compile database and lists files and lines. It takes the build directory. |
| `test` | Runs the project's tests. The README says what they need. |
| `check` | Runs every read-only check and the tests. A missing tool or a skipped target fails it. |

A project may add its own commands, such as a check of its module boundaries. Only first-party code is checked.
Generated files, SDKs, dependencies and build folders stay out.

## Adopting

1. Record the build and test results, and count the lint findings by check.
2. Commit the files and the commands. Show that bad formatting, a known lint finding and a missing tool fail.
3. Format the whole tree in one commit that changes nothing else. Run the tests again and check that a second
   pass changes nothing. List that commit in `.git-blame-ignore-revs` in the next commit.
4. Add the checks to CI. No required check starts red: fix what fails before it is required. A check that is
   turned off instead is a deliberate choice, listed with its reason in the configuration.
5. Fix the findings in their own commits, apart from the formatting.

## Real-time code

The audio callback does no allocation, takes no locks and never waits. A static scan cannot prove this. Test
the callback with an allocation guard, and measure missed deadlines on the target.
