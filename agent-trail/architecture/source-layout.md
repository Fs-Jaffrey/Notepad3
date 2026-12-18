# Source Layout and External Tools

When to read: Main source layout, menu dispatch, or bundled external tools

## Project

Notepad3 is a Windows-only Win32 C/C++ text editor built on Scintilla/Lexilla, distributed under BSD-3. It includes MiniPath (`Ctrl+M`) and integrates the pre-built portable grepWin tool (`Ctrl+Shift+F`). The solution is `Notepad3.sln`; builds use Visual Studio 2026 and toolset v145.

## Source map

| File | Purpose |
|---|---|
| `src\Notepad3.cpp/h` | `wWinMain`, `MainWndProc`, global state, `MsgCommand()`, toolbar setup, word-wrap configuration, middle-click auto-scroll |
| `src\Edit.cpp/h` | Encoding, clipboard, indent, sort, bookmarks, folding, autocomplete, URL/color highlighting |
| `src\FindReplace.cpp/h` | Find/Replace dialog, search state, PCRE2-backed matching, replacement, occurrence marking |
| `src\Styles.cpp/h` | Scintilla styling, lexer selection, themes, margins |
| `src\Dialogs.cpp/h` | Dialogs and DPI-aware UI |
| `src\Config\Config.cpp/h` | INI load/save and MRU |
| `src\Encoding.cpp/h` | Character encoding detection/conversion |
| `src\SciCall.h` | Type-safe wrappers for Scintilla direct calls |
| `src\PathLib.cpp/h` | Path text transforms and long-path-aware Win32 wrappers |
| `src\TypeDefs.h` | `DocPos`, `DocLn`, `cpi_enc_t`, OS targeting, compiler macros |
| `src\MuiLanguage.cpp/h` | MUI language DLL loading |
| `src\StyleLexers\styleLex<name>.c` / `.cpp` | Per-language `EDITLEXER` definitions |

## Menu and command dispatch

- `MsgInitMenu()` (`WM_INITMENU`) controls menu enable/check state.
- `MsgCommand()` (`WM_COMMAND`) delegates to static sub-handlers that return `true` when they handle a command:

| Handler | Scope |
|---|---|
| `_HandleFileCommands` | `IDM_FILE_*` |
| `_HandleEncodingCommands` | `IDM_ENCODING_*`, `IDM_LINEENDINGS_*` |
| `_HandleEditBasicCommands` | `IDM_EDIT_UNDO`..`CMD_VK_INSERT` |
| `_HandleEditLineManipulation` | `IDM_EDIT_ENCLOSESELECTION`..`IDM_EDIT_INSERT_GUID` |
| `_HandleEditTextTransform` | `IDM_EDIT_LINECOMMENT`..`IDM_EDIT_HEX2CHAR` |
| `_HandleEditFind` | `IDM_EDIT_FINDMATCHINGBRACE`..`IDM_EDIT_GOTOLINE` |
| `_HandleViewAndSettingsCommands` | `IDM_VIEW_*`, `IDM_SET_*` |
| `_HandleHelpCommands` | `IDM_HELP_*` |
| `_HandleCmdCommands` | `CMD_*` |
| `_HandleToolbarCommands` | `IDT_*` through `s_ToolbarDispatch[]` |

### Toolbar buttons

- Toolbar clicks reach `MsgCommand()` as the button's `IDT_*` id. [`_HandleToolbarCommands`](../../src/Notepad3.cpp#L9189-L9224) looks the id up in `s_ToolbarDispatch[]`, maps it to an `IDM_*` or `CMD_*` command and re-sends it with `SendWMCommand()`. Accelerator `CMD_*` ids are absent from menus, so `GetMenuState()` returns -1 and [`IsCmdEnabled`](../../src/Helpers.cpp#L811-L820) reports them enabled; toolbar buttons get their enabled state from `EnableTool()` in [`_UpdateToolbarDelayed`](../../src/Notepad3.cpp#L11829-L11878).
- Adding a toolbar button touches five places: a free `IDT_*` id (from 11000) whose offset from `IDT_FILE_NEW` equals its `iBitmap` index; its slot in `s_tbbMainWnd[]`, before [`TBBUTTON_LAST_DEFAULT`](../../src/Notepad3.cpp#L316) when shown by default (the [`_InitGlobals`](../../src/Notepad3.cpp#L1168-L1179) token loop stops at `i < TBBUTTON_LAST_DEFAULT`); normal, hot and disabled tiles for both 16 px and 24 px appended to the six `res\Toolbar*.bmp` bitmaps, which are 32 bpp BI_RGB with alpha and black as the `CLR_DEFAULT` mask colour, with square tiles so width stays an exact multiple of the tile size ([`_CreateScaledToolbarImageList`](../../src/Notepad3.cpp#L3650-L3662) derives the tile count from width/height); an `IDT_*` tooltip in every locale `strings_*.rc`; and a [`Toolbar_GetButtons`](../../src/Dialogs.cpp#L6486-L6492) read cap above the button count.

## Libraries and external tools

- `scintilla\` and `lexilla\`, each with NP3 patch records in its `np3_patches` folder and offline documentation in its `doc` folder. Read their current [Scintilla](../../scintilla/version.txt) and [Lexilla](../../lexilla/version.txt) version files instead of relying on copied version numbers.
- `scintilla\pcre2\` ([version](../../scintilla/pcre2/version.txt)), `src\uchardet\` and `src\tinyexprcpp\`, except their Notepad3 interfaces `src\uchardet\EncodingDetection.cpp` and `src\tinyexprcpp\np3tinyexpr.cpp/h`, which are first-party. `src\crypto\` (Rijndael/SHA-256 for AES-256) has no maintained upstream and is maintained as first-party code; its C sources stay C.
- Vendored files inside first-party folders: `src\Config\SimpleIni.h` (SimpleIni), `src\Config\ConvertUTF.*` (Unicode, Inc.), `src\win\` (Microsoft dialog templates) and `src\DarkMode\IatHook.hpp` (PolyHook). Leave them out of mechanical rewrites of `src`.
- grepWin is external and is not built from source. Pre-built executables are in `grepWin\portables\`; language files are in `grepWin\translations\`.
  - Runtime lookup in `src\Dialogs.cpp`: `Settings2.GrepWinPath` → `<ModuleDir>\grepWin\grepWin-x{64,86}_portable.exe` → `%APPDATA%\Rizonesoft\Notepad3\grepWin\`.
  - `grepWinLangFileName[]` and `grepWinLangFileNamePortableApps[]` in `MuiLanguage.cpp` pair locales with `.lang` filenames.
  - `Build\make_portable_*.cmd` packages both portable executables, LICENSE, and all `.lang` files.
  - ARM64 uses the x64 executable via emulation (`#if defined(_M_ARM64)` in `Notepad3.cpp`).
