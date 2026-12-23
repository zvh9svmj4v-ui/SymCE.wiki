# Install

1. **Get the files.** Download `SYMCE.8xp` and every `SYMCE#.8xv` from the [latest release](https://github.com/zvh9svmj4v-ui/SymCE/releases/latest), or build them from the repository.
2. **Send them to the Archive.** Send `SYMCE.8xp` and all `SYMCE#.8xv` files to the calculator's Archive. Together they do not fit in RAM.
3. **Run the installer.** Run `prgmSYMCE` through AsmHook. OS 5.8.4 blocks `Asm(`, so AsmHook is one way in. The calculator should say **SymCE app installed. SymCE is ON**.
4. **Open the settings.** Press APPS, then SymCE.

The installer checks everything before it writes anything. If it stops with a message, see [[Troubleshooting]].

## Settings

| Key | Setting |
|---|---|
| 1 | CAS on or off |
| 2 | Cursor: INSERT or TI |
| 3 | Font: Evo or TI |
| 4 | GRAPH key: SYMCE or TI |
| 5 | Run `prgmSYMCE` (upgrades) |
| 6 | Trace snap: TRACE stops on zeros, intersections, minima and maxima |
| 7 | Paren colors: matching parentheses share a color |

The screen redraws after each press, in the font just chosen.

## Upgrading

Send **all** the new files, then run the new `prgmSYMCE`. Version 2.0 has 19 files: `SYMCE.8xp` and 18 `SYMCE#.8xv`. Once SymCE is installed, you can run the installer from APPS, then SymCE, then 5. The first install needs AsmHook.

## Check the OS

SymCE works only on OS 5.8.4. Check the version under `2nd mem 1`. On any other OS, SymCE refuses to arm and writes nothing.

## Free space

Version 2.0 is about 823 KB, and installing needs about 1.3 MB of free archive. After installing you can delete the `SYMCE#` files to get space back. Keep `prgmSYMCE` if you want to upgrade later. The full notes are in [USAGE](https://github.com/zvh9svmj4v-ui/SymCE/blob/main/docs/USAGE.md#install-once).

Back to [[Home]].
