# Change Log

## [Unreleased]
* Initial private development in 2025.

## v0.1.0 - 2025-05-12
* Initial pre-release version.

## v0.1.1 - 2025-05-15
* Second pre-release version with icon and preview flag

## v0.1.2 - 2025-05-15
* Third pre-release version with modified icon

## v0.2.0 - 2025-05-15
* First preview release

## v0.2.1 - 2025-05-19
* Second preview release with new features: 
    * Startup modal that offers potential CP drive now recognizes that settings have a current mapping and makes it clear that offered mapping will change that.
    * When comparing a workspace file to the mapped CP board, if the filename in the workspace is not found on the board there was just an error.  But if the file map manifest has a mapping for that workspace file to a name that does exist on the board, the extension will now offer to compare those two files.

## v0.2.2 - 2025-05-25
* Third preview release with new feature:
    * Add context menu in the board explorer to download a single file to the workspace.  Has overwrite protection with an option to make a .copy version.

## v0.2.3 - 2025-05-28
* Fourth preview release with new feature:
    * Decorate libraries and files that are configured to be copied to the board.  Both a color and a badge show up in the file explorer and on the tabs of any files opened for edit.  Help file updated to include this feature.

## v0.2.4 - 2025-05-31
* Fifth preview release with new features and bug fixes:
    * In file copy management, add ability to designate files in folders such as `/assets` to be copied.  Folders limited to non-system folders like `.vscode` or `.git`.
    * Enhanced file decoration to include folders that have files configured to be copied.  The "bubble" badge is similar to the one used for vscode functions such as source control.  Also applies to `lib` folder if specific libraries are configured to be copied.  The full badge is still shown if the whole library folder is the default copy.
    * Fix bug in board explorer where delete or download gave error after board drive changed.

## v0.2.5 - 2025-06-02
* Sixth preview release with bug fix:
    * The file copy configuration command was showing a generic warning if it could not detect any python files to be copied.  The message did not acknowledge that renamed copies (with the -> operator) may be python files.  Also if any non-python files were configured it said the default code/main.py would be copied.  New messages and better logic were added to clarify this.
  
## v1.0.0 - 2025-06-04
    * First official release with all features and bug fixes from preview releases.

## v1.0.1 - 2025-7-12
    * Add option in warning dialogs when issue noted with cpfiles manifest, such as no python files configured.  Now there is a "no, don't ask again" that applies during the current session only.

## v1.0.2 - 2025-7-27
    * Add logic in project bundle loading to determine if multiple CP version solutions are included and if so offer a choice of which version to load.  NOTE this was implemented totally by Copilot Coding Agent!

## v1.0.3 - 2025-8-11
    * Fix issue in lib/stub install/update command where last lib bundle version not being detected for specified CP version.  NOTE this was implemented totally by Copilot Coding Agent!

## v1.0.4 - 2025-8-21
    * Fix issue where folder decoration on `/lib` folder did not appear if folder created by extension, such as when libs added after installing in a new workspace.

## v1.0.5 - 2025-9-5
    * Add command to source and upload a CircuitPython firmware .uf2 file to a board connected in bootloader mode.  Matches info from board to specific board type and allows choice of CP version.

## v1.0.6 - 2025-9-6
    * Bug fix for windows on some boards (noted on ESP32-Sx) where upload throws an error but the board loads and reboots correctly.

## p2.0.0 - 2025-10-28
    * Major upgrade to add support for serial interface for boards that do not have native USB to map a CIRCUITPY drive.  Also adds a lightweight serial terminal designed to be compatible with serial port boards.  A few other feature additions in file transfer mapping and in the board explorer.  See help command for more details. **This is a preview release**.

## p2.1.0 - 2025-11-23
    * Performance and stability improvements for serial port operations, particularly for boards such as ESP32-C6.  Adds a toolbar button for serial status/connect/disconnect.  Enables full board download over serial connection.  Removes VSCode Serial Monitor extension as a dependency since extension has a lightweight embedded terminal.  But Serial Monitor extension can still be loaded and used.

## v2.1.1 - 2025-11-30
    * Official release of V2 out of preview.  No changes from p2.1.0 other than removing preview tag.

## v2.1.2 - 2026-02-01
    * Small update to Library and Stub Install command that checks requested CP version and library tag against CP version on board if mapped.

## v2.1.3 - 2026-02-02
    * Documentation cleanup only..

## p2.1.4 - 2026-02-13
    * Preview release for Cursor support of python language service paths in settings.

## p2.1.5 - 2026-02-16
    * Docs-only release for cursor that include alternative install instructions in the Readme.md

## v2.2.0 - 2026-02-23
    * Full release of Cursor support plus new functionality in Files Copy Support command.

## v2.2.1 - 2026-03-04
    * Improvements in serial file copying, correcting issue with library folder copy and better reliability.  Also more accurate progress reporting during copy.
    * User reported bug introduced in 2.2.0 on some workstations when drive list probed during extension startup caused crash.

## v2.2.2 - 2026-07-01
    * Several new utilities in the board explorer including indicator of current board CP version and board type.  Command to set board type in workspace settings from board boot file.  Quick single file copy from workspace to board.
    * Improved MacOS functions by automatically cleaning up `._` meta files created when files copied from Mac file system to board formatted as FAT.

## p2.2.3 - 2026-08-24
    * PREVIEW release of the extension in the VSCodium Oprn License version of VSCode. (https://github.com/VSCodium/vscodium).  Handles differences in the python language services settings.

## v2.2.4 - 2026-12-23
    * Full release of extension to support VSCodium, no code changes, version update only.
    * Had to correct tag when pushing to prod, no other changes..

