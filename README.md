# SCICompanion

SCI Companion - a complete IDE for Sierra SCI games (SCI0 to SCI1.1)

## What's new in 4.0.0

This release focuses on the compiler and decompiler, on stability, and on
modernizing the build. Broad highlights since the previous release:

* **A command-line tool, `scic.exe`.**
* **Pic images from the command line.** `scic pic list` shows the cels and
  the palette use of each VGA pic (SCI1.1 and SCI2). `scic pic export`
  writes the cels as 8-bit BMP files whose pixels are the palette entries
  of the game, with a `.toml` file of the facts of each pic, so that
  another tool can change the images. `scic pic import` puts the changed
  images back and writes each pic as a patch file; an SCI2 pic keeps all
  its other bytes.
* **Views from the command line.** `scic view list` shows the loops, the
  cels and the palette use of each view of SCI1.1 and SCI2.
  `scic view export` writes each cel as an 8-bit BMP file whose pixels are
  the palette entries of the game, with a `.toml` file of the facts of
  each view. `scic view import` puts the changed images back and writes
  each view as a patch file; the view changes in place, so the bytes that
  SCI Companion does not change stay as Sierra wrote them. A sprite can get
  new transparent pixels, and with `--in-dir` a new cel size and placement
  (for example an outline around it); each such change is a warning, and
  `--preserve-shape` makes it an error. `scic view add`
  makes a new view from files of the same form, and writes it as a patch
  file. `scic view remove` takes views out of the game: each copy, or only
  the patch files.
  `scic view palette` changes the
  palette of views of SCI1.1 and SCI2 in place, and writes each view as a
  patch file: new colours for a range of palette entries, from the colour
  table of a BMP file, or no "used" mark for a range of entries, so that a
  view does not put its own colours over the new colours of a pic.
* **Patch files of SCI2 pics that the game can read.** A pic of an SCI2
  game that is saved as a patch file (`.p56`) gets the 4-byte header of
  Sierra's own SCI2 pic patches. Before, it got the 26-byte header of an
  SCI1.1 pic, and ScummVM read the pic from the wrong offset.
* **Sierra's later view and palette patch files load.** The view patches
  (`.v56`) of Gabriel Knight 2, Lighthouse, Phantasmagoria 1 and 2 and
  Police Quest: SWAT start with `80 84` and a file name, and the palette
  patches (`.pal`) of Phantasmagoria 2 start with `8B 80`. SCI Companion
  now finds the data after the header, as Sierra's interpreters do.
* **A saved pic keeps the lines that go off the picture.** A line or a pen
  pattern that ends above or to the left of the picture (a negative
  coordinate) stays the same when SCI Companion saves the pic. Before, the
  save moved the end of the line, or the pic lost the drawing commands
  after it (for example pic 19 of Space Quest 3 and pic 112 of Space
  Quest 5).
* **A new decompiler engine.**
* **Decompiled scripts compiles to the same bytecode.**
* **Fixed incorrect bytecode output.**
* **Eliminated most `asm` fallbacks in the decompiler.** Now, only bad bytecode
  will produce `asm`, rather than bugs in the decompiler.
* **Faster whole-game decompiles.** No more multi-pass decompiles.
* **Improved decompilation output.** The reconstructed source is more idiomatic
  and follows the "golden" decompilations from
  [sluicebox's SCI tools](https://github.com/sluicebox/sci-tools) much more
  closely (control-flow shapes, expressions and comparisons).
* **Decompiles games that have no selector table** (such as the floppy Laura
  Bow 2). Each selector gets a numbered name, sel_<number>.
* **Decompiles known damaged scripts** (such as script 995 of Hoyle 3, whose
  resource is cut short). The decompile reads up to the end of the data, and a
  warning at the top of the source tells what is missing. A branch that
  Sierra's compiler made by mistake (such as in script 40 of Conquests of
  Camelot) is left out, also with a warning. So is an export that points
  outside the code of its script (such as exports 6 to 29 of script 0 of
  Codename: ICEMAN), not given an empty procedure. The bad target that
  Sierra's compiler gave to the test of an empty last clause (such as in
  script 202 of Police Quest 3) no longer becomes the number -17747: the
  clause is empty, so the decompile goes on to the next instruction, with a
  warning and a `COMPILER BUG` comment. A branch that a patch of a game
  sends to code outside its function (such as the new `init` methods of
  the King's Quest IV patch that go on into the old ones) makes the
  decompile read that code as the tail of the function, also with a
  warning. To see such functions as asm instead, turn on "Decompile bad
  branches as asm" in the preferences, or give `--bad-branch asm` to
  `scic script decompile`.
* **Statement groups in expressions.** `((= a 1) (b c:))` is two or more
  statements in parentheses, whose value is the value of the last one. Sierra's
  1993 compiler accepted it (Pepper's Adventures in Time uses it), and the
  decompiler now writes it where the code has one.
* **The template games are compiled from their current sources.** A new
  game starts with the scripts that its `src` folder holds.
* **Better compile warning/error messages.**
* **Fixed some crashes on bad or corrupt data.** 
* **Fixed some deadlocks and race conditions.**
* **Fixed some use-after-free bugs and memory leaks.**
* **Fixed other crash conditions** surfaced by static analysis and sanitizers.
* **Atomic file saving.** 
* **Removed legacy SCI Studio script syntax.** Scripts now use SCI Companion's
  Sierra-style syntax only.
* **Modern build tools.** The project now builds with the Visual Studio 2022
  toolset (v143), and uses standard C++17 facilities such as `std::filesystem`.
* **More testing and continuous integration.** The unit-test suite runs by
  default and is much larger, with an integration-test harness and golden
  regression suites for both compiled bytecode and decompiler output. CI also
  runs an AddressSanitizer leg and MSVC static analysis (`/analyze`).
* **Updated dependencies.**
* **Removed SCI11+ extensions.** Language extensions that only run on the
  customized SCI11+ interpreter have been removed, because they do not work on a
  stock Sierra SCI interpreter. See the note below for details.

## Language extensions

The compiler supports a few keywords beyond Sierra's original syntax. Each
one is rewritten into ordinary code before generation and emits only bytecode
and kernel calls that a stock Sierra SCI interpreter runs, so scripts using
them still work on the original interpreters. They are always available; there
are no build-time feature switches.

* `&exists` - clearer optional-argument checks, as in `(if (&exists theX) ...)` instead of `(if (>= argc 1) ...)`.
* `foreach` - iterate an array or a Node-based collection (anything using the Node kernel calls and exposing `elements`): `(foreach val anArray ...)`. `val` need not be declared beforehand. `foreach` is a reserved word.
* `verbs` - a terse block that expands into a standard `doVerb` method. `verbs` is a reserved word.
* `&layout` - normally, class properties are defined in the order of the superclass, but some games flaunt this rule - perhaps the superclass was re-compiled after the class was compiled, creating stale bytecode. This syntax lets you override the order. (You shouldn't normally use this.)
* `&getpoly` - `(gRoom addObstacle: (&getpoly "Foo"))`, where `Foo` is a named polygon from the picture editor, expands into the `((Polygon new:) type: ... init: ... yourself:)` bytecode you would see when decompiling a Sierra original. Remove the room's `(include ___.shp)` line and add `(use Polygon)`.

Check out [the examples](examples.md) for a somewhat better explanation of the keywords.

A few non-syntax conveniences are also always on: friendlier `Display`
argument names when decompiling (`dsWIDTH` instead of `106`), extra vocab
sidebar previews, hexadecimal font-grid labels, and an optional "warn on
unused instances" compile check (in Preferences). There are also changes that
were never behind a switch, such as the *Shrinkwrap cel* menu item.

Kawa's variable-dereference operator (`*var`, the `LDM`/`STM` opcodes) has been
removed. Those opcodes exist only in Kawa's customized "SCI11+" interpreter,
not in any Sierra interpreter, so scripts using them would not run on an
original game. Use the `Memory` kernel call for raw memory access instead.

## Project Layout

- SCICompanion: the GUI entry point.
- SCICompanionCli: the CLI entry point.
- SCICompanionCore: holds the MFC-free code for resource handling, including the script compiler,
the script decompiler, and the resource formats. Both the CLI and GUI use this.
- SCICompanionLib: most functionality is implemented here, coupled to the GUI.

## Building

SCI Companion builds with **Visual Studio 2022** and the **v143** platform
toolset. You need:

* Visual Studio 2022 with the **Desktop development with C++** workload,
* the **MFC** component (the app and the GUI library are MFC),
* the **Windows 10 SDK** (10.0.26100 or later), and
* **vcpkg**: the vcpkg component of Visual Studio, or a vcpkg folder in the
  `VCPKG_ROOT` environment variable. The first build downloads the
  libraries of `vcpkg.json` (tl::expected, CLI11 and toml++).

Open `SCICompanion.sln` and build the **Release / Win32** configuration, or
build from a command prompt:

```
MSBuild.exe SCICompanion.sln -m -p:Configuration=Release -p:Platform=Win32
```

The unit tests live in the `UnitTests` project. Run them with
`UnitTests\RunTests.ps1` after building. The build also makes the
command-line tool, `Release\scic.exe`; `scic help` shows its commands.

## Licence

SCI Companion is licensed under the GNU General Public License, version 2 or
(at your option) any later version; see the root `LICENSE` file. The notices
for the third-party components it uses are under
`SCICompanion/Files/Licenses` and are distributed with the program.
