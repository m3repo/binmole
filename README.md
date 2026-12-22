# binMole

*binMole — formerly mapScope. Renamed in December 2026; settings, sessions and the licence agreement move over automatically on first start. Releases up to 0.7.0 Beta 1 are still named mapScope.*

**See what is inside your Delphi executable.**

<!-- Animierter Screenshot (GIF, ca. 53 s, Schleife; Szene binmole-source\docs\release.m3scene): Übersicht, Units, Symbole mit Hexdump, Maschinencode mit Pascal-Zeilen, Generics, Delphi-Klasse, Icon, String-Tabelle -->
![binMole: overview of a map, units and symbols, bytes in the hex dump, machine code with Pascal source lines, generics report, a class with its instance size, icon and string resources](docs/img/binmole-tour.gif)

binMole reads the detailed `.map` file that the Delphi linker writes next to your EXE, DLL or BPL and shows where the bytes go: segments, units, classes, methods, resources — with sizes, charts and a hex dump of the actual executable. **Includes an in-depth analysis of generics and RTTI**.

> **Public beta.** binMole is free to use. Features may still change; feedback and bug reports are welcome (see [Issues](../../issues)). It has been tested with map files from Delphi 12. If something looks wrong with another Delphi version, please open an issue and attach the .map and EXE of a small demo project as a ZIP file.

## What it does

- **Structure tree** — segments → unit contributions → symbols, units → classes and methods, resources by type, plus reports.
- **Pages with numbers and charts** — overview, every segment, unit, symbol and resource has its own page with sizes and links.
- **Hex dump of the real executable** — select a unit or symbol and its bytes are highlighted; click a byte to see which symbol it belongs to.
- **Binary search** — find text, numbers and byte sequences in the executable.
- **Machine code** — the disassembly of each routine, with the Pascal source lines above it; compare two instantiations of a generic method.
- **Executables without a map** — headers, sections, imports, Delphi units and classes with their instance sizes, straight from any EXE, DLL or BPL.
- **Resources** — preview images, icons and SVG, read string tables and Delphi forms, decode version information and manifest.
- **Reports** — what generics cost you, how much type information (VMT/RTTI) is in your binary.
- **Before/after comparison** — keep a baseline, rebuild, and see which units, symbols, imports, classes and resources changed.
- **AI agents** — an MCP server and a skill for Claude and other agents: units, symbols, generics, resources and machine code as tables and pages, and "show me" brings the place up in the window.

## Download

**[Download from Releases](../../releases)** — during the beta, releases are marked as pre-release. binMole is portable: a signed EXE in a ZIP file — no installer, no setup. Unzip and run. More about binMole, with screenshots: [smart-software-tools.com/binmole](https://smart-software-tools.com/binmole/).

**Claude Desktop:** `binMole-<version>.mcpb` from the same release installs binMole as an extension — ask Claude why your Delphi executable is so large, and say "show me the largest unit" to see it in the binMole window. See [AI agents](docs/manual.md#ai-agents-mcp-server-and-skill).

## Quick start

1. In Delphi, open **Project → Options → Building → Delphi Compiler → Linking** and set **Map file** to **Detailed**. Build your project.
2. Start binMole and open the `.map` file (**File → Open**, Ctrl+O), or drag the `.map` — or the EXE itself — onto the window.
3. Browse the tree on the left. Keep the EXE next to the `.map` to get the hex dump.

The [manual](docs/manual.md) explains the rest — it is also [online on the website](https://smart-software-tools.com/binmole/manual/).

## Good to know

- **Offline.** binMole does not import a single networking DLL — no telemetry, no update checks. Every release is checked against a baseline of its imports before it is signed.
- binMole only reads the `.map` file and the executable. It never changes them, and it does not lock the EXE — you can rebuild while binMole is open and press F5 to reload.
- Record sizes are not in a `.map` file (it has no type information). What you get are exact unit contributions per segment and approximate symbol sizes (distance to the next symbol). The instance size of a class comes from the executable.
- Machine code is shown for 32-bit executables; 64-bit support for the disassembler follows after 1.0. Map files from Delphi 12 and 13 are tested regularly, older versions less so.

## Support binMole

If binMole is useful to you, a ⭐ **star** on this repository or a mention to a colleague helps a lot — that is how others find it. Thank you!

## More tools

binMole is one of the [Smart Software Tools](https://smart-software-tools.com/) — the website lists the other tools by the same author, such as pdfMole and mdVü.

## License

Free to use; redistribution of the unmodified program is allowed. See [LICENSE.md](LICENSE.md); third-party components are listed there as well. The source code of binMole is not published.
