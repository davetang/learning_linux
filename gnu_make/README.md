## Table of Contents

- [README](#readme)
  - [Basics](#basics)
    - [Rules](#rules)
  - [.PHONY](#phony)
  - [Variable assignment](#variable-assignment)
  - [Built-in functions](#built-in-functions)
  - [Command-line arguments](#command-line-arguments)
  - [Notes](#notes)
    - [Symlinks](#symlinks)

# README

Playing around with [GNU Make](https://www.gnu.org/software/make/).

```bash
mkdir data; for i in {1..4}; do echo ${i} > data/${i}.fa; done
```

## Basics

GNU `make` defines a language for describing the relationships between files. Using `make` makes you think about each component and how they fit together.

Rules are used to define relationships and consists of three parts: 1. the target, 2. its prerequisites, and 3. the command(s) to execute:

```
target: prereq1 prereq2
<tab>commands
```

The _target_ is the file to create and the _prerequisites_ or _dependents_ are the files that must exist before the target can be built. The _commands_ are the actual shell commands that will create the target from the prerequisites. If a prerequisite has an associated rule, `make` will update that first.

For multiple targets, see <https://github.com/davetang/learning_linux/blob/main/gnu_make/multi_target/Makefile>.

### Rules

A rule defines a target and its prerequisites (if any). There are a number of different kinds of rules:

1. _Explicit rules_ indicate a specific target to be updated and is the most common type of rule
2. _Pattern rules_ use wildcards instead of explicit filenames; they allow `make` to apply the rule any time a target file matching the pattern needs to be updated.
3. _Implicit rules_ are either pattern rules or suffix rules found in the rules database built into Make.
4. _Static pattern rules_ are like regular pattern rules except they apply only to a specific list of target files.

There are also _suffix rules_ but they are considered obsolete and have been replaced by pattern rules, which are clearer and more general.

For a demo on explicit and implicit rules, see <https://github.com/davetang/learning_linux/blob/main/gnu_make/rules/Makefile>.

## .PHONY

From [SO](https://stackoverflow.com/questions/2145590/what-is-the-purpose-of-phony-in-a-makefile):

By default, Makefile targets are "file targets" - they are used to build files from other files. Make assumes its target is a file, and this makes writing Makefiles relatively easy:

```makefile
foo: bar
	create_one_from_the_other foo bar
```

However, sometimes you want your Makefile to run commands that do not represent physical files in the file system. Good examples for this are the common targets "clean" and "all". Chances are this isn't the case, but you may potentially have a file named clean in your main directory. In such a case Make will be confused because by default the clean target would be associated with this file and Make will only run it when the file doesn't appear to be up-to-date with regards to its dependencies.

These special targets are called phony and you can explicitly tell Make they're not associated with files, e.g.:

```makefile
.PHONY: clean
clean:
	rm -rf *.o
```

Now `make clean` will run as expected even if you do have a file named clean.

In terms of Make, a phony target is simply a target that is **always out-of-date**, so whenever you ask make <phony_target>, it will run, independent from the state of the file system. Some common make targets that are often phony are: all, install, clean, distclean, TAGS, info, check.

See <https://github.com/davetang/learning_linux/blob/main/gnu_make/phony/Makefile> for a demo.

## Variable assignment

[What is the
difference?](https://stackoverflow.com/questions/448910/what-is-the-difference-between-the-gnu-makefile-variable-assignments-a) between:

1. VARIABLE = value

> Lazy set: Normal setting of a variable, but any other variables mentioned with the `value` field are recursively expanded with their value at the point at which the variable is used, not the one it had when it was declared.

```makefile
HELLO = world
HELLO_WORLD = $(HELLO) world!

# This echoes "world world!"
echo $(HELLO_WORLD)

HELLO = hello

# This echoes "hello world!"
echo $(HELLO_WORLD)
```

2. VARIABLE ?= value

> Immediate set: Setting of a variable with simple expansion of the values inside - values within it are expanded at declaration time.

3. VARIABLE := value

> Lazy set if absent: Setting of a variable only if it does not have a value. `value` is always evaluated when `VARIABLE` is accessed.

```makefile
HELLO = world
HELLO_WORLD := $(HELLO) world!

# This echoes "world world!"
echo $(HELLO_WORLD)

HELLO = hello

# Still echoes "world world!"
echo $(HELLO_WORLD)

HELLO_WORLD := $(HELLO) world!

# This echoes "hello world!"
echo $(HELLO_WORLD)
```

4. VARIABLE += value

> Append: Appending the supplied value to the existing value (or setting to that value if the variable didn't exist)

```makefile
HELLO_WORLD = hello
HELLO_WORLD += world!

# This echoes "hello world!"
echo $(HELLO_WORLD)
```

See <https://github.com/davetang/learning_linux/blob/main/gnu_make/assignment/Makefile> for a demo.

## Built-in functions

GNU Make has a whole bunch of built-in functions that are useful for text processing and control functions that you can call inside Makefiles; they expand to strings before recipes are executed.

See <https://github.com/davetang/learning_linux/blob/main/gnu_make/functions/Makefile> for a demo on some built-in functions.

## Command-line arguments

`make` accepts a number of command-line flags that change how it walks the dependency graph and runs recipes. The flags below are the ones most worth knowing; the full list is in `man make` or via `make --help`.

A useful combination for real workloads:

```bash
make -j4 -O -k all 2>&1 | tee results/run.log
```

This runs up to four recipes in parallel, keeps the interleaved output readable, doesn't stop on the first failure, and captures both stdout and stderr to a log file.

| Flag | Long form | What it does | When it's useful |
| --- | --- | --- | --- |
| `-j [N]` | `--jobs[=N]` | Run up to `N` recipes in parallel. With no `N`, Make runs as many jobs as possible. | Anything CPU- or I/O-bound with independent targets — the single biggest speed-up Make offers. Make sure prerequisites are declared correctly or parallel builds will race. |
| `-O[type]` | `--output-sync[=type]` | Group the output of each recipe so parallel jobs don't interleave line-by-line. `type` is one of `none`, `line`, `target` (default), `recurse`. | Whenever you use `-j`. Without it, parallel logs are nearly impossible to read. |
| `-k` | `--keep-going` | Keep building unrelated targets after a recipe fails, instead of stopping at the first error. | Long batch runs where you want to see *all* failures in one pass rather than fixing them one at a time. |
| `-n` | `--dry-run` | Print the commands Make *would* run without executing them. | Sanity-checking a Makefile before running it, or generating a command list to pipe elsewhere (e.g. `make2graph`). |
| `-B` | `--always-make` | Treat every target as out-of-date and rebuild unconditionally. | Forcing a clean rebuild without writing a `clean` target, or when you've changed something Make can't detect (e.g. an environment variable a recipe depends on). |
| `-d` | `--debug` | Print verbose debug info about which rules fire, which prerequisites are considered, and why targets are (or aren't) rebuilt. | Figuring out *why* Make is rebuilding something — or refusing to. Pair with `-n` to inspect without running. |
| `-C dir` | `--directory=dir` | `cd` into `dir` before reading the Makefile. | Running a sub-project's Makefile from elsewhere, e.g. `make -C functions`. |
| `-f file` | `--file=file` | Use `file` as the Makefile instead of the default (`Makefile`, `makefile`, `GNUmakefile`). | Keeping multiple Makefiles in one directory, or naming them descriptively. |
| `-s` | `--silent` | Suppress echoing of recipe commands (same effect as prefixing every recipe line with `@`). | Cleaner output when you only care about the program's own messages. |
| `-i` | `--ignore-errors` | Ignore non-zero exit codes from recipes. | Rarely a good idea, but occasionally useful for cleanup targets where failures are expected. |
| `-p` | `--print-data-base` | Print Make's internal database (variables, rules, implicit rules) after parsing. | Discovering what implicit rules and variables are in scope; pair with `-n` to avoid running anything. |

Notes on `-j` and `-O` together:

- `-O target` (the default when `-O` is given without a value) prints each recipe's output as a single block once it finishes — the most readable mode for typical builds.
- `-O line` synchronizes at line granularity: each line a recipe writes is emitted atomically, so parallel jobs can't garble a single line, but you see lines as recipes produce them rather than waiting for the whole target to finish. Useful for long-running recipes where you want progress in real time.
- `-O none` is the legacy interleaved behaviour and is almost never what you want with `-j`.

`-k` interacts with `-j`: failed targets and anything that depends on them are skipped, but other independent branches of the dependency graph keep going. Make still exits with a non-zero status at the end so CI catches the failure.

## Notes

When using `$` in a Makefile, it might be processed as a special character, e.g., Make might interpret it as a variable. Therefore, use `$$` instead.

### Symlinks

When the target is a symlink, Make does not look at the mtime of the symlink but rather, it looks at the mtime of the linked file. Therefore, if your Makefile (or dependency) has a more recent mtime, this step will always run until the linked file is updated with a more recent mtime.

See <https://github.com/davetang/learning_linux/blob/main/gnu_make/symlink/Makefile> for a simple demo.
