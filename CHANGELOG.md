# Changelog

What changed in each beta of DDevExtensions 4, for the people who use it.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [4.5.17-beta] - 2026-12-24

### Added
- (2026-12-24) Three features that worked only in the 32-bit Delphi now work in the 64-bit one too: the Use Unit / Find Unit window, the parameters you choose in the Start Parameters toolbar, and Show All Inheritable Modules, which adds the frames of the other projects in the group to the Tool Palette's Frames list. Also fixed: an error that could appear as 64-bit Delphi closed while the Welcome page was loading its news.

## [4.4.17-beta] - 2026-12-24

### Changed
- (2026-12-24) The credits name Dave Nottage ( Delphi Worlds ) for Plus Pack, to be confirmed with him, and Jeremy North ( JED Software ) for XE Plus Pack.
- (2026-12-24) The Debug Visualizer Wizard writes new source code for the visualizers it makes, and the Code Template Wizard's messages say what to do.
- (2026-12-24) Window Size Guides start with a new list of 17 desktop sizes, up to 3840 x 2160, and new colours.  A list you have already saved stays as it is.

### Fixed
- (2026-12-24) Visual Forms: Inherit from this Form could add the new form to another project when a different project became active at that moment.

## [4.4.16-beta] - 2026-12-24

### Changed
- (2026-12-24) The timer and the dockable window base under Console, Visual Forms, Watch Property Groups and the Structure View collapse are written anew.  Nothing should look or work differently; tell us if one of those windows does.

## [4.4.15-beta] - 2026-12-24

### Fixed
- (2026-12-24) Many smaller faults found in a full review are fixed.  Among them: Parallel Build All no longer builds two projects together that write their compiled units into the same folders, and waits when Windows is short of threads; Use Unit and the Uses Clause Manager keep comments and unit scope names right; the Decirculariser no longer offers to remove an entry that a form still needs; Run in Console refuses a path that the Command Prompt would change; the IDE no longer waits for a library folder on a server that is switched off.

## [4.4.14-beta] - 2026-12-24

### Fixed
- (2026-12-24) Ten smaller faults: the Path Compactor keeps the variables a failed undo still needs, and Remove Unused names files it could not read; Use Unit keeps a moved unit's path; Execute as Admin refuses a batch file whose path has more than one percent sign; importing settings stops before changing anything when the backup history is damaged; File Cleaner sends .ddp files to the Recycle Bin; the installer reports a refused uninstall and keeps the old file when a copy fails; Set Versioninfo says when an increment changed nothing; Add to Ignore List takes every selected row; the Code Template Wizard explains settings it cannot save.

## [4.4.13-beta] - 2026-12-24

### Fixed
- (2026-12-24) Watch Property Groups reads its values again when you change one in Evaluate/Modify, and when you make another paused program current.  In the 32-bit IDE, the first run after you repair a broken .params file uses your stored choice again.

## [4.4.12-beta] - 2026-12-24

### Fixed
- (2026-12-24) When a feature cannot start, a message names it and all the others start as usual.  An error behind a shortcut is shown once and can no longer block the keyboard.  In the 32-bit IDE, DDevExtensions no longer switches off another plug-in that extends the same Delphi function.

## [4.4.11-beta] - 2026-12-24

### Fixed
- (2026-12-24) The Empty Event Handler Detector no longer lists handlers that must stay, and finds more of those that can go.  Double-clicking a result of a code check opens the right line after you have edited the unit.  External Mod Monitor accepts file types without the dot.  The Code Quality Analyser no longer reports interface variables, the Code Style Checker finds long methods that contain an anonymous method, and the Dependency Viewer and the DFM/PAS Consistency Checker no longer show a misleading result during or after a stopped scan.

## [4.4.10-beta] - 2026-12-24

### Fixed
- (2026-12-24) A file with a very long path ( 219 to 259 characters ) could not be saved by the features that write files.
- (2026-12-24) Code Template Wizard: saving an edited template under a new name dropped comments and unknown settings without a word.  They are listed first now, and nothing is saved until you say Yes.
- (2026-12-24) Parallel Build All could run EurekaLog on an exe from an earlier build and report the project as done.  It now reports such a project as failed.

## [4.4.9-beta] - 2026-12-24

### Fixed
- (2026-12-24) File Actions: Read Only on a project's source file no longer throws away Project Options you have not saved yet.
- (2026-12-24) Set Versioninfo: applying or increasing a version no longer gives the Debug and Release settings their own copies of version details they share.  Copies made by an earlier version stay until you remove them in Project Options.
- (2026-12-24) IDE Path Compactor: Apply no longer refuses with "close the Options dialog" when it is only a unit with "Options" in its name that is open.

## [4.4.8-beta] - 2026-12-24

### Fixed
- (2026-12-24) Unused Unit Detector: a unit needed only for the values of an unnamed enumeration is no longer reported as unused.
- (2026-12-24) IDE Path Sorter: a backup you create yourself is marked "(kept)" and stays until you delete it.  Backups you made with an earlier version can still be replaced by newer automatic ones.
- (2026-12-24) Compile Backup: when the disk is full, the last good copy is kept instead of being replaced by an incomplete one.
- (2026-12-24) Set Versioninfo: a text with a semicolon is refused with a message, because Delphi would cut it off there.  Before, it damaged the version details.
- (2026-12-24) Start Parameters: a personal settings file that holds only your comments is no longer deleted.
- (2026-12-24) Start Parameters: choosing an entry no longer empties an entry or macro that is incomplete, such as one with no name.  It is kept as you typed it.

## [4.4.7-beta] - 2026-12-23

### Changed
- (2026-12-23) User Guide: the picture of the DDevExtensions menu is up to date and shows User Guide.
- (2026-12-23) User Guide: the troubleshooting section explains the access violation that Delphi itself could show when the 64-bit IDE closed.

### Fixed
- (2026-12-23) 64-bit IDE: closing it while the Tool Palette icons were still loading could sometimes end in an access violation.  This is a fault in the IDE itself; DDevExtensions now works around it.

## [4.4.6-beta] - 2026-12-23

### Fixed
- (2026-12-23) Installer: when one of the two IDEs cannot be offered, it now says which one and why.
- (2026-12-23) User Guide: the order of the two Home key presses, and where the section toggle lands, are now described correctly.
- (2026-12-23) Keys: Esc cancels or closes the Parallel Build All window, Enter no longer closes the Dependency Viewer, and buttons no longer share a shortcut letter.
- (2026-12-23) IDE Path Sorter: a network computer that does not answer no longer delays the list once for every path on it.  IDE Path Compactor: it no longer asks to apply when nothing is left to do.
- (2026-12-23) Code Style Checker: three wrong unit-name suggestions corrected.
- (2026-12-23) Visual Forms: a full disk can no longer replace a good picture with a damaged one.
- (2026-12-23) Find Unit / Use Unit: resource scripts and text files are no longer written into the uses clause.
- (2026-12-23) Console: Run in Console names a working directory that does not exist, instead of using another folder.
- (2026-12-23) Options: when settings cannot be saved until the IDE is restarted, for example after an import, you are now told.
- (2026-12-23) Set Versioninfo: a number that cannot be used is refused, not replaced by another one, and you are told when there was nothing to change.
- (2026-12-23) Closing a Code Analysis, Decirculariser or Dependency Viewer window during a scan now stops the scan and closes the window; the close used to be ignored.

## [4.4.4-beta] - 2026-12-23

### Fixed
- (2026-12-23) Dependency Viewer: an apostrophe in a multi-line string no longer hides the uses clauses after it.  Code Quality Analyser: a text with "..." in it is no longer taken for a file path.
- (2026-12-23) Decirculariser: it tells you how many files it could not read.  Dead Code Detector: it reads the include files of the project file, and says that code only another project uses is listed too.
- (2026-12-23) DFM/PAS Consistency Checker: no more false "Missing in PAS" rows for a form class written once for each {$IFDEF} branch.
- (2026-12-23) Watch Property Groups: when you edit the group on show, its values follow at once.
- (2026-12-23) Visual Forms: the one-row and fixed layouts have a sideways scroll bar and keep their place, and right-clicking a form in the designer no longer loads other forms.
- (2026-12-23) Console: the Command Prompt works when you have set a prompt of your own in Windows; Run in Console said it was busy every time.
- (2026-12-23) Code Style Checker: changing a filter or the sort order no longer freezes the IDE when there are thousands of results.  It also checks names it used to skip, and no longer reports constants and parameters as types or fields.

## [4.4.3-beta] - 2026-12-23

### Fixed
- (2026-12-23) F1 did nothing in the list on the left of the Options dialog.  On one of our pages it now opens that page's section of the user guide, and on DDevExtensions or one of its groups the section about changing settings.

## [4.3.3-beta] - 2026-12-23

### Added
- (2026-12-23) The zip now holds this changelog and the third-party notices.  The front page lists the known limits, and a form helps you report a problem.
- (2026-12-23) Press F1 in a DDevExtensions window or options page to open the user guide at the section about it.

### Removed
- (2026-12-23) The option Disable Package Cache: Delphi 13 starts without that cache unless its own registry setting says otherwise.

## [4.1.3-beta] - 2026-12-23

### Added
- (2026-12-23) Tools > DDevExtensions > User Guide opens this guide from the IDE.  The installer puts it beside the plug-in and unblocks it, so its pages are no longer empty.

## [4.0.3-beta] - 2026-12-23

### Changed
- (2026-12-23) The user guide is now in the zip with the plug-in.  Unblock the zip in its Properties before you extract it, and the guide opens normally.
- (2026-12-23) The user guide is now offered as the Windows help file only; its pages and pictures are no longer in this repository.

### Fixed
- (2026-12-23) Disable Source Formatter hotkey and Disable Package Cache now work in Delphi 13, where they did nothing.  The guide now says that the PixelsPerInch option covers data modules only: forms keep theirs, because they are scaled from it.

## [4.0.2-beta] - 2026-12-23

### Fixed
- (2026-12-23) Please update: a full check of the plug-in found and fixed several faults.  Console: Enter runs what you typed, not an older command that starts the same way.  Dead Code Detector: it no longer lists the methods an interface declares, which must not be deleted.  Unused Unit Detector and Decirculariser: a unit that includes a file in its implementation is kept.  Tab: in the 64-bit IDE it expands code templates again.  Set Versioninfo: the new numbers show after Execute.  External Mod Monitor: it waits while a dialog is open.  Also put right: Find Unit and Use Unit, IDE Path Compactor, Export Options, Watch Property Groups, File Actions and the installer.

## [4.0.1-beta] - 2026-12-23

### Fixed
- (2026-12-23) The start-up screen and the About box show which build is running, such as 4.0.1.0 Beta.  Before, every build said 4.0.0.0.
- (2026-12-23) The installer is the 32-bit one again, which finds installed IDEs more reliably.

## [4.0.0-beta] - 2026-12-23

The first public beta of version 4, for the 32-bit and the 64-bit IDE of Delphi 13.  These are the main changes since version 3.

### Added
- (2026-12-23) From Jeremy North's XE Plus Pack and Plus Pack: Activate Project, File Actions, Smart Desktop, Visual Forms, Console, Code Template Wizard, Watch Property Groups, Bookmark Guide, Action Hints, Debug Visualizer Wizard, Form Mouse Scroll, Export Options and Structure View collapse.
- (2026-12-23) Build Statistics works in the 64-bit IDE.
- (2026-12-23) The Tools menu items have icons.
- (2026-12-23) A user guide, to read here or as a Windows help file.

### Changed
- (2026-12-23) All options are in the IDE's own Tools > Options, under Third Party > DDevExtensions.

### Removed
- (2026-12-23) Support for Delphi 12 and older: stay with version 3 there.
