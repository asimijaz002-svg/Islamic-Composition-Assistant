# Islamic Composition Assistant (ICA) — Phase 1 Foundation

STATUS: source code written but NOT yet compiled or tested. The first cloud build (below)
is the first real compile; expect to send me the error log and receive small fixed files.

## How to get "Islamic Composition Assistant Setup.exe" (no programming needed)
The installer must be built on Windows. The free GitHub cloud does this for you:
1. Create a free account at github.com, then click New repository -> name it `ICA` -> Private.
2. Click "uploading an existing file", unzip this package on your PC, and drag in ALL
   files and folders (including the hidden `.github` folder), then Commit.
3. Open the Actions tab -> "Build ICA Installer" -> Run workflow.
4. After about 5 minutes open the finished run and download `ICA-Installer` at the bottom.
   Inside is `Islamic Composition Assistant Setup.exe`.
5. If the run shows a red X, click it, copy the error text and send it to me.

## Updating later
I will send only changed files with their folder path (e.g. `src/ICA.Core/DatabaseManager.cs`).
Upload them to the same path in your GitHub repo (it replaces the old file) and run the build again.

## Test on a Windows PC with Word/Excel (close Office first)
Run the Setup.exe -> open Word -> look for the "Islamic Assistant" tab -> click About & Status.
Same in Excel. If the tab is missing, tell me your Office version and whether it is 32- or 64-bit.

## What works in Phase 1 (once it compiles)
Ribbon tab in Word and Excel; insert ﷺ ؓ ؑ; RTL/LTR switching; About & Status;
SQLite database created with the full schema; ICA Manager window (status, create DB, backup).
Everything else in the spec is planned (see docs/PLAN.md) and deliberately NOT shown as dead buttons.
