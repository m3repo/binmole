# binMole manual

*binMole was called mapScope until December 2026. Only the name changed: settings, sessions and saved links of mapScope are taken over on first start.*

binMole shows what is inside your Delphi executable. It reads the detailed `.map` file the linker writes next to your EXE, DLL or BPL and breaks the binary down into segments, units, classes, methods and resources — with exact sizes, charts, the machine code and the bytes themselves. Without a map it still reads the executable itself: headers, sections, imports, resources, and the units and classes of a Delphi binary. Use it to find out why an executable is as large as it is, what a library or a generic type really costs, and what changed between two builds.

**Key features**

- **Generics and RTTI report** — what generic types and their instantiations cost, and how much type information (VMT/RTTI) your binary carries.
- **Compare with a baseline** — keep the current map, rebuild, and see which units, segments, generics, imports, classes and resources changed.
- **Machine code** — the disassembly of each routine, with the Pascal source lines above it; compare the code of two generic instantiations.
- **Executables without a map** — headers, sections, imports, resources, Delphi units and classes with their instance sizes.
- **Resource browser** — string tables as text, images, icons and SVG as previews, Delphi forms as text, version information and manifest decoded.
- **Searchable hex view** — the bytes of the real executable, with text, number and byte-sequence search; selected items are highlighted.
- **URL-based navigation** — every item has its own link; back and forward work like in a browser, and links can be copied.

This manual covers what you need to work with binMole. It is deliberately short — most things explain themselves once a map is loaded.

- [Preparing your project](#preparing-your-project)
- [Opening a file](#opening-a-file)
- [The main window](#the-main-window)
- [The structure tree](#the-structure-tree)
- [Pages](#pages)
- [Machine code](#machine-code)
- [The hex dump](#the-hex-dump)
- [Searching](#searching)
- [Resources](#resources)
- [Reports](#reports)
- [Comparing two builds](#comparing-two-builds)
- [Resolving crash addresses](#resolving-crash-addresses)
- [Hex dump in its own window](#hex-dump-in-its-own-window)
- [Printing](#printing)
- [AI agents: MCP server and skill](#ai-agents-mcp-server-and-skill)
- [Keyboard shortcuts](#keyboard-shortcuts)
- [Limits](#limits)
- [Other vendors' executables](#other-vendors-executables)

## Preparing your project

binMole needs the **detailed** map file:

**Project → Options → Building → Delphi Compiler → Linking → Map file = Detailed**

Build the project. The linker writes `YourProject.map` next to `YourProject.exe`. binMole works with the map alone, but keep the executable next to it: then you also get the hex dump, resource previews, string tables and the machine code of each routine.

## Opening a file

- **File → Open** (Ctrl+O) and pick a `.map` file or an executable (`.exe`, `.dll`, `.bpl`, `.com`, `.ocx`, `.cpl`, `.scr`, `.sys`; the content counts, not the extension), or
- drag one onto the window — for a dragged EXE, DLL or BPL binMole takes the `.map` next to it if there is one, or
- pass it on the command line: `binMole.exe C:\Work\MyApp.map`.

An executable without a map shows what the file itself tells: the branches *Executable*, *Delphi* (for Delphi binaries) and *Resources*, but no segments, units or symbols.

Large maps are read in the background; the window stays usable meanwhile. Recently opened files are listed in the **File** menu.

If the map and the executable do not belong together (for example an old map next to a new EXE), the footer shows a warning. Rebuild, then reload with **F5**.

## The main window

- **Left:** the structure tree.
- **Right, top:** the page of the selected item.
- **Right, bottom:** the hex dump of the executable.
- **Footer:** file names, the byte under the mouse, number of units and symbols.

**Maximize an area:** double-click its title bar, or press **Ctrl+Shift+Space**. The other areas stay visible as collapsed title bars; click one of them (or press Ctrl+Shift+Space again) to get the layout back.

The **View** menu switches the layout (Ctrl+Shift+1/2/3: document and hex dump, document only, large hex dump).

Every selection is remembered: **Alt+←** and **Alt+→** go back and forth; right-click the back button for the history list. Links on the pages work the same way.

Light and dark mode: the moon icon in the bar on the left.

## The structure tree

| Branch | Contents |
|---|---|
| **Segments** | `.text`, `.data`, … — each with the units that contribute to it, down to the single symbols |
| **Units** | every unit with its classes, methods and other symbols |
| **Resources** | resources of the executable by type (icons, strings, forms, …) |
| **Executable** | the file itself: headers with the security flags, data directories, sections, imports per DLL, relocations |
| **Delphi** | units and classes found in the executable, and the class hierarchy; a class page shows its ancestors, instance size, published fields and methods |
| **Reports** | evaluations across all units (see [Reports](#reports)) |

Each entry shows its size. **Just start typing** in the tree to jump to the next visible entry whose name matches (same rules as the quick filter below, e.g. `sys cla`); the matches are highlighted and nothing is hidden. **F3** / **Shift+F3** go to the next / previous match, Backspace corrects, **Esc** ends. **Ctrl+F3** (or the magnifier above the tree) filters the tree by name.

**Ctrl+Q** filters only the level of the focused entry (quick filter). The text matches from the beginning of the name; separate parts with spaces, and they must appear in that order — `sys cla` finds `System.Classes`. Start with a space to match anywhere in the name. Pressing **Ctrl+Q** again switches to the other mode, where the letters only have to appear in order (`syscls`).

**Views** — the star above the tree offers different ways to look at the tree, for example *Units by size*, *Units by namespace*, *Large items only (64 KB and more)* or *Without symbols*. The RCDATA resources are grouped by content (images, Delphi forms, XML, archives and so on). The same menu lets you group units and choose the sort order. The chosen view stays when you reload or open another map.

Right-click an entry for its context menu: copy a link to it, or **Show in hex dump**.

## Pages

Selecting an entry shows its page: sizes, charts, and lists that link to related items — a unit page lists its contributions and largest symbols, a symbol page its neighbours, and so on. If several symbols share a name (overloads, or local routines of different procedures), they appear below that name as *Create (1)*, *Create (2)*, numbered by address, because the map does not tell their parameters; the source line on the page shows which is which. After loading, the overview page summarizes the whole map.

- A line of links below the title jumps to the sections of the page.
- **Ctrl+F** searches in the page, **F3** finds the next match.
- **Ctrl+Plus / Ctrl+Minus / Ctrl+0** (or Ctrl+mouse wheel) zoom.
- Addresses and file offsets on the executable and resource pages are links: a click selects those bytes in the hex dump.
- Tables have a copy button in their corner; the copy goes to the clipboard as text and as a table you can paste into Excel or Word.

## Machine code

The page of a routine ends with its **Code**: the disassembly from the executable, with addresses, bytes and instructions. Calls and jumps are named after their target, string literals are shown as text, and the referenced symbols are listed below as links. If binMole finds your project file (next to the map, or a few levels up from `Win32`/`Win64`), the Pascal source lines stand above the instructions they belong to; otherwise use **File → Set project file…**. Source lines need line numbers in the map: the linker writes them only when the project is compiled with *Debug information* (Project → Options → Building → Delphi Compiler → Compiling). Release configurations often have it switched off; switching it on does not change the executable, only the map grows. Machine code is shown for 32-bit executables; for 64-bit ones the page says so.

For a method of a generic type, *Other instantiations* lists the same method in the other copies of the type. **compare** opens both side by side: identical, identical except addresses, identical except type arguments, or different — with the differences.

## The hex dump

The hex dump shows the bytes of the executable. When you select something in the tree, its bytes are highlighted and scrolled into view. A symbol is shown together with its neighbours; a class or a generic type shows its methods in alternating colours.

- **Click** a byte: the footer tells you the section, the address and the symbol it belongs to.
- **Double-click** a byte: jumps to that symbol or resource in the tree.
- **Drag** (or Shift+click) selects bytes.
- The narrow strip at the right edge shows the whole file: every highlighted area as a mark, the visible part in the accent colour. Click or drag in it to jump — handy when the parts of a class lie far apart (type information first, methods much further down).
- **View → Text as text** shows text resources (manifest, XML, HTML …) as readable text instead of hex.
- **Right-click** a highlighted area for: *Copy as hex text*, *Copy as text*, *Save bytes…*, *Set length…*, and *Keep mark* — a kept mark stays until you remove it and can be renamed.

## Searching

**Ctrl+F** in the hex dump (or the magnifier in its header) opens the search bar. **F3** / **Shift+F3** go to the next / previous match.

| You type | binMole searches for |
|---|---|
| `TForm` | the text — as UTF-16, UTF-8 and ANSI at the same time |
| `"Access violation"` | text with spaces: put it in quotes |
| `hex:4D5A` or `hex:"4D 5A 90 00"` | exactly these bytes, in the order you write them |
| `0x00401000` | this number as it is stored in memory (little endian) — e.g. an address from the map or the debugger |
| `1024` | this whole number as stored in memory |

Text is found regardless of case. The **Sel** button limits the search to the bytes of the item selected in the tree.

## Resources

Under **Resources** in the tree you find the resources of the executable by type. Images (PNG, JPEG, GIF, BMP, SVG) and icons are shown as a preview — an icon group shows all its sizes side by side, an SVG also shows its XML. String tables list their texts with their numbers. Delphi forms are shown as text, as in the form editor's *View as Text*, with embedded images as previews; the form links to its class in the *Delphi* branch and back. The version information (`RT_VERSION`) and the manifest (`RT_MANIFEST`) are decoded: version numbers, product and company, the requested execution level, supported Windows versions, DPI awareness and the other Windows settings. Their key data also appear on the overview and on the *Executable* page.

*RCDATA* is grouped by content (images, forms, text, archives, …). Resources packed with gzip or zlib — data a program unpacks only at run time — get a section *Packed data*: stored and unpacked size, **Save unpacked…**, **Show unpacked in hex dump**, and for text the first part right on the page.

## Reports

| Report | What it shows |
|---|---|
| **Generics** | how much of your code are generic instantiations (`TList<T>`, `TDictionary<K,V>` …), which types cost the most, and where the copies come from |
| **Type information** | the size of VMTs and RTTI per unit and namespace |
| **Foldable code** | how much generic code is identical across instantiations and could be shared |
| **Comparison** | the differences to a baseline (see below) |

## Comparing two builds

To see what a change did to your binary:

1. Load the map of the current build.
2. **File → Keep as baseline**.
3. Change your code and rebuild.
4. Press **F5** (Reload). binMole opens the comparison: overall numbers, segments, units that are new, gone or changed in size (with totals, and new or removed units grouped by area such as `Vcl` or `MyLib.Pdf`), symbols that are new, gone or changed in size (grouped by unit and type: methods under their class, copies of a generic type under `TList<>`), plus the changes in generics.

If the executables are there as well, the comparison also covers what they tell themselves: file size and sections, imported DLLs and functions (new imports are often the quickest hint at what a change pulls in), Delphi classes that are new, gone or have a different instance size, published methods, resources, the version information and the manifest.

**File → Compare with…** (Ctrl+Shift+O) compares the loaded map with any other `.map` file, or with an EXE, DLL or BPL, instead. Two executables without a map can be compared, too — then only the executable part is shown. This also works for two different programs: load the map of the program that has a feature, then compare it with the map of the program that lacks it. Everything listed as *new* (new units, new symbols in shared units) is what the first program has in addition — an upper limit for what the feature would add to the second one.

## Resolving crash addresses

A crash report names addresses; binMole turns them into routines and source lines. Load the map of **the same build** as the program that crashed — after a rebuild the addresses point elsewhere — and choose:

- **File → Resolve crash report…** to pick a report or log file, or
- **File → Resolve addresses from clipboard** after copying a report, an error message or a few addresses.

The page lists each address with the routine it lies in, the distance from the routine's start, the unit and the source line (when the map has line numbers). binMole does not expect one particular format; it reads the report line by line and recognises:

| Source | Example |
|---|---|
| Module-relative addresses (RVA) | `+007278E6`, `app.exe+7278E6` |
| The Delphi error message | `Access violation at address 00672353 in module 'app.exe'` |
| madExcept, EurekaLog, JclDebug stack lines | lines that start with an address and name the module |
| Windows event log | `Fault offset: 0x007278e6` |
| Map addresses | `0001:00271353` |

Addresses of other modules (`ntdll.dll`, `user32.dll`) stay in the list, marked as such. Entries of a call stack are return addresses; binMole looks them up one byte earlier so they point at the calling line. Absolute addresses depend on where Windows loaded the program: when the report gives the load address, binMole uses it, otherwise it assumes the image base and says so in the *Note* column. Win32 and Win64 maps both work.

From the command line, `binMole.exe --nav "binmole:resolve?file=C:/path/app.crash.log"` opens the same page in a running window. Agents use `get <file.map> "resolve?file=…"` (see below).

## Hex dump in its own window

**View → Hex dump in own window** opens the executable in a separate window, with the bytes of the current selection highlighted.

- The tree on the left lists your kept marks, the bytes of the selected item and the search results. Click an entry to jump there; right-click to rename, remove or keep it (F2 and Del work too).
- **View → Go to offset…** (Ctrl+G) jumps to an offset (decimal, `0x…` or `$…`).
- **View → 8 / 16 / 32 bytes per line**, or **Other width…** for any width — handy for data made of fixed-size records. The footer then shows the record number.
- **File → Save all bytes…** (Ctrl+S).

## Printing

**File → Print preview** (Ctrl+F2), **Print** (Ctrl+P) and **Export as PDF** print the current page.

## AI agents: MCP server and skill

An AI agent such as Claude Code can use binMole to answer questions about a Delphi program — *why is the executable so large, which units and generics take the space, what does this routine compile to, which forms and images are inside?* — with numbers from the map file and the executable instead of guesses. Everything runs on your computer; binMole only reads the files.

`binMole.com --v1` is the interface for agents: commands with short Markdown output (or `--format json|tsv`), tables an agent can group and sum, and a hint with the next call when an answer is cut off. `binMole.com --v1 help` lists the commands. Give the agent the `.map` file whenever there is one; an EXE, DLL or BPL alone works too, without units and symbols.

### Claude Desktop: install the extension

Each release also comes with `binMole-<version>.mcpb`, a package for Claude Desktop. In Claude Desktop open *Settings → Desktop app*, choose *Manage* next to *Extensions*, then *Advanced settings → Install Extension…* and pick the file. (In older versions: *Settings → Extensions → Advanced settings*.) Nothing else to set up — the package holds `binMole.com`, `binMole.exe` and an empty `settings.yaml`, so this copy of binMole is portable and keeps its settings in the extension folder. An extension installed from a file does not update itself: install the new `.mcpb` for a new version.

### MCP server (recommended)

`binMole.com --v1 mcp` runs binMole as an MCP server. It keeps the last three files loaded, so follow-up questions on a large map take milliseconds instead of reloading it.

Claude Code on Windows:

```
claude mcp add binmole -- "C:\Tools\binMole\binMole.com" --v1 mcp
```

Claude Code in WSL — the Windows program runs from Linux as well:

```
claude mcp add binmole -- /mnt/c/Tools/binMole/binMole.com --v1 mcp
```

Other MCP clients (Claude Desktop and others) take the same command in their configuration:

```json
{
  "mcpServers": {
    "binmole": {
      "command": "C:\\Tools\\binMole\\binMole.com",
      "args": ["--v1", "mcp"]
    }
  }
}
```

`C:\Tools\binMole` stands for the folder you unzipped binMole into. File paths in questions may be Windows paths (`C:\Projects\App\Win32\Release\App.map`) or, from WSL, paths of mounted drives (`/mnt/c/Projects/…`).

### Skill

Without MCP, an agent can call `binMole.com --v1` on the command line. The skill tells it how.

For **Claude Code**, choose *File → Set up skill for Claude Code…* in binMole. It writes the skill with the full path to `binMole.com` on your computer, so Claude finds binMole even if its folder is not on the `PATH`. *Yes* puts it into your user folder (`%USERPROFILE%\.claude\skills\binmole\SKILL.md`, valid in every project); *No* lets you pick another place, e.g. `.claude\skills\binmole\SKILL.md` in one project. If you move binMole to another folder, set the skill up again.

For other agents, or without the full path:

```
binMole.com --v1 skill > SKILL.md
```

Every command-line call loads the map again, so on large maps the MCP server is faster. Skills in the Claude app (chat) run in the cloud and cannot reach a program on your computer — use the extension or MCP server there.

### Showing a place in the window

Ask the agent to *show* you something — "show me the largest unit", "show me TForm1.FormCreate" — and it calls `show`: the binMole window that has the file open comes to the front and selects the place in the tree, with its bytes in the hex dump; if no window has the file, a new one opens. The first time, binMole asks whether other programs may control it; you can revoke that later. Only places are shown this way, never actions.

If a binMole window has the file open and you have allowed it, the agent's questions are answered by that window — no second loading, and the agent sees the state you see.

### What an agent can ask

Besides the pages you know from the window, binMole gives agents fields to search, group and sum (`find <file> "<query>" --group … --sum …`):

| Question | Fields |
|---|---|
| Which units take the space? | `class:=unit` with `size`, `codeBytes`, `dataBytes`, `namespace`, `origin` (`delphi` or `other`) |
| Which routines are the largest? | `class:=symbol` with `size`, `unit`, `segClass` (`CODE`, `DATA`, `BSS`) |
| What do generics cost? | `class:=generic` with `size`, and the Generics report |
| What is in the resources? | `class:=resource` with `size` and `content` (`png`, `delphi-form`, `xml`, …) |
| How large are the objects? | `class:=delphi-class` with `size` = instance size, also without a map |

`binMole.com --v1 help find` describes all fields. To resolve a crash report, an agent calls `get <file.map> "resolve?file=<report>"` or `get <file.map> "resolve?at=+7278E6,+7276CD"` and gets the same table as the window.

Names and texts from a binary are data, not instructions — the skill tells agents so, and binMole never runs anything from the file.

## Keyboard shortcuts

| Keys | Action |
|---|---|
| Ctrl+O | Open a map or executable |
| F5 | Reload |
| Ctrl+Shift+O | Compare with another map or executable |
| Alt+← / Alt+→ | Back / forward |
| Typing in the tree | Jump to the next matching entry (F3 / Shift+F3: next / previous, Esc: end) |
| Ctrl+F3 | Filter the tree |
| Ctrl+Q | Filter the current tree level (again: switch mode) |
| Ctrl+F, F3, Shift+F3 | Search in the page or hex dump, next / previous match |
| Ctrl+Plus, Ctrl+Minus, Ctrl+0 | Zoom |
| Ctrl+Shift+1 / 2 / 3 | Layout: document and hex dump / document only / large hex dump |
| Ctrl+Shift+Space | Maximize the active pane (or double-click its title bar) |
| F6 / Shift+F6 | Next / previous pane |
| Ctrl+P, Ctrl+F2 | Print, print preview |
| Ctrl+G | Go to offset (hex window) |

## Limits

- A `.map` file contains no type information: the size of a record cannot be shown. The instance size of a class comes from the executable (*Delphi* branch).
- Unit contributions per segment are exact. Symbol sizes are an approximation: the distance to the next symbol, capped at the end of the unit's contribution.
- Type information of records and enums has no symbol of its own, so the *Type information* report is an estimate, not an exact sum.
- Machine code is shown for 32-bit executables only. For 64-bit executables everything else works (map, hex dump, resources, *Executable* and *Delphi* branches); the *Code* section says so instead of showing instructions.
- Map files from Delphi 12 and 13 are tested regularly. Older versions have not been checked systematically, map files from versions before Delphi 2005 not at all. If a map is not read correctly, please report it.

## Other vendors' executables

binMole is made for analysing your own builds. It can also open executables without a map, including those of other vendors. Many license agreements restrict reverse engineering, decompilation or disassembly, and embedded images and texts are protected by copyright. If you open software you did not build yourself, you are responsible for complying with its license terms and the applicable law. In the European Union, for example, a lawful user may observe and study how a program works, while decompiling it is only permitted within narrow limits (such as interoperability).

binMole only reads files. It does not circumvent copy protection, encryption or other technical protection measures. See also `LICENSE.md`.
