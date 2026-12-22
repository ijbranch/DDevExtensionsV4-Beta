# DDevExtensions Users Guide

DDevExtensions adds tools to the Delphi 13 IDE: code checks, faster navigation, build helpers, form designer helpers,
debugger windows and wizards.  It works in both the 32-bit and the 64-bit IDE.

This guide is for anyone using it.  For how it is built, its settings files and its code, see `Help.md`.  For what
changed in each version, see `CHANGELOG.md`.

**This is a beta of version 4.**  The IDE's start-up screen and Help > About show its version, such as
**DDevExtensions 4.0.2.7 Beta**.  The last number tells one build from the next, so give all four when you report a problem.
Most of it is well tried, but some features are new; if something looks wrong, see
[When something goes wrong](#when-something-goes-wrong).

## Contents

1. [Getting started](#getting-started)
2. [All features at a glance](#all-features-at-a-glance)
3. [Where to begin](#where-to-begin)
4. [Code analysis](#code-analysis)
5. [Editor](#editor)
6. [Forms](#forms)
7. [Build](#build)
8. [Files](#files)
9. [IDE library paths](#ide-library-paths)
10. [IDE](#ide)
11. [Debugger and wizards](#debugger-and-wizards)
12. [When something goes wrong](#when-something-goes-wrong)

## Getting started

### Installing, updating and removing

1. Close every Delphi IDE.
2. Run `DDevExtensionsReg.exe` from the folder that also holds the DDevExtensions DLL files.  It lists the IDEs it can
   install to: the 32-bit and the 64-bit IDE of Delphi 13.
3. Tick the IDEs you want and click **Install**.  To update, do the same with the newer files.  Your settings are kept.
4. To remove it, run the program again, tick the IDEs and click **Uninstall**.

If a file cannot be copied or the list is empty, the message says why.

### Opening the tools

Most tools are in the **Tools > DDevExtensions** menu, in five groups:

![The Tools menu with DDevExtensions and its Code Analysis submenu open](Help/Images/ddevextensions-menu.png)

- **Code Analysis:** checks that read your project and list what they find.
- **Units:** how your units use each other, tidying their `uses` clauses, and Visual Forms.
- **Files:** actions on files, and the Code Template Wizard.
- **Debugger:** Watch Property Groups and the Debug Visualizer Wizard.
- **Shell:** the Console, and running a project in it.

Below the groups are **Options...** and **About...**.  A group whose tools are all switched off is not shown.

Some tools are elsewhere:

- **Tools > IDE Path Sorter...**, **Sort Projects in Group...** and **IDE Path Compactor...**, just below the IDE's own
  Build Tools item.
- **Tools > Build Statistics...** at the end of the Tools menu, when it is switched on.
- **Project > Activate Project**, **File Actions** ( after Component ), and entries on the Project Manager's and the
  editor tab's right-click menus.

Many features have no menu item: they work by themselves once switched on.

### Changing settings

Every feature's settings are in the IDE's own Options dialog:

1. Choose **Tools > DDevExtensions > Options...**.  It opens at the DDevExtensions page you last closed the dialog on,
   even after restarting Delphi.  You can also go there yourself: **Tools > Options > Third Party > DDevExtensions**.
2. The pages are in six groups: **Code Analysis**, **Editor**, **Forms**, **Build**, **Files** and **IDE**.  This guide
   gives each page's full place, for example `Tools > Options > Third Party > DDevExtensions > Build > Compile Backup`.
3. **Save** keeps the changes on every page; **Cancel** keeps none.

Your settings are kept in `%APPDATA%\DDevExtensions`, shared by the 32-bit and 64-bit IDE.  To copy them to another
computer, use [Export Options](#export-options).

### The 64-bit IDE

Nearly everything works in both IDEs.  A few features reach into parts of the IDE that only the 32-bit version has.  In
the 64-bit IDE their settings are greyed out, with a hint that says so; they keep the values you set for the 32-bit IDE.  The features are:

- **Building:** Compile Progress ( the progress bar ), Release Compiler Unit Cache,
  Switch Project for File and Show Project for Active File
- **Finding things:** the Find Unit / Use Unit dialog, Replace Open File At Cursor and Show All
  Inheritable Modules
- **Debugging:** Don't break when starting spawned processes, the Ctrl+F1 confirmation, and the Start Parameters you
  chose: the list is shown, but the program does not get them
- **Other:** the editor tab double-click action, Disable alpha-sort class completion, the Reload Changed Files window, the
  two [small automatic helpers](#small-automatic-helpers), and closing Delphi at once with Ctrl

## All features at a glance

"32-bit only" means the feature does nothing in the 64-bit IDE.

| Feature | What it does | At first | Where |
|---|---|---|---|
| **Code analysis** | | | |
| [Code Quality Analyser](#code-quality-analyser) | Finds common code problems | On | DDevExtensions > Code Analysis |
| [Code Style Checker](#code-style-checker) | Checks naming and bad habits | On | DDevExtensions > Code Analysis |
| [Dead Code Detector](#dead-code-detector) | Finds routines and fields nothing uses | On | DDevExtensions > Code Analysis |
| [Empty Event Handler Detector](#empty-event-handler-detector) | Finds event handlers with nothing in them | On | DDevExtensions > Code Analysis |
| [TODO/FIXME Aggregator](#todofixme-aggregator) | Lists your TODO and similar notes | On | DDevExtensions > Code Analysis |
| [Unreachable Code Detector](#unreachable-code-detector) | Finds code that can never run | On | DDevExtensions > Code Analysis |
| [Unused Unit Detector](#unused-unit-detector) | Finds units you can take out of a uses clause | On | DDevExtensions > Code Analysis |
| [Dependency Viewer](#dependency-viewer) | Shows which units use which, circles and layer rules | On | DDevExtensions > Units |
| [Uses Clause Manager](#uses-clause-manager) | Moves units to the right uses clause | On | DDevExtensions > Units |
| [Decirculariser](#decirculariser) | Ranks circular references and helps break them | On | DDevExtensions > Units |
| **Editor** | | | |
| [Bookmark Guide](#bookmark-guide) | Points to bookmarks that are off screen | On | By itself |
| [Find Unit / Use Unit Replacement Dialog](#find-unit--use-unit-replacement-dialog) | A better Use Unit dialog | On, 32-bit only | File > Use Unit |
| [Method Separators](#method-separators) | Draws a line above each routine | On | By itself |
| [Structure View Collapse](#structure-view-collapse) | Collapses the Structure View with a key | On, no key set | Your own shortcut |
| **Forms** | | | |
| [Component Selector](#component-selector) | Finds a component by name | Off | Its toolbar |
| [DFM Link Guard](#dfm-link-guard) | Warns when a save drops a link to another module | On | By itself |
| [DFM/PAS Consistency Checker](#dfmpas-consistency-checker) | Finds forms and source that disagree | On | DDevExtensions > Code Analysis |
| [Remove Explicit*, PixelsPerInch and TextHeight Properties](#remove-explicit-pixelsperinch-and-textheight-properties) | Keeps machine-dependent values out of form files | Off | Options |
| [Window Size Guides](#window-size-guides) | Shows common screen sizes around a form | On | By itself |
| [TLabel.Margins.Bottom to Zero](#tlabelmarginsbottom-to-zero) | Gives new labels no bottom margin | On | By itself |
| [Form Mouse Scroll](#form-mouse-scroll) | Scrolls the form designer with the wheel | On | By itself |
| [Show All Inheritable Modules](#show-all-inheritable-modules) | Lists more forms to inherit from | Off, 32-bit only | Options |
| [Visual Forms](#visual-forms) | Shows the project's forms as pictures | On | View > Visual Forms, or Ctrl+Shift+F12; Capture Form on the form designer's right-click menu |
| **Build** | | | |
| [Activate Project](#activate-project) | Switches the active project quickly | On | Project > Activate Project; Ctrl+Alt+Shift+D |
| [Auto-save After Compile](#auto-save-after-compile) | Saves your files after a good compile | Off | By itself |
| [Build Statistics](#build-statistics) | Shows compile times and code figures | On | Tools > Build Statistics... |
| [Compile Backup](#compile-backup) | Saves a safety copy before each compile | On | By itself |
| [Compile Progress](#compile-progress) | Adds a progress bar to the compile window | On, 32-bit only | By itself |
| [Release Compiler Unit Cache](#release-compiler-unit-cache) | Clears stale unit information | Off, 32-bit only | By itself |
| [Parallel Build All](#parallel-build-all) | Builds several projects at once | On | Project > Build All Projects |
| [Sort Projects in Group](#sort-projects-in-group) | Puts a group's projects in order | On | Tools menu |
| [Show Project for Active File](#show-project-for-active-file) | Shows which project a file came from | On, 32-bit only | Project Manager |
| [Switch Project for File](#switch-project-for-file) | Offers the right project when you compile | On, 32-bit only | By itself |
| [Set Versioninfo](#set-versioninfo) | Sets version details for many projects | On | Project > Set Versioninfo... |
| [Start Parameters](#start-parameters) | Named sets of run parameters | Toolbar hidden; applied in the 32-bit IDE only | Its toolbar |
| **Files** | | | |
| [External Mod Monitor](#external-mod-monitor) | Reloads files other programs change | On | By itself |
| [File Actions](#file-actions) | Copy, open, run or delete a file | On | Right-click menus; File Actions menu |
| [File Cleaner](#file-cleaner) | Removes left-over files and folders | On | By itself |
| [Reload Changed Files](#reload-changed-files) | One window for all changed files | On, 32-bit only | By itself |
| **IDE library paths** | | | |
| [IDE Path Sorter](#ide-path-sorter) | Arranges the IDE's library paths | On | Tools menu |
| [IDE Path Compactor](#ide-path-compactor) | Shortens the IDE's library paths | On | Tools menu |
| **IDE** | | | |
| [Action Hints](#action-hints) | Better hints on toolbar buttons | On | By itself |
| [Console](#console) | A command prompt inside the IDE | On | View > Tool Windows > Console |
| [Export Options](#export-options) | Saves and restores your DDevExtensions options | On | Options |
| [Key Bindings](#key-bindings) | Extra editor keys | On | Options |
| [Smart Desktop](#smart-desktop) | Picks a desktop by the number of monitors | On, nothing chosen | By itself at start-up |
| [Extended IDE Settings](#extended-ide-settings) | Small switches for the IDE | Mostly off | Options |
| [Delete the global atoms a killed program left behind](#extended-ide-settings) | Keeps a Windows table from filling up with what killed programs leave | On | By itself |
| [Small automatic helpers](#small-automatic-helpers) | Focus and Tab-key helpers | On, 32-bit only | By itself |
| **Debugger and wizards** | | | |
| [Watch Property Groups](#watch-property-groups) | Shows a group of an object's properties | On | View > Debug Windows |
| [Debug Visualizer Wizard](#debug-visualizer-wizard) | Writes a debugger visualizer for you | On | File > New > Other |
| [Code Template Wizard](#code-template-wizard) | Makes and edits code templates | On | File > New > Other |

## Where to begin

You can switch any feature on or off without affecting the others.  If you are new to DDevExtensions, this order works
well:

1. **Everyday editing:** Key Bindings, Extended IDE Settings, Method Separators, Find Unit / Use Unit.
2. **Building:** Compile Backup, Parallel Build All for project groups, Activate Project.
3. **Keeping code healthy**, for a review or clean-up, in this order:
   1. Dependency Viewer: how units depend on each other, circular references, layer rules.
   2. Code Quality Analyser: a broad scan for problem patterns.
   3. Unused Unit Detector, then Dead Code Detector, Unreachable Code Detector and Empty Event Handler Detector: code you
      can remove.
   4. Uses Clause Manager and Decirculariser: tidy what is left.
   5. DFM/PAS Consistency, Code Style Checker and TODO/FIXME Aggregator: polish.

A scan reads your project's files: a unit open in the editor is read as it is there, including changes you have not
saved.  Every scan can be cancelled.

When a list is saved as a CSV file, a value that starts with =, +, - or @ gets an apostrophe in front, so that a
spreadsheet shows it as text.  Numbers are not changed.

## Code analysis

Tools that read your project and list what they find, and tools that tidy how your units use each other.

### Code Quality Analyser

Scans your project for common code quality problems: magic numbers, hard-coded strings, commented-out code, bad exception handling and objects created without a safe clean-up.

![The Code Quality Analyser window after a check](Help/Images/code-quality-analyser.png)

**Where to find it:** `Tools > DDevExtensions > Code Analysis > Code Quality Analyser...`.  Its settings are on `Tools > Options > Third Party > DDevExtensions > Code Analysis > Code Quality Analyser`.  It is on by default.  If you switch it off, the menu item only tells you that it is disabled.

**Using it:**
1. Open your project.
2. Choose `Tools > DDevExtensions > Code Analysis > Code Quality Analyser...`.
3. Click **Check Project**.  Every Pascal file of the project is scanned.  Click **Cancel Scan** to stop early.
4. The results appear in a list with the columns Unit, Line, Category, Severity, Description and File.  Click a column heading to sort by it; click it again to reverse the order.  With the list active, type the first letters of a unit's name to jump to it.
5. Double-click a row to jump to that line in the editor.  Right-click a row for **Open File** and **Copy to Clipboard**.
6. Use the **Category** and **Severity** lists above the results to show only what you want to look at.  The summary line shows "Showing x of y" while a filter is on.
7. Click **Export CSV...** to save the rows for a review meeting.

**What it reports:**

| Category | Meaning | Severity |
|----------|---------|----------|
| Magic Number | A number written in the code that should be a named constant | Warning |
| Hardcoded String | A text written in the code that should be a resource string or constant | Info |
| Commented Code | A comment that looks like code that was switched off | Info |
| Empty Except | An exception handler with nothing in it, so errors vanish | Warning |
| Catch-All Exception | A general exception handler that does not say which error it handles | Warning |
| Missing Try/Finally | An object is created without a safe clean-up | Warning |

A handler that only does some clean-up and then re-raises the error is not reported as a catch-all.

Not every finding needs action.  Treat the list as a set of suggestions and use your own judgement.  Empty exception handlers are the most likely to hide real bugs.  Database field names, SQL names and debug messages are usually fine as plain text.  Time-outs, status codes and limits are usually worth turning into constants.

**Options:** the options page has an **Enable Code Quality Analyser** box and five tabs.

| Tab | Setting | What it does |
|-----|---------|--------------|
| Magic Numbers | Check for magic numbers | Switches the check on or off (on) |
| Magic Numbers | Whitelist | Numbers that are always allowed, separated by commas (`0,1,-1,2,10,100,1000`) |
| Magic Numbers | Allow magic numbers in array indices | Ignores numbers used as an index, such as the 0 in `Items[0]` (on) |
| Strings | Check for hardcoded strings | Switches the check on or off (on) |
| Strings | Minimum string length | Shorter texts are ignored (3) |
| Strings | Exclude format strings (%s, %d, etc.) | Ignores texts that hold format markers (on) |
| Strings | Exclude SQL keywords | Ignores texts holding SQL words such as SELECT (on) |
| Comments | Check for commented-out code | Switches the check on or off (on) |
| Comments | Detection threshold | How code-like a comment must look before it is reported; a higher number reports fewer (3) |
| Exceptions | Check for empty except blocks | Reports handlers with nothing in them (on) |
| Exceptions | Check for catch-all handlers without "on E:" clause | Reports handlers that do not name an error class (on) |
| Memory | Check for Create without try/finally/Free | Reports objects created with no safe clean-up (on) |
| Memory | Check for potential memory leaks, Ignore patterns | Greyed out: no leak check exists yet |

**When something looks wrong:**
- "No active project." appears when no project is open.  Open one and try again.
- "Code Quality Analyser is not available." appears when the tool could not start.  Restart the IDE.
- If some files cannot be read, the summary says how many were skipped.  Check that they exist and are not locked.
- Too many findings: add your own common numbers to the whitelist, raise the minimum string length, or switch off a check that does not suit your project.
- "No data to export." appears when you click Export with an empty list.

### Code Style Checker

Checks your code against naming rules (the T, I, F, E and P prefixes), optional prefixes for variables by type, unit names that carry their scope, and some common bad habits such as very long methods.

![The Code Style Checker window after a check](Help/Images/code-style-checker.png)

**Where to find it:** `Tools > DDevExtensions > Code Analysis > Code Style Checker...`.  Its settings are on `Tools > Options > Third Party > DDevExtensions > Code Analysis > Code Style Checker`.  The tool is on by default.  Some of its checks are off until you switch them on (see Options).

**Using it:**
1. Open your project.
2. Choose `Tools > DDevExtensions > Code Analysis > Code Style Checker...`.
3. Click **Check Project**.  Click **Cancel Scan** to stop early.
4. The results show Unit, Category, Rule, Line, Expected, Actual and Severity.  Double-click a row to go to the line.  Right-click for **Open File** and **Copy to Clipboard**.
5. Use the **Category** (All, NamingConvention, AntiPattern), **Rule** and **Severity** lists to narrow the list.
6. Click **Export CSV...** to save the results.

**Options:**

| Group | Setting | What it does |
|-------|---------|--------------|
| (top) | Enable Code Style Checker | Master switch (on).  With it off, the menu item says that the tool is disabled.  **Run code style check after compile** on the Compilation page has its own switch and is not affected |
| Naming Convention Rules | Check type names start with "T" | on.  Classes, records, enumerations, sets and generic types; an exception class is checked for "E" instead |
| Naming Convention Rules | Check interface names start with "I" | on |
| Naming Convention Rules | Check field names start with "F" | on |
| Naming Convention Rules | Check exception names start with "E" | on.  An exception class is one whose ancestor is Exception, or is itself named like an exception, such as EDatabaseError |
| Naming Convention Rules | Check pointer type names start with "P" | on |
| Naming Convention Rules | Check parameter names start with "A" | off.  Methods and standalone routines.  Event handlers are included, so Sender is reported |
| Variable Type Prefix Rules | Check variable prefixes by type | Off until you switch it on.  Checks variables and fields against your own list of type and prefix pairs |
| Variable Type Prefix Rules | Edit Rules... | Opens the rule editor (see below) |
| Uses Clause Rules | Check unit scope names | Off until you switch it on.  Flags a unit written as `SysUtils` where `System.SysUtils` is expected |
| Anti-Pattern Detection | Enable anti-pattern detection | Off until you switch it on.  The five checks below only work when this is on |
| Anti-Pattern Detection | Detect empty finally blocks | on |
| Anti-Pattern Detection | Detect nested "with" statements | on |
| Anti-Pattern Detection | Detect deep nesting | on, **Max** 4 levels |
| Anti-Pattern Detection | Detect long methods | on, **Max** 100 lines |
| Anti-Pattern Detection | Detect long parameter lists | on, **Max** 6 parameters |

The variable prefix rules and the unit scope check are style preferences, not errors.  Your code compiles whatever you choose.  Leave them off if you do not use such prefixes.

#### Editing the variable prefix rules

1. Click **Edit Rules...**.  The window is called "Edit Variable Type Prefix Rules".
2. Write one rule per line as `Type=Prefix`, for example `String=s`, `Integer=i` or `array of String=sa`.  Start a line with `#` to switch that rule off.
3. Click **OK** to keep the changes, **Cancel** to throw them away, or **Reset to Defaults** to go back to the built-in list (String, Integer, Boolean, Real, Double, Single, Variant, Char, Currency and the array forms).  When a line is not a rule, or contains ";" or "|", **OK** names the line and the window stays open.  To have no rules at all, empty the box and click **OK**.
4. The built-in list suits one team's habits.  Change it to suit yours.

Things to know about the rules:
- A rule matches the start of a type name, and the first match wins.  A rule for `TList` also matches `TListBox`.  Put the more specific rule first, for example `TStringList` before `TList`.
- The editor warns you when an earlier rule would catch types meant for a later one.
- If a result was matched by a general rule while a more specific one exists, the Expected column ends with a note "also matches ... rule".  Reorder your rules to fix it.
- A lowercase prefix must match exactly: with `Integer=i`, `iCount` passes and `Item` does not.  An uppercase prefix such as F or T accepts either case.
- Variables and fields declared as `string` are checked too.
- A type with no rule is not checked.

#### What the bad-habit checks mean

- **Empty finally:** a clean-up section with nothing in it.
- **Nested with:** a `with` inside a `with`, which makes it unclear where a name comes from.
- **Deep nesting:** too many levels of if, loop and try inside each other.
- **Long method:** more lines than the limit.
- **Long parameter list:** more parameters than the limit.  Consider grouping them.

**When something looks wrong:**
- "No active project." means no project is open.
- "The Code Style Checker is disabled. Enable it in the DDevExtensions options." means the master switch is off.
- "N unit(s) could not be read, so the result leaves them out:" lists the units and the reason, usually a file locked by another program.  Fix that and check again.
- Nothing is reported for variable prefixes or unit scope names: those checks are off until you switch them on.
- No anti-pattern results: the master box **Enable anti-pattern detection** is off by default.
- "Error saving file: ..." means the CSV could not be written; choose another folder.

### Dead Code Detector

Finds procedures, functions and fields in your project that nothing uses.

![The Dead Code Detector window after an analysis](Help/Images/dead-code-detector.png)

**Where to find it:** `Tools > DDevExtensions > Code Analysis > Dead Code Detector...`.  Its settings are on `Tools > Options > Third Party > DDevExtensions > Code Analysis > Dead Code Detector`.  It is on by default.

**Using it:**
1. Open your project.
2. Choose `Tools > DDevExtensions > Code Analysis > Dead Code Detector...`.
3. Click **Analyse Project**.  The button turns into **Cancel** while it works.
4. The results show Unit, Type (Procedure, Function or Field), Name, Scope, Line and Reason.  The Reason is "Never referenced".
5. Double-click a row to go to the code.  Right-click for **Open File**, **Copy to Clipboard** and **Add to Ignore List**.
6. Filter by **Type** and **Scope** (private, protected, public, unit, interface).
7. Click **Export CSV...** to save the list.

**What counts as unused:** a name that appears nowhere in the project (other units, the project file, include files and forms all count).  The tool leaves out things that can be used without being named: virtual and overridden methods, abstract methods, constructors and destructors, event handlers, published members, message handlers, members with attributes, interface implementations, and the methods an interface declares.  When a class uses an interface that your project does not declare, the tool cannot know which of its methods the interface needs, so it lists none of them.

**Options:**

| Setting | What it does |
|---------|--------------|
| Enable Dead Code Detector | Master switch (on) |
| Check for unused procedures/functions | Reports methods and routines (on) |
| Check for unused private fields | Reports fields (on) |
| Ignore List (one per line) | Names to skip.  Use `*` as a wildcard, for example `*Click` or `Get*`.  The starting list holds Create, Destroy, Initialize, Finalize, `*Click`, `*Changed`, `*Execute` and `*Update` |

**When something looks wrong:**
- The summary line may say "N files could not be read: only private and unit-local symbols are reported".  The tool then cannot be sure about public names, so it reports only the ones nothing outside the unit can use.  Fix the unreadable files and run it again.
- "Add to Ignore List" says when a name is already in the list, and tells you to scan again to refresh the results.
- A result is a suggestion.  A name that is only used through a string may still be reported, so check before deleting.

### Empty Event Handler Detector

Finds event handlers with nothing in them.  They are usually made by accident when you double-click a component in the form designer.

![The Empty Event Handler Detector window after a scan](Help/Images/empty-event-handler-detector.png)

**Where to find it:** `Tools > DDevExtensions > Code Analysis > Empty Event Handler Detector...`.  Its setting is on `Tools > Options > Third Party > DDevExtensions > Code Analysis > Empty Event Handler`.  It is on by default.

**Using it:**
1. Open your project.
2. Choose `Tools > DDevExtensions > Code Analysis > Empty Event Handler Detector...`.
3. Click **Scan Project**.  The button turns into **Cancel** while it works.
4. The list shows Unit, Method, Line and File.  Double-click a row to go to the method.  Right-click for **Open File** and **Copy to Clipboard**.
5. Click **Export...** to save the list.
6. The window stays open while you work in the IDE, so you can fix items one by one.  Choosing the menu item again brings it to the front.  The results are cleared when you close the window.

**Removing an empty handler:**
1. In the form designer, select the component.
2. In the Object Inspector, clear the event name.
3. Delete the empty method from the source.

**What it leaves alone:** handlers named `...Execute` (an action with no handler is disabled, so an empty one is often kept on purpose), and handlers that hold a comment or a compiler directive, because the comment shows the handler is meant to be there.

**Options:** **Enable Empty Event Handler Detector** (on) is the only setting.

**When something looks wrong:**
- "No active project." means no project is open.
- The summary may mention unreadable units that were skipped.
- Some empty handlers are deliberate, for example to stop a default action or for visual inheritance.  Check each one before you delete it.

### TODO/FIXME Aggregator

Collects the TODO, FIXME and similar notes you left in comments and shows them in one list.

![The TODO/FIXME Aggregator window after a scan](Help/Images/todo-aggregator.png)

**Where to find it:** `Tools > DDevExtensions > Code Analysis > TODO/FIXME Aggregator...`.  Its settings are on `Tools > Options > Third Party > DDevExtensions > Code Analysis > TODO/FIXME Aggregator`.  It is on by default.

**Using it:**
1. Open your project.
2. Choose `Tools > DDevExtensions > Code Analysis > TODO/FIXME Aggregator...`.
3. Click **Scan Project**.  Click **Cancel Scan** to stop early.
4. The list shows Unit, Category, Priority, Line and Text.  Click a column heading to sort.  Double-click a row to go to the comment.  Right-click for **Open File** and **Copy to Clipboard**.
5. Filter by **Category** (the list holds your own patterns too) and by **Priority** (High, Normal, Low).
6. Click **Export CSV...** to save the list.

**Writing notes it understands:** the default words are TODO, FIXME, HACK, BUG, NOTE and XXX.  Add a priority in brackets right after the word: `TODO(high)`, `FIXME(low)`.  A note with no priority shows as Normal.  A word counts when it is written in capitals, or starts the comment (after any marks or a date), or is followed by a colon or a bracket.  An ordinary sentence such as "a bug in the parser" is not reported.  In a comment of several lines, every line that opens with one of the words is a note of its own, listed at its own line.  There the word must be in capitals, or be followed by a colon or a bracket.

**Options:**

| Setting | What it does |
|---------|--------------|
| Enable TODO/FIXME Aggregator | Master switch (on) |
| Patterns (comma-separated) | The words to look for.  Default `TODO,FIXME,HACK,BUG,NOTE,XXX` |

**When something looks wrong:**
- "No active project." means no project is open.
- A note is missing: check that its word is in the Patterns list and is written in capitals or followed by a colon.
- "(2 files could not be read)" in the summary means those files were locked or missing, so their notes are not in the list.

### Unreachable Code Detector

Finds code that can never run because it comes straight after a statement that always leaves: Exit, raise, Break, Continue, Halt or Abort.

![The Unreachable Code Detector window after a scan](Help/Images/unreachable-code-detector.png)

**Where to find it:** `Tools > DDevExtensions > Code Analysis > Unreachable Code Detector...`.  Its setting is on `Tools > Options > Third Party > DDevExtensions > Code Analysis > Unreachable Code`.  It is on by default.

**Using it:**
1. Open your project.
2. Choose `Tools > DDevExtensions > Code Analysis > Unreachable Code Detector...`.
3. Click **Scan Project**.  The window names the project being scanned, and the button turns into **Cancel** while it works.
4. The list shows Unit, Line, Reason (After Exit, After Raise, After Break, After Continue, After Halt, After Abort) and a Code Preview.  "(?)" after After Abort or After Halt means the class may have inherited a method of its own with that name, which does return: check before you delete anything.
5. Double-click a row to go to the line.
6. Use the **Filter** list to show one reason only.
7. Click **Export CSV** to save the rows you can see.

**What it does and does not report:** it reports code after a statement that always leaves.  It does not report code after a conditional one: after `if X then Exit;` the next line still runs when X is false.  It scans only the working part of each unit, skips text in comments and strings, and follows your project's conditional-compilation settings.  Code after a leaving statement that sits across a conditional-compilation line is not reported, because it may belong to another configuration.

**Options:** **Enable Unreachable Code Detector** (on) is the only setting on the page.  The page lists the kinds of statement it looks for.

**When something looks wrong:**
- "No active project." means no project is open.
- "No data to export." appears when the list is empty.
- "Error saving file: ..." means the CSV could not be saved; choose another folder.
- The tool cannot judge every case.  It skips blocks whose conditional-compilation test is too complex to settle, and it does not look inside assembler code.  Always check a result by eye before you delete code.

### Dependency Viewer

Shows which units of your project use which other units, how deeply they are nested, which ones are tangled together in circles, and how much would be affected if you changed a unit.  It can also check your units against layer rules that you set up.

![The Dependency Viewer window after a scan, showing a circular reference](Help/Images/dependency-viewer.png)

**Where to find it:** `Tools > DDevExtensions > Units > Dependency Viewer...`.  The options page is `Tools > Options > Third Party > DDevExtensions > Code Analysis > Dependency Viewer`.  It is on by default.  If you switch it off, the menu item only tells you that it is disabled.

#### Using it

1. Open your project (or project group with the project active) in the IDE.
2. Choose `Tools > DDevExtensions > Units > Dependency Viewer...`.  The window stays open while you work in the IDE.
3. Click **Scan Active Project**.  The window reads every unit of the project and shows how far it has got.  Click **Cancel Scan** to stop.  When it finishes it says how many units it scanned.
4. Look at the tree on the left, the impact panel at the top right and the lists below it, as described next.
5. Click **Close** when you have finished.

Only the units of your own project are read.  Delphi's own units (System, Vcl and so on) do not appear.

#### The tree (left side)

The tree lists every unit of the project.  Open a unit with the plus sign to see what is below it.

- **Uses** shows the units that each unit needs.  Under a unit you see each unit it uses, marked `[interface]` or `[implementation]` to say which uses clause holds it.
- **Used By** shows the opposite: the units that need each unit.  Use it to answer "what would break if I changed this unit?"
- **Show Depth** puts a number in square brackets in front of each unit name.  `[0]` means the unit uses no other unit of the project.  A unit that uses only depth-0 units is `[1]`, and so on.  A high number is a unit at the top of a long chain.  Every unit in a circle gets the same number.
- `(!)` in front of a unit means it is part of at least one circle of units that use each other.
- When you click an entry in the Circular References list, every unit of that group is drawn in bold red on a pink background, so you can see them in the tree.  The tree also jumps to the first one.  Click somewhere else in the list, or scan again, to clear the marks.

The tree is made wide enough for the longest unit name after each scan.  You can drag the splitter between the tree and the right-hand side to change it.

#### Impact Analysis (top right)

Click a unit in the tree and the panel tells you how risky it is to change.

| Line | What it tells you |
|------|-------------------|
| Unit | The unit you clicked |
| Direct dependents | How many units name this unit in a uses clause |
| Total affected | All other units that could be affected: the direct ones, the units that use those, and so on |
| Risk | How careful to be, with a coloured square beside it |

The risk comes from the Total affected figure:

| Risk | Colour | Total affected | What it means |
|------|--------|----------------|---------------|
| Safe | Green | 0 | Nothing uses this unit |
| Low | Light green | 1 to 3 | A little testing needed |
| Medium | Orange | 4 to 10 | Be careful, test the affected areas |
| High | Red | 11 or more | Test thoroughly |

"Total affected" is often larger than "Direct dependents" because a change can ripple through the units that use your unit.  A unit with a High risk is very central to the project.

#### Circular References (right side)

A circle exists when unit A needs unit B and unit B (perhaps through other units) needs unit A.  Each line in the list is one group of units that are stuck together.  It shows one chain through the group, for example:

`UnitA -[I]-> UnitB -[impl]-> UnitA`

- `-[I]->` means the link is in the **interface** uses clause.  This is the tight kind and the hardest to break.
- `-[impl]->` means the link is in the **implementation** uses clause.  This is looser and is often harmless.
- `(group of N units)` at the end means the group is larger than the chain shown.  Clicking the line marks every member in the tree.

The heading above the list says how many were found, in a colour that shows how serious it is:

| Found | Colour |
|-------|--------|
| None | Green |
| 1 to 9 | Normal text |
| 10 to 99 | Orange |
| 100 or more | Red |

You can:

- **Click** a line to mark its units in the tree.
- **Double-click** a line to open the first unit of the group in the editor.
- Click **Export...** (beside the heading) to save the list as a CSV file (for Excel) or a TXT file (for reports and code reviews).  With nothing to export, it tells you so.

How to deal with a circle: start with the interface links, because they are the most harmful.  Moving a unit from the interface uses clause to the implementation uses clause often breaks the circle.  If that cannot be done, move the shared types into a third unit that both units use.  Circles made only of implementation links are often acceptable.  Short circles of two units are usually the easiest to fix.  The Decirculariser (below) will rank the groups and say what it would take to break each link.

#### Export Graph

**Export Graph...** (bottom right) draws the whole dependency picture as an image.  The button appears only when the free program Graphviz is installed on your computer.  The viewer looks in the usual Graphviz folders and on your path each time the window is opened.

1. Scan the project first.  Without a scan you are told so.
2. Click **Export Graph...** and choose where to save the file.  It is saved as a `.dot` file.
3. Graphviz then draws a PNG picture beside it, and the picture opens in your usual image viewer.  If a picture of that name already exists you are asked whether to replace it.  Click **Cancel Render** to stop a drawing that takes too long; drawings are stopped automatically after a time limit.

In the picture:

| What you see | What it means |
|--------------|---------------|
| Light green box | A unit of the project |
| Light blue box | A unit read without a source file (rare) |
| Red outline | The unit is in a circular reference |
| Solid blue arrow | Used in the interface uses clause |
| Dashed green arrow | Used in the implementation uses clause |

A key is drawn in the picture.

#### Layer rules

Layer rules let you say, for example, that data modules must never use forms.  You give your units to named layers by their names, then say which layers may use which.

Click **Layers...** to open the **Layer Configuration** window.

1. **Layers:** the list on the left holds your layers.  **Add...** asks for a name.  A name may not contain `=` or `,`, may not start with `#`, and may not repeat an existing one.  A layer that could use every other layer may use the new one too.  **Delete** removes the selected layer after asking.
2. **Patterns (one per line):** with a layer selected, type one name pattern per line.  `*` stands for any characters and `?` for one character.  Capital letters do not matter.  For example `*Frm` catches every unit whose name ends in Frm, `dm*` catches names starting with dm.  A unit goes into the layer whose pattern matches it.
3. **Allowed Dependencies (matrix):** the rows are the unit's own layer ("From") and the columns the layer it uses ("To").  Click a box to tick it.  A tick means "this layer may use that layer".  An empty box means "not allowed".  Use between units of the same layer is always allowed, so those boxes are greyed out.
4. **Load Defaults** replaces everything with a starting set (after asking you): **UI** (names such as `*Frm`, `*Form`, `*Frame`, `Frm*`), **Business** (`*Logic`, `*Service`, `*Manager`, `*Controller`), **DataAccess** (`*DM`, `*DataModule`, `*Data`, `*Repository`, `dm*`) and **Core** (`*Utils`, `*Types`, `*Consts`, `*Common`, `*Helpers`).  UI may use all the others, Business may use DataAccess and Core, DataAccess may use Core, and Core uses nothing.  Nothing changes for good until you click OK.
5. **OK** saves your layers for every future IDE session.  **Cancel** throws your changes away.

A unit that matches no layer is never reported.

To check:

1. Scan the project, then click **Check Layers**.  (If you changed the layers while a scan is showing, the check runs again for you.  Without a scan you are asked to scan first.)
2. The **Layer Violations** list shows each wrong use, like this:

`dmCurrent (DataAccess) -> MainFrm (UI) [implementation]`

This reads: the unit `dmCurrent`, in the DataAccess layer, uses `MainFrm`, in the UI layer, in its implementation uses clause, and the rules do not allow it.  The heading says how many were found: green for none, normal text for fewer than 10, orange for 10 to 49 and red for 50 or more.
3. **Double-click** a line to open the unit that holds the forbidden use.
4. **Export...** (beside the heading) saves the list as CSV or TXT.

To fix a violation, take the forbidden unit out of the uses clause, or pass the information in another way, for instance through an event or a unit in an allowed layer.

#### Options

On `Tools > Options > Third Party > DDevExtensions > Code Analysis > Dependency Viewer`:

| Setting | What it does |
|---------|--------------|
| **Enable Dependency Viewer** | Switches the feature on or off.  On by default. |
| **Respect conditional compilation ({$IFDEF}, {$IF}, etc.)** | When ticked (the default), a unit named in a part of the code that your project does not compile (because of a conditional setting such as `DEBUG`) is left out.  This removes circles that exist only for other programs that share the unit.  Untick it to see every possible use whatever the project's settings. |

#### When something looks wrong

- **No active project.**  Open a project and make it the active one, then scan again.
- **N unit(s) could not be read (locked or missing).**  Those units are in the tree, but the units they use are not known, so circles and totals may be incomplete.  Close the program that holds them, or restore the missing files, and scan again.
- **Please scan a project first.**  Click Scan Active Project before Check Layers or Export Graph.
- **The layer configuration could not be read; the default layers are used.**  The saved layer file is damaged or unreadable.  The defaults are used; pressing OK in the Layers window writes a fresh file.
- **The layer rules apply for this session but could not be saved.**  Your layer rules work until you close the IDE but the file in `%APPDATA%\DDevExtensions` is locked or read-only.
- **The layer rules apply for this session but are not saved: settings were imported.**  Restart the IDE first, then set the layers again.
- **Could not write file** when exporting: the folder is locked or read-only; choose another folder.
- **DOT file saved to ..., but ...**  The `.dot` file was written, but Graphviz could not draw it (for example, it did not start, ran out of time or you cancelled).  You can draw the file yourself.
- **Graphviz dot.exe not found.**  Install Graphviz.
- A circle is not shown where you expect one: a uses entry such as `Rules` that really means a unit called `App.Rules` through the project's unit scope names is not matched.

### Unused Unit Detector

Finds units named in a uses clause that the code never seems to need, so that you can remove them.  It is deliberately careful: it only reports a unit when it is sure nothing of that unit is used.

![The Unused Unit Detector window after a scan](Help/Images/unused-unit-detector.png)

**Where to find it:** `Tools > DDevExtensions > Code Analysis > Unused Unit Detector...`.  The options page is `Tools > Options > Third Party > DDevExtensions > Code Analysis > Unused Unit Detector`.  It is on until you switch it off.  When it is switched off, the menu item tells you to enable it in the options.

#### Using it

1. Open the project, then choose the menu item.
2. Click **Scan Project**.  The button becomes **Cancel** while it works, and a line shows what is being read.
3. The summary says "Found N potentially unused unit references - rebuild after removing any (see hint)" (and, if some units could not be read, how many were not analysed).  Hold the mouse over the summary to read a reminder about inline routines (see below).
4. The list shows, for each find:

| Column | Meaning |
|--------|---------|
| Source Unit | The file whose uses clause names the unit |
| Unused Unit | The unit that looks unused |
| Section | Interface or implementation |
| Line | The line of the uses clause |

5. **Double-click** an entry to go to its uses clause in the editor.  **Right-click** for **Open File**, **Copy to Clipboard** and **Add to Ignore List**.
6. **Export CSV...** saves the list to a file.

After you remove a unit, build the project.

#### What it will and will not report

A unit is reported only when all of these are true:

- the unit's source can be found (in the project, its folder or its search path);
- the unit has no start-up or shut-down code, no component registration, no helpers or operator overloads, and includes no files or resources, because these work even though nothing names them;
- the entry is not inside a conditional compilation block;
- nothing the unit declares is named in the using unit's code (outside its uses clauses, comments and strings) or in its form.

Because of this it can miss some unused units, but it should not name a unit your program needs.

One case it cannot see: a unit may be needed only so that an inline routine from another unit can be expanded.  Nothing names it, so it can be listed although it matters.  If you remove a unit and the build gives hint H2443 (inline function not expanded), put the unit back.

#### Options

On the options page:

| Setting | What it does |
|---------|--------------|
| **Enable Unused Unit Detector** | Switches the feature on or off.  On by default. |
| **Ignore List (one per line)** | Units that are never reported.  The list starts with Windows, Messages, System and SysInit.  **Add to Ignore List** in the results window adds the selected unit (you are told to scan again to update the results). |

#### When something looks wrong

- **No active project.**  Open a project first.
- **No data to export.**  Scan first.
- A unit is listed but your program needs it: it is probably used in a way that cannot be seen (registration, start-up code, inline routines).  Add it to the ignore list.
- A unit you expected is not listed: see the careful rules above.

### Uses Clause Manager

Looks at the unit you are editing and suggests which units should move from the interface uses clause to the implementation uses clause, or the other way.  Units in the implementation clause keep the interface lean, reduce compile cascades and avoid circular references.  It can make the moves for you.

![The Uses Clause Manager window after analysing a unit: one unit is recommended for the implementation section](Help/Images/uses-clause-manager.png)

**Where to find it:** `Tools > DDevExtensions > Units > Uses Clause Manager...`.  The options page is `Tools > Options > Third Party > DDevExtensions > Code Analysis > Uses Clause Manager`.  It is on until you switch it off.

#### Using it

1. Open the Pascal unit you want to look at, in the editor.
2. Choose the menu item.
3. Click **Build Database**.  This reads the units on the project's search path to learn what each one provides.  It is needed once for each project, and again after you change the search paths or add units.  A unit you have edited since is read again by itself.  Units outside the search path, such as the Delphi library's own, stay unknown to the tool and are never moved.  The button is **Cancel** while it works; a cancelled build leaves no database.  When done it says, for example, "Database built: 450 units scanned. Ready to analyse."  The first build can take a while.
4. Click **Analyse Unit**.  The list shows, for each unit in the uses clauses:

| Column | Meaning |
|--------|---------|
| Unit | The used unit |
| Current | Where it is now: interface or implementation |
| Recommended | Where it ought to be |
| Reason | Why |

Where Current and Recommended match, nothing needs doing.  Select a row to see in the **Unit Details** box which names of that unit are used in the interface part and which in the implementation part.

5. To make the changes, either click **Apply Changes** (all recommendations at once, after asking you to confirm) or right-click selected rows and choose **Move to Recommended Section** (only those, after asking).  Other right-click choices are **Open File** and **Copy to Clipboard**.
6. The change is one step in the editor: press Ctrl+Z to undo it.  Comments, conditional blocks and `in '...'` paths stay as they were.  A unit moved down goes first in the implementation uses clause, so that the units already there still win when two declare the same name.  Analyse again to see the new state.
7. **Export CSV...** saves the list to a file.

#### What the reasons mean

| Reason | What to do |
|--------|-----------|
| OK - used in both sections / used in interface section / only used in implementation | Nothing: the unit is in the right place |
| Only used in implementation section | The unit is in the interface clause but only the implementation needs it.  Move it to the implementation clause. |
| Identifiers used in interface section | The unit is in the implementation clause but the interface needs it.  Move it to the interface clause. |
| No direct usage detected - review manually | The tool found no name from the unit.  It may really be unused or may be needed in a way a name search cannot see (registration, start-up code).  Check by hand; the unit is left where it is. |
| Not in the exports database, so what uses it is unknown - review manually | The tool has not read this unit, so it leaves it where it is.  Move it yourself if you know it is safe. |
| Only used in implementation section, but not moved: ... - review manually | Only the implementation needs it, but moving it could change what your code means, for the reason given: another unit declares the same name, a unit after it is not known, both declare helpers, an include file was not read, a uses clause ends differently in some builds, or the unit could not be read to its end. |
| Not moved up ( the interface may use it ): ... - review manually | The same, for a move to the interface clause.  A move that would make a circular unit reference is refused here too. |

A unit is moved up to the interface only when the interface really refers to one of its names, and no unit already in the interface clause provides the same name.  This avoids making new circular references or changing what a name means.  A change that would leave a unit missing, or listed twice, in some builds because of a conditional block is refused, and so is one that cannot be checked because an include file may hold a part of a uses clause.  The message says why; make that change by hand.

#### Options

| Setting | What it does |
|---------|--------------|
| **Enable Uses Clause Manager** | Switches the feature on or off.  On by default. |

#### When something looks wrong

- **Build the exports database first (Build Database).**  Click Build Database before analysing.
- **The exports database was built for ..., not the active project.**  Another project is active now.  Build the database again.
- **No file open in editor** / **No source editor found.**  Open the unit you want in the editor first.
- **The analysed file ... is no longer the active editor file.**  You switched files after analysing.  Go back or analyse again.
- **... is read-only; no changes were made.**  Make the file writable.
- **The unit has changed since it was analysed.**  The list is refreshed to the current state; check it and apply again.
- **No move is recommended for any unit; the Reason column says why.** (or **for the selected unit(s)**)  There is nothing to do, or a move that only you can judge.
- **N unit(s) could not be read, so the result leaves them out:**  The database was built without them.
- **No changes were made: ...** followed by a reason: the uses clause has a shape that cannot be edited safely (for example, an include directive in the clause).  Edit it by hand.
- **The uses-clause edit stopped part-way, so the unit may be only partly changed.**  Press Ctrl+Z to undo.
- **No analysis results. Please analyse a unit first.**
- Limits: it works from the names in your code and not from full type analysis (so uses of generic types may be missed), it uses only the active project's search path, and a move can change the order in which units run their start-up code.  Check the suggestions before applying them, and build afterwards.

### Decirculariser

Finds the groups of units in the active project that depend on each other, puts the dangerous ones first and tells you what it would take to break each link.  It can also remove uses entries that nothing needs.

![The Decirculariser window after a scan, showing one group of units that use each other](Help/Images/decirculariser.png)

**Where to find it:** `Tools > DDevExtensions > Units > Decirculariser...`.  The options page is `Tools > Options > Third Party > DDevExtensions > Code Analysis > Decirculariser`.  It is on until you switch it off.

#### Why groups, and why FRAGILE first

Units that depend on each other form a group.  A circle through the implementation parts of units is allowed by Delphi and does no harm.  The danger is a group held together by only one implementation use, where the opposite direction is already an interface use.  One day someone needs a type in the interface, and the build stops with "Circular unit reference" (E2004) without warning.  Such a group is called **FRAGILE**, and a small FRAGILE pair is listed above a big harmless tangle.

#### Using it

1. Choose the menu item and click **Scan Project**.  The window shows what it is reading.  **Cancel Scan** stops it.
2. The summary says how many units were read, how many entangled groups there are and how many of them are FRAGILE.
3. **Top list:** one line per group.

| Column | Meaning |
|--------|---------|
| Risk | FRAGILE, benign, or UNCOMPILABLE (only part of a project could be read) |
| Units | How many units are in the group |
| Interface edges | Links through interface uses clauses |
| Implementation edges | Links through implementation uses clauses |
| Members | The units in the group |

4. Select a group.  The **bottom list** shows the implementation links in it, cheapest to break first:

| Column | Meaning |
|--------|---------|
| From, To | The unit that holds the entry, and the unit it names |
| Line | The line of the uses entry |
| Verdict | What kind of link it is (below) |
| Crossing | How many names cross the link |
| Fix | What can be done |

| Verdict | Meaning | What to do |
|---------|---------|------------|
| dead uses entry | Nothing of the other unit is used | Remove it (see below) |
| cannot tell | Only names that several units declare are used, most often inherited form members | Remove the entry and let the compiler decide |
| extractable | A few names cross the link, and the box below lists them | Move those names to a small shared unit |
| collaboration | Many names cross | A design decision: use an interface, an event or a registry |

5. Select a link and read the full advice, and the names that cross it, in the box below.
6. **Double-click** a link, or right-click and choose **Open File**, to go to its uses entry.  Right-click also offers **Copy to Clipboard**.  **Copy report** puts a plain-text report on the clipboard.

#### Remove dead entries

Rows whose Fix says `auto` can be removed by the tool.  Select one or more of them and click **Remove dead entries...**.  You are shown what will go and asked to confirm.

- The project is read again first, and only entries that are still dead are removed.
- Only the uses clause is changed.  Breakpoints, bookmarks and folding elsewhere in the unit stay.  If the entry was the only one in its clause, the whole `uses` clause goes.
- Each changed unit is opened in the editor and named in the closing message, but not saved.  Build to check, then save, or press Ctrl+Z in each to undo.
- A unit that cannot be opened or changed is listed with the reason, and the others are still done.

A dead entry is not offered as `auto` when removing it could still compile but change how the program starts: for example, the other unit has start-up or shut-down code, helpers, operator overloads, included files, resources or an old-style closing block, or the unit holding the entry includes a file or has a form that could not be read.  Those say `by hand` and say why.  Check them yourself.

A name used only in an attribute counts as used: `[Audit]` is a use of the unit that declares `AuditAttribute`.  So does a name used only in a form.  For example, a data module chosen in the Object Inspector is not dead even if the form's code never names it.

An entry is refused, and you are told, when the clause holds a compiler directive or a comment lies inside the text to be deleted.  You are also told when a unit name occurs more than once in the project.

#### Options

| Setting | What it does |
|---------|--------------|
| **Enable Decirculariser** | Switches the feature on or off.  On by default. |
| **An edge is extractable at or below this many identifiers** | A link crossed by this many names or fewer is called "extractable", more is called "collaboration".  The default is 3. |

#### When something looks wrong

- **No active project.**  Open a project and make it active.
- **Scan cancelled.**  You stopped it; scan again.
- Only the project's own units are analysed.  Library units are not shown, and a circle that depends on a unit scope name (a uses entry `Rules` standing for a unit `App.Rules`) is not found.  Nothing is wrongly offered for removal because of that.

## Editor

### Bookmark Guide

Shows where the bookmarks that are off screen are.  A narrow column in the editor's left margin (the gutter) shows an arrow on its top row when a bookmark lies above the lines on screen, and on its bottom row when one lies below.

![The code editor with a small arrow at the top and at the bottom of its left margin: one bookmark is above the lines shown and one below](Help/Images/bookmark-guide.png)

**Where to find it:** the column appears by itself in every code editor.  The settings are at `Tools > Options > Third Party > DDevExtensions > Editor > Bookmark Guide`.  It is on until you switch it off.  It has no shortcut.

#### Using it

1. Rest the mouse on an arrow.  A small preview lists the bookmarks in that direction, nearest first, each with the routine it is in and a few lines of code.
2. Click a bookmark in the preview to go to it.

The preview never takes the keyboard from the editor.  It goes away when the mouse leaves it and the arrow, when you press a key, when the editor scrolls, or when you switch to another program.

Delphi itself draws the bookmark marks in the gutter and on the scroll bar (see its own "Scroll bar annotations" option under `Tools > Options > Editor`).  The Bookmark Guide adds only the arrows.

#### Options

| Caption | What it does |
|---|---|
| Show the Bookmark Guide column in the editor's gutter | On shows the column.  Off takes it out. |
| Column place | Where the column sits: before or after the breakpoint marks, or before or after the line numbers.  The default is after the breakpoints. |
| Preview lines before a bookmark | How many lines of code to show above the bookmarked line, 0 to 20.  The default is 3. |
| Preview lines after a bookmark | How many lines of code to show below it, 0 to 20.  The default is 3. |
| Put a bookmark gone to | Where the bookmarked line lands in the window: just into view, in the centre or at the top.  The default is in the centre. |
| Preview after the mouse rests (ms) | How long the mouse must rest on an arrow before the preview opens, 100 to 3000 milliseconds.  The default is 400. |

#### When something looks wrong

- If the guide ever meets an error, it switches itself off and says so in the Messages window.  Open its options page and apply the options again to switch it back on.
- Needs Delphi 13 or later.  It works in both the 32-bit and the 64-bit IDE.

### Find Unit / Use Unit Replacement Dialog

Replaces the IDE's Use Unit dialog with a faster one that lists the units of your project group, lets you filter them, and adds the chosen units to the `uses` clause for you.

![The Find Unit window limited to one folder: the units of the sample project with their form and file name](Help/Images/find-unit.png)

**Where to find it:** the options page is `Tools > Options > Third Party > DDevExtensions > Editor > Find Unit/Use Unit`.  The replacement is on until you switch it off.  The dialog opens from the IDE's Use Unit command (File menu).  The Search menu entry "Find Unit-File..." opens the same list to find and open a unit; it has no "Use Unit" button.  A Find Unit hotkey can be set on the options page; there is none until you set one.

#### Using it

1. Open the dialog.  It is titled "Find Unit-File..." and lists the units with their Unit name, Form and Filename.
2. Type part of a name in the filter box to narrow the list.  `*` stands for any characters and `?` for exactly one; a dot at the end means the end of the name, so `utils.` finds SysUtils.  The two drop-down lists beside it limit the search to one column ("All columns" is the default) and to one folder ("All directories" is the default).
3. Select one or more units and click "Use Unit".  The units are added to the `uses` clause of the unit you are editing.  The box "Add to implementation uses list (Shift)" chooses the section.  Holding Shift while you choose unticks it for that one time, so the units go into the interface section; Shift+Enter and Shift+click on "Use Unit" do the same.  In a read-only unit nothing is changed, and you are told.
4. "Open (Ctrl+Enter)" opens the selected unit in the editor instead.

You can also collect units first: press the Insert key or drag a unit into the lower list ("Use the [Insert] key or Drag&Drop to add units to the list"), then use them all together.  Right-click a unit for "Open in editor" and "Add to Insert List"; right-click the lower list for "Remove from Insert List" and "Clear Insert List".  A toolbar button exports the list to Excel.

#### Options

| Caption | What it does |
|---|---|
| Find Unit hotkey | The key that opens the dialog.  None by default.  You are warned if the key is already in use. |
| Replace "Use Unit..." by Find/Use Unit dialog | On means the IDE's Use Unit command opens this dialog.  On by default. |

The dialog's own "Options..." button offers two choices: "Allow move from interface to implementation" and "Every unit on a single line".

#### When something looks wrong

- File > Use Unit opens CnPack's dialog instead: CnPack has a Use Unit dialog of its own and, when it is installed, that one comes first.  Nothing is wrong; to get this one, switch CnPack's off in CnPack's options.
- The replacement works only in the 32-bit IDE.  In the 64-bit IDE the replace option is greyed out and its caption ends "( 32-bit IDE only )", and the IDE's own Use Unit dialog opens.  The setting is shared, so a choice made in the 32-bit IDE is kept.
- "Could not locate the uses-clause insertion point; no changes were made." means the unit's `uses` clause could not be found.  Nothing was changed.
- "No changes were made: ..." means the edit was not safe, and the message says why: the `uses` clause depends on a compiler directive such as `{$IFDEF}`, is in an include file, an include file was not found, or the unit would be missing or listed twice in another build.  Edit the clause by hand.
- "Nothing to add: the chosen units are already used." means there is nothing to do.
- "There are no units to export." appears when you export an empty list.

### Method Separators

Draws a faint horizontal line in the code editor above each routine, so a long unit is easier to scan.

![The code editor with a dashed line above each of two functions](Help/Images/method-separators.png)

**Where to find it:** `Tools > Options > Third Party > DDevExtensions > Editor > Method Separators`.  It is on until you switch it off.

#### What gets a line

- Each procedure, function, constructor, destructor and operator in the implementation section.  Routines inside other routines, and anonymous methods, do not.
- Each class, record and interface declaration that has a body.  Forward declarations and one-line declarations do not.
- The initialization and finalization sections, and the main block of a program.

When comments, compiler directives or attributes sit directly above a routine, with no blank line between, the line is drawn above them, so a documentation block stays with its routine.  Alternative headings for one routine under a conditional count as one routine.  Only Pascal source, program and package files are marked; include files are not.

Changes you make by typing, pasting or undoing show up within about a third of a second.

#### Options

| Caption | What it does |
|---|---|
| Active | Shows or hides the lines at once, with no restart.  On by default. |
| Separate class, record and interface declarations | On by default. |
| Separate initialization, finalization and main program block | On by default. |
| Also separate declarations in the interface section | Off by default.  When on, types and standalone routine declarations in the interface section get lines too; the methods listed inside a class do not. |
| Line style | Dotted (the default), Dashed or Solid. |
| Custom colour | Off by default, so the colour follows your editor theme: darker than the background on a light theme, lighter on a dark one.  Tick it to choose your own colour.  A colour too close to the background to be seen is replaced by the automatic one. |

#### When something looks wrong

If drawing the lines fails, they are switched off and a note in the Messages window says so.  Saving the options switches them on again.

### Structure View Collapse

Collapses the Structure View tree with a shortcut of your choice.  It can also collapse the tree by itself whenever you switch to the code editor.

**Where to find it:** the settings are at `Tools > Options > Third Party > DDevExtensions > Editor > Structure View`.  The shortcut is set on the Key Bindings page (`Tools > Options > Third Party > DDevExtensions > IDE > Key Bindings`), in the box "Collapse Structure View:".  The feature is on, but it has no shortcut until you set one, and it does not collapse by itself until you tick the last option below.

#### Using it

1. Set a shortcut in "Collapse Structure View:" on the Key Bindings page.  It takes effect when you save the page, with no restart.
2. In the code editor, press the shortcut.  The Structure View tree collapses.

#### Options

| Caption | What it does |
|---|---|
| Active: a shortcut can collapse the Structure View | The master switch.  On by default. |
| Make the Structure View active after the shortcut collapses it | After the collapse, the Structure View takes the keyboard and its first item is selected.  Off by default. |
| Collapse it by itself on a switch to the code editor | Collapses the tree whenever the code editor becomes the active window.  Works in the source editor, not in the form designer.  Off by default. |

The page also shows the shortcut now in use ("Collapse shortcut: ...").

#### When something looks wrong

If a new Delphi update changes the Structure View so that it can no longer be collapsed, automatic collapsing stops and says so once.  It starts trying again after you save the options.

## Forms

### Component Selector

Adds a search box to the IDE toolbars.  Type part of a component's name to find it, then pick it so you can place it on a form without hunting through the palette.

![The Component Selector toolbar with "combo" typed in and the matching components listed below](Help/Images/component-selector.png)

**Where to find it:** `Tools > Options > Third Party > DDevExtensions > Forms > Component Selector`.  It is off until you tick "Active", and it has no hotkey until you set one.  The toolbar is also listed with the other toolbars as "ComponentSelector".

#### Using it

1. Tick "Active" on the options page.  A small toolbar with a text box appears with the other IDE toolbars.  Drag it to where you want it.
2. Type part of a component name.  The list narrows as you type and shows each component with its palette, and a count at the bottom ("12 components").
3. Click a component in the list to select it on the palette, or press Enter to select it ready to place.  Then click on the form to drop it.
4. With a hotkey set, pressing it moves the cursor to the box and opens the list.

#### Options

| Caption | What it does |
|---|---|
| Active | Shows the toolbar.  Off hides it. |
| Hotkey | The key that jumps to the search box and opens its list.  None by default.  It must include Ctrl or Alt, or be a function key, because it works everywhere in the IDE; any other key is not saved, and a message says so.  One that an older version saved is ignored, so that the key works in Delphi's dialogs again. |
| Simple search | On finds only components whose name starts with what you typed (a leading T is optional).  Off finds the text anywhere in the name. |
| Sort by palette | Groups the list by palette, then by name.  On by default. |

#### When something looks wrong

If the IDE's toolbar area cannot be found, the toolbar and this page are not created.  The hotkey works only while the toolbar is shown; while it is hidden, the key is free for other uses.

### DFM Link Guard

Warns you when the IDE quietly drops a link from a form to a component in another module (for example a grid's data source in a data module).

**What it adds to Delphi:** Delphi 13 opens the linked module by itself, and asks before saving when it cannot find that module.  But when the module is there and the component in it has been renamed or removed (by another program, a version-control update or a colleague, say), Delphi removes the link on the next save without a word.  The form still compiles, and the connection is simply gone the next time the program runs.  That is the case this feature reports.

![The DFM Link Guard tab of the Messages window, naming a popup menu link that a save removed](Help/Images/dfm-link-guard.png)

**Where to find it:** `Tools > Options > Third Party > DDevExtensions > Forms > DFM Link Guard`, which you can also open from `Tools > DDevExtensions > Options`.  One switch, "Warn when a save drops a link to another module".  It is on until you switch it off.

#### What you see

After a save that lost a link, a line appears on the "DFM Link Guard" tab of the Messages window.  It names the component, the property and the removed value.  Double-click the line to open the unit.

- "This save removed ... , because ... has no ... any more."  The component was renamed or removed in the other module.
- "This save removed ... , but ... still exists in ...."  The link was dropped while the other module was not open.

#### What to do with a warning

If the component was renamed, set the property to its new name in the Object Inspector and save again.  If it was removed on purpose, there is nothing to do.  If it still exists, open the linked module, put the link back and save again.

#### What it does and does not do

- It only warns.  It never changes a file.
- A link you remove yourself is not reported while its module is open and the component is still there.
- When the other module is inherited from another form or data module, or the component is inside a frame, a missing component is not reported: its form file alone does not show whether it is gone.
- It does not report a link that moved to another property or component, or that went with a component you deleted.
- It checks links inside collection items too, such as an action in an action list's client list.

#### When something looks wrong

- A linked module that is in no open project cannot be found, so its lost links are not reported.  This includes a shared data module the project reaches only through the search path.  Add that module to a project of the group to have it checked.
- Binary form files are skipped.
- "Could not read ... before the save, so this save is not checked" and "Could not check ... for lost links" mean the check itself failed (a file locked by another program, for instance).  Your save was not affected.
- "Could not watch the modules opened since the last check" is shown once if the guard cannot follow newly opened modules.

### DFM/PAS Consistency Checker

Finds forms whose design file (DFM) and source file (PAS) have drifted apart: a component the form class does not declare, a field with no component behind it, or a component whose type differs.

![The DFM/PAS Consistency Checker window after a scan](Help/Images/dfm-pas-consistency.png)

**Where to find it:** open it from `Tools > DDevExtensions > Code Analysis > DFM/PAS Consistency...`.  The switch is at `Tools > Options > Third Party > DDevExtensions > Forms > DFM/PAS Consistency`, "Enable DFM/PAS Consistency Checker".  It is on until you switch it off.

#### Using it

1. Choose `Tools > DDevExtensions > Code Analysis > DFM/PAS Consistency...`.  The window stays open while you work in the IDE.
2. Click "Scan Project".  Every form in the active project is checked; "Cancel Scan" stops it.
3. Read the list.  Click a column heading to sort by it.  Use the Filter drop-down to show "All", "Input Controls" or "Passive Controls".
4. Double-click a row to go there, then fix it by hand in the form or the source.

The columns are Unit, Component, Issue, PAS Type, PAS Line, DFM Type, DFM Line and File.  A dash in a line column means it is not there.  Right-click a row for "Open File" and "Copy to Clipboard".  "Export..." saves the list as a CSV file.  "Close" clears the results; scan again when you reopen it.

#### The three kinds of issue

| Issue | Meaning | Double-click goes to |
|---|---|---|
| Missing in PAS | The form has the component, but the form class has no field for it. | The form designer, with the component selected. |
| Missing in DFM | The class declares a field, but the form has no such component.  Often a leftover from a deleted or renamed component. | The field in the source. |
| Type mismatch | The component exists in both, with different types. | The field in the source. |

#### Reading the results sensibly

- Not every "Missing in PAS" matters.  Input controls such as edit boxes, combo boxes, check boxes and date pickers usually need a field, because the code reads their values.  Check how the code reaches them.  Passive controls such as labels, panels, group boxes, images and toolbars rarely need one.  The "Input Controls" filter shows the ones worth a look; "Passive Controls" shows the ones you can usually ignore.
- A button's click still works without a field for it.  You only need the field if code refers to the button by name.
- For "Missing in DFM", open the field, check the form really has no such component, and delete the leftover field.  Fields that are not meant to be components (string lists, bitmaps, streams, threads and similar) are left out automatically.

#### When something looks wrong

- "No active project." means no project is open.
- "DFM/PAS Consistency Checker is disabled. Enable it in DDevExtensions options." means the switch on the options page is off.
- "No data to export." means the list is empty.
- The summary line may end "n file(s) could not be read".  Those files were skipped.
- Only the form class named in the design file is compared.  Inherited forms and frames are handled, and an open form's unsaved changes are used.

### Form Designer settings

The Form Designer options page holds several features: the three "Do not store..." options, the label margin option and the window size guides.  They are described below under their own names.  All sit at `Tools > Options > Third Party > DDevExtensions > Forms > Form Designer`.

**Master switch:** "Active" at the top of the page.  It is on by default.  Switch it off and every other box on the page is greyed out and none of these features works.

### Remove Explicit*, PixelsPerInch and TextHeight Properties

Three options that stop the IDE writing machine-dependent values into your form files.  They remove the changes that show up in version control only because two developers use different screens, DPI settings or fonts.

**Where to find it:** `Tools > Options > Third Party > DDevExtensions > Forms > Form Designer`.  All three are off until you tick them, and they work only while "Active" on that page is ticked.

#### Options

| Caption | What it does |
|---|---|
| Do not store the Explicit* properties into the DFM | Keeps ExplicitLeft, ExplicitTop, ExplicitWidth and ExplicitHeight out of saved form files.  Shrinks the files and removes meaningless differences.  The IDE uses these values when it works out anchors, so tick this only if you understand the effect. |
| Do not store the PixelsPerInch property into the DFM | Keeps the PixelsPerInch value out of saved form files.  Stops differences caused by developers working on screens with different scaling.  Old files that contain it still open; it is simply never written again. |
| Do not store the TextHeight property into the DFM | Keeps the TextHeight value out of saved form files.  Stops differences caused by different font set-ups.  It is worked out again when the form runs. |

#### Good to know

- PixelsPerInch is written by Delphi only when you design on a screen not at 100% scaling (96 DPI).  If you design at 100%, the PixelsPerInch option has nothing to remove and you will see no change.  It matters on scaled displays such as 125% or 150%.
- Turn these on when your team uses different monitors or scaling, or when forms show changes in version control after you merely open and save them.

### Window Size Guides

Draws outlines of common screen sizes (VGA 640 x 480, SVGA 800 x 600, XGA 1024 x 768 and so on) on the design surface around the form or frame you are designing.  Each is labelled with its size, and the designed window's own size is shown under its bottom-left corner, so you can see at a glance whether the window fits a given screen.

![A form in the designer with dashed outlines for 640 x 480, 800 x 600 and 1024 x 768 around it, and its own size below it](Help/Images/window-size-guides.png)

**Where to find it:** `Tools > Options > Third Party > DDevExtensions > Forms > Form Designer`.  The guides are on until you switch them off, and they need "Active" on that page to be ticked.

#### Using it

Open a form or frame in the designer.  The outlines appear around it.  A guide shows only where it reaches beyond the window you are designing; inside the window the window itself covers it.  The design surface scrolls so the largest chosen guide is visible.  The outlines never get in the way: clicks, selecting and dropping components work as usual.

#### Options

| Caption | What it does |
|---|---|
| Show window size guides around the designed form | Turns the guides on or off.  On by default. |
| The list of sizes | A tick box for each size.  Ticked ones are drawn.  By default VGA, SVGA, XGA and WXGA are ticked out of a list of 20; the phone sizes are not. |
| Add... | Adds a size of your own.  The "Add Size Guide" window asks for a name, a width and a height, and shows the aspect ratio as you type. |
| Remove | Removes the highlighted size, after asking "Remove ...?". |
| Same colour for every guide | On draws every guide in one colour.  The default is grey. |
| Colour... / Colours... | With "Same colour" on, the button reads "Colour..." and picks the one colour.  With it off, it reads "Colours..." and opens a window where you build a list of colours (Add..., Remove, Clear) that the guides take in turn. |
| Line style | Solid, Dash, Dot, Dash dot or Dash dot dot, with a preview.  The default is Dot. |
| Show the designed window's own size | Writes the form's current size under its bottom-left corner.  On by default. |

#### When something looks wrong

- Switching the guides on while a form is open shows them at the next activity in that form, such as a click on it.
- Data modules get no guides.  A frame is measured by the window the IDE puts around it.

### TLabel.Margins.Bottom to Zero

Sets the bottom margin of every new label to zero when you drop it on a form, so labels do not leave unexpected gaps when you use alignment.

**Where to find it:** `Tools > Options > Third Party > DDevExtensions > Forms > Form Designer`, the box "Set TLabel.Margins.Bottom to zero".  It is on until you switch it off, and it works only while "Active" on that page is ticked.

It affects only labels you create afterwards.  The zero is stored in the form, so the running program shows what the designer shows.  Labels already on a form, and labels you paste, keep their margins.

### Form Mouse Scroll

Lets the mouse wheel scroll the form designer, which Delphi 13 does not do by itself.

**Where to find it:** `Tools > Options > Third Party > DDevExtensions > Forms > Form Mouse Scroll`, one box: "Active: the mouse wheel scrolls the form designer".  It is on until you switch it off.

#### Using it

With the mouse over a form in the designer:

- Turn the wheel to scroll up and down.
- Hold Shift or Ctrl while you turn it, or tilt the wheel, to scroll sideways.

One notch of the wheel scrolls 32 pixels.  Only the form designer is affected; the wheel works as before everywhere else.

### Show All Inheritable Modules

Makes the inheritance dialogs (the ones where you pick a form to inherit from) list forms and data modules from every loaded package, not just from the current project.

**Where to find it:** `Tools > Options > Third Party > DDevExtensions > IDE > Extended IDE Settings`, the box "Show all inheritable modules (Projectgroup support)".  It is off until you tick it.

#### When something looks wrong

It works in the 32-bit IDE only.  In the 64-bit IDE the box is greyed out with the hint "Not available on the 64-bit IDE".

### Visual Forms

Shows the active project's forms, frames and data modules as small pictures in a window you can dock, so you can find a form by its look and open it.

![The Visual Forms window, showing a data module and a form](Help/Images/visual-forms.png)

**Where to find it:** On until switched off.

- `View > Visual Forms` (after Forms...) opens the window.
- `Tools > DDevExtensions > Units > Visual Forms` does the same.
- **Ctrl+Shift+F12** does the same, from the code editor too.  Change it on the Key Bindings page (`Tools > Options > Third Party > DDevExtensions > IDE > Key Bindings`), in the box "Visual Forms:".
- Its options are at `Tools > Options > Third Party > DDevExtensions > Forms > Visual Forms`.
- In the form designer, right-click a form of the active project and choose **Capture Form** to take its picture.

The window is saved with your desktop, like the IDE's own.

#### The toolbar and the status bar

- The **toolbar** at the top has the commands used most: **Open**, **Capture Form**, **Capture All**, **Stop**, **Smaller**, **Larger**, **Default Size** and **Refresh**.  Open and Capture Form act on the chosen form; Stop is there while Capture All runs.
- The **status bar** at the bottom says how many forms are shown ( or how many are left while Capture All runs ), what is known of the chosen form's picture, and the thumbnails' size:
  - "No picture yet".
  - "Picture of" a date and time: taken since the form last changed.
  - "..., out of date": the form has changed since; it is taken again when you open or save it, or with Capture All.
  - "Your picture, of" a date and time: one you chose with Replace Picture.
- **Default Size** ( on the toolbar and the right-click menu ) sets the thumbnails back to 160 x 100.
- Right-click and choose **Toolbar** or **Status Bar** to hide or show each.  Your choice is kept.

#### Where the pictures come from

- **By themselves:** while the window is showing, a form's picture is taken when you open the form and again each time you save it.  A form with changes you have not saved waits until you save it.  A data module's picture is taken while you are looking at it.  To be asked first after a save, tick "Ask before taking a saved form's picture again" in the options.
- **One form:** right-click it and choose **Capture Form**.  If the form is not open, it is opened for the picture and closed again.
- **The form you are designing:** right-click the form in the form designer and choose **Capture Form**.  It is offered for the forms of the active project, whatever is selected on the form.
- **All of them:** right-click and choose **Capture All Missing or Out of Date**.  Each form that needs it is opened, its picture taken, and closed again.  Forms you had open stay open, and at the end you are back where you were.  A form that others inherit from may be left open: Delphi opens it with them.  The status bar shows how many are left; **Escape**, or right-click and **Stop Capturing**, stops it.

#### Doing more with a form

Right-click a form:

- **Copy Form** ( **Ctrl+C** ) puts its picture, at full size, on the clipboard, to paste into a document or an e-mail.
- **Print Form...** asks which printer, then prints the picture with the form's name above it: at its real size, or smaller when that does not fit the page.
- **Inherit from this Form...** makes a new form in the active project that inherits from this one, as `File > New > Other > Inheritable Items` does, with the first form's unit already in its `uses` clause.  It works for frames and data modules too.  The new unit is not saved until you save it.
- **Show Open Forms** shows only the forms open in the IDE, the same as the "Open only" box.
- **Replace Picture...** shows the picture on the clipboard and, if you choose OK, uses it for the form in place of its own: a mock-up, say, or a screenshot of the form running.  It is kept until you capture the form again or clear the replacements.  Copy a picture first: it is greyed out while the clipboard holds none.

Copy Form and Print Form need a picture: for a form with none they are greyed out.

A picture you chose is never replaced by itself.  **Capture Form** on such a form asks first; **Capture All** passes it over.

#### Starting again

- **Clear Replacements...** forgets every picture you chose with Replace Picture, after asking.  The forms' own pictures are taken again as you open or save them, or with Capture All.
- **Remove Visual Forms...** deletes every picture of the project, the ones you chose too, after asking.  Your forms are not changed.  The pictures are taken again as you open or save the forms, or with Capture All; a form open at the time is taken again within a second, unless "Capture a form as it is opened or saved" is off.

Neither can be used while Capture All runs.

A form without a picture shows an empty box and "No picture yet".  The pictures are kept in your DDevExtensions settings folder, in `VisualForms`, or in the folder you chose on the options page; never in your project.  You may delete that folder: the pictures are then taken again.

#### Options

| Option | Default | What it does |
|---|---|---|
| Capture a form as it is opened or saved, while the window shows | On | Off: pictures are taken only when you ask, with Capture Form or Capture All |
| Ask before taking a saved form's picture again | Off | On: after you save a form that has a picture, you are asked first.  Answer No and that save is left alone: you are asked again when you next save it.  A form with no picture yet is taken without asking |
| Thumbnail width (pixels) | 160 | 40 to 800 |
| Thumbnail height (pixels) | 100 | 20 to 800.  Zooming changes both, keeping their proportions |
| Zoom step (percent) | 20 | How much one step of Ctrl+wheel, Larger or Smaller changes the size; 5 to 100 |
| Layout | As many to a row as fit | Or all on one row, or a fixed number to a row |
| Thumbnails to a row | 4 | For the fixed number to a row only; 1 to 50 |
| Show a larger picture of the form under the mouse | On | Off: no larger picture |
| Only while Ctrl is held | On | Off: the larger picture shows whenever the mouse is over a form |
| Show the project's name in the window's caption | On | The window's caption reads, for example, **MyApp - Visual Forms**.  Off: **Visual Forms** alone |
| Messages | What went wrong | What the **Visual Forms** tab of the Messages view shows.  **None** shows nothing, not even a picture that could not be taken.  **What went wrong, and what it does** adds a line for each picture taken, replaced or deleted, and Capture All's total |
| Pictures folder | Empty: your settings folder's `VisualForms` | A whole path, from a drive (`C:\...`) or a share (`\\server\share\...`) |

The changes show at once when you save the page.  Pictures already taken stay in the folder they were taken in: in another folder they are taken again.  A folder that is not a whole path is not saved; a message says so and the old one stays.

#### Finding and opening a form

| To do this | Do this |
|---|---|
| Open a form | Double-click it, or choose it and press **Enter** |
| Find a form by name | Type its first letters while the pictures have the focus; after a second's pause, or Escape, you start again |
| Show fewer forms | Type part of the name in the box at the top, choose a kind beside it, or tick **Open only** |
| Make the pictures larger or smaller | Hold **Ctrl** and turn the mouse wheel, or right-click and choose **Larger** or **Smaller** |
| See a form's picture larger | Hold **Ctrl** with the mouse over it: a larger picture shows beside the mouse until you let go of Ctrl or move away |
| See which form it is | Rest the mouse on it: a tip gives its name and kind, its file and when its picture was taken |
| List the forms again | **F5** |

The name of a form that is open in the IDE is in bold.

**When something looks wrong:**

- Visual Forms writes to a tab of its own, **Visual Forms**, in the Messages view, and brings it forward when something you asked for went wrong.  A picture it could not take by itself, after you saved a form, is written there without bringing it forward.  When Messages is set to **None** on the options page, nothing is written there at all.
- A form has no picture and the Messages view says why: for example its form is open as text, Delphi cannot load it ( opening the form yourself shows the same error ), or one of its components could not draw itself.  It is tried again after you save the form or press F5.
- A form's picture is old although it says nothing.  Its ancestor form, or a frame on it, has changed but the form's own file has not.  Right-click it and choose **Capture Form**.
- **Capture Form** takes no picture of a form with changes you have not saved; the Messages view says so.  Save the form.
- **Copy Form** or **Print Form** is greyed out.  The form has no picture yet: capture it first.
- **Inherit from this Form** or **Replace Picture** does nothing while **Capture All** runs; the Messages view says so.  Stop it, or let it finish.
- **Replace Picture** is greyed out.  There is no picture on the clipboard: copy one first, for example with PrtScn or a drawing program's Copy.
- A form keeps an old picture although it has changed.  It is one you chose with Replace Picture.  Right-click it and choose **Capture Form**, and answer Yes.
- You pressed Cancel in a "Save Print Output As" box ( Microsoft Print to PDF ): nothing is printed, and nothing is said.
- Nothing was copied, printed or made by **Inherit from this Form**.  The Messages view says why: a picture that could not be read ( capture the form again ), another program holding the clipboard, the printer refusing, or the IDE refusing the new form.
- A form is missing from the window.  Only forms that belong to the active project, have been saved, and have a `.dfm` file are listed.  FireMonkey forms are not.
- Capturing all forms stops at a question from the IDE.  A form uses a component that is not installed: answer it as you would when opening that form yourself.  A form the IDE changed while opening it is left open, so you decide whether to save it.

## Build

The Build group of the options holds four pages: Compilation, Compile Backup, Parallel Build All and Projects.  Open them with `Tools > Options > Third Party > DDevExtensions > Build`.

### Activate Project

Lets you make another project of the project group active without hunting for it in the Project Manager.  You get a list of the group's projects, and an Alt+Tab-style popup with a button for each project.

![The Activate Project window listing the two projects of a group](Help/Images/activate-project.png)

**Where to find it:** `Project > Activate Project`, a submenu placed above Project Options.  Its items are Activate Project..., Switch Project..., Switch Project (Backwards)..., Create Preview from Clipboard... and Projects Options....  The feature is on until you switch it off.  The first three need a project group with two or more projects.

Shortcuts, until you change them on the Key Bindings page (`Tools > Options > Third Party > DDevExtensions > IDE > Key Bindings`):

| Command | Shortcut |
|---------|----------|
| Switch Project | Ctrl+Alt+Shift+D |
| Switch Project (Backwards) | Ctrl+Alt+Shift+B |
| Activate Project | none |
| Create Preview from Clipboard | none |

**Using it:**

1. Choose `Project > Activate Project > Activate Project...` to see the group's projects with their picture, name, personality and path.  Double-click one, or select it and click OK, to make it the active project.
2. For the quick popup, press the Switch Project shortcut.  The popup shows the name and folder of the selected project, then a button for each project, starting with the one after the active project.
   - Press the shortcut again, or Tab, Left or Right, to move the selection.
   - Let go of any one of Ctrl, Alt or Shift to choose the selected project, as Alt+Tab does.  You can also press Enter or Space, or click a button.
   - Press Esc, click outside the buttons, or leave the popup to cancel.
   - If you open the popup from the menu, it waits for a click or a key.
3. Each project's button shows a picture.  It is the file `SwitchProject.png` (or `.jpg`, or `.bmp`, in that order) in the project's folder.  If there is none, it shows the icon of the program the project builds for its active platform and configuration.  If that is not available either, it shows the project's first letter.  A damaged picture, or a PNG more than 4096 pixels wide or high, is shown as no picture.
4. To give a project a picture, copy a picture to the clipboard (a screenshot of your program, say), make that project active, and choose `Create Preview from Clipboard...`.  It shows you the picture and asks whether to use it.  On Yes it is saved as `SwitchProject.png` in the project's folder.  A large picture is scaled down to fit 256 by 256 pixels.

**Options:** on `Tools > Options > Third Party > DDevExtensions > Build > Projects`, under the heading Activate Project.

| Caption | What it does |
|---------|--------------|
| Picture size on the Switch Project popup (pixels) | The size of each project's picture: 16, 32, 48, 64, 96, 128, 176 or 256.  The default is 48. |
| Buttons per row | How many buttons the popup puts on a row, from 1 to 20.  The default is 7.  A box without a number keeps the setting as it was. |

The page also lists the four shortcuts as they are now.  You change them on the Key Bindings page, not here.  A shortcut must include Ctrl or Alt, or be a function key, and the four must all be different.  If you break either rule, the Key Bindings page warns you and keeps the shortcuts it had.  It also warns when a shortcut is already used by another DDevExtensions command.  It cannot tell whether a shortcut is already used by the IDE itself or by another add-in, so check the IDE's own key assignments before you choose one.  The default shortcuts avoid the keys that GExperts and Refactoring Light use.

**When something looks wrong:**

- **The commands are greyed.**  They work only when the project group holds two or more projects.  Create Preview from Clipboard also needs a picture on the clipboard.
- **"Save ... first: Activate Project saves the preview beside the project file."**  The active project has never been saved, so it has no folder yet.  Save it, then try again.
- **"Activate Project could not read the clipboard", "... could not read the clipboard's picture" or "... could not convert the clipboard's picture".**  The clipboard was busy, or its picture was not in a form that could be used.  Nothing was saved.  Copy the picture again and retry.
- **"Activate Project could not save ..."**  The picture or the settings could not be written.  Check that the folder is not read-only.
- **A shortcut does nothing in the code editor.**  Another editor key binding with the same keys may take it first.  Choose a different shortcut.
- If a project is closed while the list is open, choosing it does nothing.

### Auto-save After Compile

Saves all your modified editor files after a successful compile.  Code Insight compiles (the background checks the editor makes while you type) do not count.

**Where to find it:** `Tools > Options > Third Party > DDevExtensions > Build > Compilation`.  Off until you switch it on.  It works in both the 32-bit and the 64-bit IDE.

**Options:**

| Caption | What it does |
|---------|--------------|
| AutoSave editor files after successful compile | Saves every modified editor file after a compile that succeeds. |

### Build Statistics

Records how long each unit takes to compile and shows code figures for it.  It can also run the Code Style Checker after each successful compile and list what it finds.

![The Build Statistics window after a build, listing each unit with its compile time and code figures](Help/Images/build-statistics.png)

**Where to find it:**
- Switch it on at `Tools > Options > Third Party > DDevExtensions > Build > Compilation`.
- Open it with `Tools > Build Statistics...`.  The item is at the end of the Tools menu, not in the DDevExtensions submenu, and it is shown only while the statistics are switched on.
- It is on until you switch it off, but it shows nothing until you have compiled.
- It works in both the 32-bit and the 64-bit IDE.

**Using it:**

1. Compile your project as usual.
2. Choose `Tools > Build Statistics...` to see the result.  If you ticked Show statistics dialog after compile, it opens by itself when the whole build ends.
3. The **Build Statistics** tab lists each unit with these columns:

   | Column | Meaning |
   |--------|---------|
   | Unit Name | The unit that was compiled. |
   | Duration | How long the compiler spent on this unit itself, without the units it had to compile in between.  "-" means the time is not known. |
   | LOC | Lines of code, not counting blank lines and comments. |
   | Complexity | The number of independent paths through all the unit's routines together, so a large unit has a high figure.  Use it to compare units, not as a limit. |
   | File Path | Where the source file is. |

   LOC and Complexity appear only when the source is available.  A unit without source shows "-" in both columns.
4. The **Filter** box above the list chooses what to show: All, Project (your own units) or External (RTL, VCL and third-party units).  Below the list, "Units: 3.2 s of 5.1 s build" compares the listed units with the whole build; the rest is project files, resources and linking.
5. Click a column heading to sort.  Right-click the list to sort by name, by time (slowest first), by LOC (most first) or by complexity (highest first), or to copy the list.  Double-click a unit to open it, when its source is available.
6. **Copy to Clipboard** copies the list.  **Export CSV...** saves it as a CSV file that a spreadsheet can read.  Both act on the tab you are looking at.  In the CSV the duration is in milliseconds.

The **Style Issues** tab shows what the Code Style Checker found in the last compile.  It is empty unless Run code style check after compile is ticked.  The tab's name shows how many issues there are.  After a group build it lists all the projects.  "incomplete" in the tab's name means a project could not be checked; the text below says which.

| Column | Meaning |
|--------|---------|
| Unit | The file with the problem. |
| Category | NamingConvention or AntiPattern. |
| Rule | The style rule that was broken. |
| Line | The line in the source. |
| Expected | What was expected. |
| Actual | What was found. |
| Severity | Warning or Error. |

Double-click an issue to open the file at that line.  Right-click for Copy to Clipboard, Export CSV... and Open File.

**Options:** on the Compilation page.  Each of the three needs the one above it.

| Caption | What it does | Default |
|---------|--------------|---------|
| Enable build time statistics | Records compile times and code figures, and shows the Tools menu item. | On |
| Show statistics dialog after compile | Opens the Build Statistics window when the whole build ends. | Off |
| Run code style check after compile | After a successful compile, runs the Code Style Checker over the project's units and keeps the result for the Style Issues tab.  It runs quietly and shows nothing until you open Build Statistics.  A failed compile skips it.  It works even when **Enable Code Style Checker** is off. | Off |

**When something looks wrong:**

- **The list is empty.**  Nothing has been compiled yet in this session, or the statistics are switched off.
- **"No style issues to export."**  The Style Issues tab is empty.
- **"Error saving file: ..."**  The CSV could not be written.  Choose another folder.

### Compile Backup

Before each compile, saves a safety copy of every file you have changed but not saved, so your work survives if the IDE crashes during the compile.  Your own files are never touched.

**What it adds to Delphi:** Delphi's own `Tools > Options > IDE > Saving > Editor files` protects you by saving over your real files at each compile.  Compile Backup is for when you keep that option off: it saves a separate copy and leaves your files as they are.  With the option on it has nothing to do.

![The Messages window after a build: Compile Backup kept an earlier backup under a new name](Help/Images/compile-backup.png)

**Where to find it:** `Tools > Options > Third Party > DDevExtensions > Build > Compile Backup`.  On until you switch it off.  It works in both the 32-bit and the 64-bit IDE.

The copy is written beside the file with `.cbk` added to its name: `Unit1.pas` gets `Unit1.pas.cbk`, and a form gets `Unit1.dfm.cbk`.  Each copy is written to a temporary name first and then renamed, so a failed write never destroys the previous good copy.  Code Insight compiles are skipped.

**When the copies go:** saving a file deletes its copy.  If Delete backup files after the file is closed is ticked, closing the file deletes it too.  To recover after a crash, rename the `.cbk` file (remove the `.cbk`).

A copy left by a crash, or by closing a file without saving while Delete backup files after the file is closed is off, is never overwritten or deleted.  At the next compile it is renamed to `Unit1.pas.cbk.1` (or the next free number) and the Messages window names it; delete it yourself when you no longer need it.  If two IDEs have the same file open with unsaved changes, each keeps one copy, one of them under a numbered name, and deletes its own when you save.

**Options:**

| Caption | What it does | Default |
|---------|--------------|---------|
| Active | Writes the copies before each compile. | On |
| Delete backup files after the file is closed | Deletes a file's copy when you close the file. | On |

**When something looks wrong:**

- **No copy appears.**  If the IDE's own `Tools > Options > IDE > Saving > Editor files` is on, the IDE saves every modified file when it compiles, so the copy is deleted as soon as it is written and nothing is left to recover.  Compile Backup helps only when that IDE option is off.
- **"Could not save Compile Backup settings: ..."**  Your options could not be stored.  Check that your `%APPDATA%\DDevExtensions` folder is writable.
- **"Compile Backup: no backup of ... could be written"** in the Messages window.  The folder is read-only or the disk is full.  Save your work before you compile.

### Compile Progress

Adds a progress bar to the IDE's compile window, and shows the progress of the compile on the Windows taskbar button.

![The IDE's compile window during a build, with the progress bar half full at the lower right](Help/Images/compile-progress.png)

**Where to find it:** it works by itself while the feature is on (the default).  It has no options of its own.  The related options are on the Compilation page: `Tools > Options > Third Party > DDevExtensions > Build > Compilation`.

**When something looks wrong:**

- In the 64-bit IDE the progress bar is not available.  On the Compilation page only the two Release compiler unit cache boxes are greyed there; Build Statistics, the style check after compiling and Auto-save all work.

### Release Compiler Unit Cache

Clears the compiler's memory of units from other projects before each compile.  It helps with the rare case where the compiler goes on using out-of-date information about a unit.

**Where to find it:** `Tools > Options > Third Party > DDevExtensions > Build > Compilation`.  Off until you switch it on.  32-bit IDE only: in the 64-bit IDE it is greyed, with the hint "Not available on the 64-bit IDE".

**Options:**

| Caption | What it does | Default |
|---------|--------------|---------|
| Release compiler unit cache of other projects before compiling | Switches the feature on. | Off |
| Release only if memory usage is high | Releases the memory only when the IDE is using a lot of it, instead of before every compile.  Available only when the box above is ticked. | On |

### Parallel Build All

Builds the projects of a project group several at a time when you use **Build All Projects**, instead of one after another.  A group of 24 independent applications built in 35 to 52 seconds, instead of 145 seconds (Release, 64-bit, 12 logical processors).  A group of three small projects gained under a second.

![The Parallel Build All window after both projects of a group were built](Help/Images/parallel-build-all.png)

**Where to find it:** it takes over the IDE's own commands, so there is nothing new in the menus: `Project > Build All Projects`, and Build All on a project group's right-click menu in the Project Manager.  Settings are on `Tools > Options > Third Party > DDevExtensions > Build > Parallel Build All`.  On until you switch it off.  Only Delphi 13 has been tried.

**Using it:**

1. Choose Build All Projects as usual.  Every file is saved first, as the IDE does.
2. Each project is built with MSBuild in its own process, using the project's active configuration and platform.  Build events run, and the build number counts up, as they do under MSBuild.
3. A window lists every project with its state and its time.  Its title says how many projects there are and the most that build at once.  Errors, warnings and hints go to the Messages window, in a **Parallel Build** group.  Double-click one to open the source line.
4. Click **Cancel** to stop the builds that are running and start no more.  The window stays open when the build ends, so you can read the times and the total.  Click **Close** (or press Enter) to dismiss it.
5. The order is: a project waits for the projects the group says it depends on; a package waits for the packages of the group that it requires; an application or DLL waits for every package in the group.  Everything else starts as soon as a place is free.  Two projects that write their compiled units to the same folder, or produce the same file, are never built together.  An application does not wait for a package that itself depends on it.

**A failed project does not stop the build.**  The projects that do not depend on the failed one are still built.  Those that do are listed as "not built", with the reason.

**The order of the group is not a dependency.**  The IDE builds a group from top to bottom, so an application that needs a file produced by another project works there by position alone.  Here, only the rules above make a project wait.  Declare such a need in the group: right-click the project in the Project Manager and choose Dependencies....

**EurekaLog.**  MSBuild does not run EurekaLog's finishing step, so Parallel Build All runs it itself after a project is built.  It does so only for a Release build of an application or DLL that has a `.eof` file beside its project file.  If EurekaLog is not found, the project still counts as built and the Messages window says so.  If the step fails, the project is reported as **failed** with "do not deploy", because the file was built without EurekaLog.

**Options:**

| Caption | What it does | Default |
|---------|--------------|---------|
| Active (Build All Projects builds the project group in parallel) | Off gives you the IDE's own Build All back. | On |
| Projects built at the same time | How many projects build together.  0 means automatic: one for each logical processor, up to 8.  You can set 1 to 32. | 0 |
| Run EurekaLog (ecc32) on a Release build of a project that has a .eof | Runs the EurekaLog step described above. | On |
| ecc32.exe | The EurekaLog program to use.  Leave it empty to use EurekaLog's own folder for this IDE.  The page shows the path in use, or "Not found (the step is skipped)". | empty |

The last three are greyed while Active is off, and the ecc32.exe box is greyed while the EurekaLog box is not ticked.  Changes apply to the next Build All.

**When something looks wrong:**

- **The IDE's own one-at-a-time build runs instead.**  This happens when: the feature is off; fewer than two projects are open; a project is not a Delphi project or has never been saved; a program is being debugged (the IDE asks to end it first); a package of the group is loaded in the IDE as a design-time package (its file is locked, so the IDE has to build it); or the build settings could not be read (a message says why).  Nothing is saved before these checks.
- **"Parallel Build All could not start, so the IDE's own Build All will run:"** followed by the reason.  The IDE's build runs for you.  You see this only before the parallel build has begun; once it has, a failure is reported by itself and the IDE's build does not run as well.
- **"MSBuild.exe was not found"**, or a message that `rsvars.bat` was not found or did not set what is needed.  The IDE's installation is damaged or unusual.  Switch Active off and use the IDE's own Build All.
- **A project is reported failed because the built file was not found for EurekaLog.**  The finishing step looks for the program in the project's output folder, named after the project (and, for a DLL, its suffix).  An output folder that uses a name the environment does not define, or a program named differently from its project, is not found.  Untick the EurekaLog box for such a group.
- **Cancel waits up to 15 seconds for a running EurekaLog step.**  If it has not finished by then, it is stopped and the unfinished program file is deleted.  Build the project again.  Without a Cancel the step may take 5 minutes.
- Choosing Build All while a parallel build is running does nothing.
- If it misbehaves, untick Active.  The IDE's own Build All is yours again.

### Sort Projects in Group

Puts the projects of the open project group in alphabetical order in the Project Manager.

**Where to find it:** `Tools > Sort Projects in Group...`, placed just after IDE Path Sorter.  On until you switch it off.

**Using it:**

1. Open the project group and choose `Tools > Sort Projects in Group...`.
2. A question tells you that the group will be saved, closed and reopened, and that Build All will then build in the new order.  Declared project dependencies still apply, but a group that relies on its current order without declaring it may build in the wrong order.  Click Yes to go on.
3. The group is saved and a backup of the group file is made beside it, named with the date and time and ending `.bak`.  An earlier backup is never overwritten.  The group is then sorted and reopened, and the project you had active is selected again.

**When something looks wrong:**

- **"No project group is open."**  Open a group first.
- **"Please save the project group to disk before sorting its projects."**  Save the group, then try again.
- **"The project group has fewer than two projects, so there is nothing to sort."** or **"The projects are already in alphabetical order."**  There is nothing to do.
- **"The project group could not be saved, so it was not sorted."**  Nothing was changed.
- **"The project group was not closed, so it was not sorted.  Nothing was changed."**  You cancelled a question about saving.  The backup made for this run is deleted.
- **"The project group could not be reopened.  Open it again yourself:"** followed by its path.  Open it with File > Open.
- **"The backup ... could not be written (...), so the project group was not sorted."**  Nothing was changed.  Check the folder is writable.
- **"The project group could not be sorted, and nothing was changed:"** or **"... could not be rewritten, and has been reopened unchanged:"** followed by the reason.  The group is reopened as it was.  A backup path is given when one was made.
- Open files are read again when the group is reopened.

### Show Project for Active File

Adds the owning project's name, in brackets, after the file selected in the Project Manager.  This shows which project a unit shared by several projects was opened through.

**Where to find it:** `Tools > Options > Third Party > DDevExtensions > Build > Projects`.  On until you switch it off.  **32-bit IDE only.**

**Options:**

| Caption | What it does | Default |
|---------|--------------|---------|
| Show the project of the selected file in the Project Manager | Shows the project name beside the selected file.  The heading above it is "Show project for active file". | On |

**When something looks wrong:**

- The box is greyed with a hint when you are in the 64-bit IDE ("Not available on the 64-bit IDE: the value is kept for the 32-bit IDE"), or when the feature has been switched off.  The setting you made earlier is kept.
- The Projects page appears only while Activate Project is on.  If that is off, this setting keeps its value and cannot be changed.

### Switch Project for File

When you compile a file that belongs to a different project from the active one, asks whether to switch to that project first.

**Where to find it:** `Tools > Options > Third Party > DDevExtensions > Build > Projects`, under the heading Switch to Module Project.  On until you switch it off.  **32-bit IDE only.**

**Using it:**

1. Open a file that is not part of the active project (and not in a project the active project depends on), and compile.
2. The window **Compile/Build - Switch Active Project** names the file and the active project, and asks "Do you want to switch to the module's project?"  If the file belongs to more than one project, choose which one in the list.
3. **Yes** switches to that project and compiles it.  With **Switch temporary [Shift-Key]** ticked (it is by default), the original project is made active again after the compile, and is then compiled too.  With it unticked, the new project stays active.
4. **No** compiles as the IDE would have, with the project that is active.  **Cancel** stops the compile.
5. Tick **Don't show again** to stop being asked.  To be asked again, tick the option below.

**Options:**

| Caption | What it does | Default |
|---------|--------------|---------|
| Ask before compiling if the current file is from a different project | Asks the question above.  Untick it to compile with the active project without asking. | On |

**When something looks wrong:**

- **"Switch to Module Project could not make ... active again: it is no longer in the project group."**  The original project left the group while the compile ran.  The compile itself is not affected.
- **"Switch to Module Project: ... is no longer in the project group"** appears as an error if the project you chose has left the group by then.  Nothing is switched.
- The box is greyed with a hint in the 64-bit IDE, or when the feature has been switched off.

### Set Versioninfo

Sets version numbers, the other version details and the main icon for many projects of the open project group in one window.

![The Set Project Versioninfo window](Help/Images/set-versioninfo.png)

**Where to find it:** `Project > Set Versioninfo...`, at the end of the Project menu.  It is always on and has no options page.  It is available when a project group with a Delphi project active is open.

**Using it:**

1. Choose `Project > Set Versioninfo...`.  The window "Set Project Versioninfo" lists every project of the group.  A project without version information reads "no resource", and its fields stay empty.
2. Choose which projects to change.  Tick **Apply to selected** to change only the ones you select in the list.
3. Leave **Apply VersionInfo to all platforms** ticked to change every platform, or untick it for the active platform only.
4. Use the three tabs:
   - **Set Versioninfo:** type a value (file version, build, product version, product name, company, copyright and so on) and click the **Apply to all** button beside it.  Only that one value is written.  For Original Filename, **Apply to this** writes your text to one project, and **Auto set to all** gives each project the name of its own built file.
   - **Increment Versioninfo:** tick the parts to raise (major, minor, release, build), say whether the lower parts go back to zero, and click **Execute**.  The fields on the first tab then show the new numbers.
   - **Change Main Icon:** load an icon and apply it to the projects.  It is used for every configuration and platform, also in projects without version information, and you are told how many projects changed.
5. Click **Close**.

**Good to know:**

- Each version part can be 0 to 65535.  A project whose number would go past that is left unchanged, and you are told which.
- An increment adds to each configuration's own number, so Debug and Release keep their own build numbers.
- If a project's icon file is missing or damaged, the preview says so.

### Start Parameters

Keeps several sets of command-line parameters for a project, with a name for each, and lets you pick the one to run with from a toolbar.

![The Start Parameters toolbar with its list open, showing three named sets of parameters](Help/Images/start-parameters.png)

**Where to find it:** a toolbar called **Start Parameters**.  It is hidden at first: right-click the IDE's toolbar area and tick it.  It has no options page.

**Using it:**

1. Right-click the toolbar's drop-down list and choose **Create** followed by your project's name and `.params`.  The file opens in the editor.  It begins with a description of everything it can hold.
2. Add a line for each set of parameters, give it a name, and save the file.
3. Pick a name in the drop-down list.  Rest the mouse on the list to see the parameters it stands for.
4. Run the program.  It gets those parameters.  **<Default Start Parameters>** goes back to the ones in `Run > Parameters`.

Your choice is remembered for each project, in a second file ending `.params.local`.  That file is personal: share the `.params` file with your team, and leave the `.local` one out of version control.  If both files have a set with the same name, the list shows it once.  The one declared last is used, normally yours.

**When something looks wrong:**

- **In the 64-bit IDE the choice is ignored when you run.**  The list works and remembers your choice, but the program starts with the IDE's own parameters.  The list's hint says so.
- **The list holds only <Default Start Parameters>.**  The project has no `.params` file yet, or it has no named sets.
- **"The start-parameter selection could not be saved".**  The message gives the reason: a `.params` file has a typing error, is read-only, or changed at that moment.  Nothing was overwritten.  Correct the file and pick again.

## Files

### External Mod Monitor

Watches your project folders and quietly reloads in the IDE any file that another program has changed (an AI assistant, a version-control command, another editor), without you having to switch away and back to the IDE.

**What it adds to Delphi:** it works while you stay in the IDE, and it tells you when a changed file was not reloaded because you have unsaved changes in it.

![The Messages window: External Mod Monitor did not reload a file that has unsaved changes](Help/Images/external-mod-monitor.png)

**Where to find it:** `Tools > Options > Third Party > DDevExtensions > Files > External Mod Monitor`.  It is on until you switch it off.

#### Using it

It needs nothing from you.  Open a project.  When a file of one of its units changes on disk, the IDE reloads it.  By default a balloon notification names the files that were refreshed, up to five, with a count for the rest.  It watches the folder of every unit in your open projects, not only the project folder.  While a dialog is open, nothing is reloaded; that happens when you close it.

Typical uses:

- An AI assistant edits your source while the IDE is in front: the change appears at once.
- After a version-control pull, checkout or stash pop, changed files refresh without you switching windows.
- You edit a file in another editor while the IDE is open.

#### Options

| Caption | What it does |
|---|---|
| Active | Turns the monitor on or off.  Switch it off if Embarcadero fixes the IDE's own detection.  Off drops any refreshes still waiting. |
| Debounce interval (ms) | How long to wait after the last change before refreshing.  The default is 200.  A longer wait avoids a storm of reloads during a big operation such as a checkout.  The minimum is 50.  A number out of range is refused, with a message. |
| Load grace period (ms) | How long after a project opens to hold changes.  Source files are reloaded when it ends; project files, which the IDE may be tidying itself, are only named in the Messages window.  The default is 3000.  The minimum is 500. |
| Monitored extensions | The file types to watch, separated by semicolons.  The default is `.pas;.inc;.dfm;.dpr;.dproj;.dpk`.  Changes apply when you save the options. |
| Show notification on refresh | On shows the balloon notification.  On by default. |

#### Safety

- A file with unsaved changes in the editor is never overwritten.  This covers form designers and the project too.  The Messages window names the file, because saving it would overwrite the change on disk.
- A project with unsaved Project Options is not reloaded.
- While Delphi compiles, changes are held until it ends.  Project files are then only named in the Messages window, because the build itself may write them.
- The IDE's own saves are recognised and ignored, but another program's write straight after a save is still picked up.
- A folder that is deleted and comes back, or a network share that drops out, is watched again by itself.  A share that does not answer does not delay changes in local folders.

### File Actions

Gives you commands for a file wherever you are working with it: copy its name or folder, copy it to another folder, open a command prompt or Explorer there, open it in another program or Notepad, send it and its related files to the Recycle Bin, switch its read-only setting, or run it.

![The File Actions menu open on the menu bar](Help/Images/file-actions-menu.png)

**Where to find it:** it is on until you switch it off.  It has no shortcuts.

- **Project Manager:** right-click a file, project or folder.  A "File Actions" submenu follows "Copy File Path".
- **Editor tab:** right-click the tab.  A "File Actions" submenu is in the editor's menu.
- **Menu bar:** a "File Actions" menu after Component, and also `Tools > DDevExtensions > Files > File Actions`.  Both list every command for the file in the editor, followed by "File Actions Options...".
- **Settings:** `Tools > Options > Third Party > DDevExtensions > Files > File Actions`.

The submenus leave out what Delphi 13 already offers there (Copy File Path, Show in Explorer, and Read Only on the editor tab).  A command is greyed out when it cannot work: for a missing file, for a folder, or for Delete File on a project file.

#### The commands

| Command | What it does |
|---|---|
| Copy Filename | Puts the file's full path on the clipboard. |
| Copy File Path | Puts its folder on the clipboard, with a final backslash. |
| Copy File To... | Asks for a folder and copies the file there under the same name, with its form file if it is a unit that has one, then offers to open the copy. |
| Command Line Here | Opens a command prompt in the file's folder. |
| Open Containing Folder | Opens Explorer with the file selected. |
| Open With... | Shows Windows' "Open with" chooser. |
| Open in Notepad | Opens the file in Notepad. |
| Delete File... | Sends the file and its related files to the Recycle Bin, after you confirm. |
| Read Only | Switches the file's read-only attribute.  It is ticked when the file is read-only. |
| Execute / Execute as Admin | Runs a program (an exe, bat, cmd or com file) in its folder.  "Execute as Admin" asks Windows for permission first. |

Long file names in menu captions are shortened in the middle.

#### Copy File To

- The file is copied as saved on disk.  If the editor holds unsaved changes you are asked whether to save first.
- Choosing the file's own folder is refused.
- If a file of that name is already there, for the unit or its form, one question names each and asks whether to replace it.  The default answer is No, so nothing is overwritten by accident.
- A file there that is open in Delphi with unsaved changes is never replaced: save or close it first.  One that is open without changes is reloaded.
- The copy keeps its unit name.  To use it in the same project as the original, open it and save it under another name first.

#### Delete File

- You are asked "Send this file to the Recycle Bin?" (or "these files"), with each file listed.  The message also warns that the file is closed, that any unsaved changes are discarded, and which projects it is taken out of.  For a form file chosen alone, the message says instead that its unit stays, and that saving the form there writes the file again.
- When you choose a unit's source file, its related files (by default the form file and the compiled unit) are offered with it.  Choosing a form file or a compiled unit deletes only that file.  A project file is never deleted.
- Files go to the Recycle Bin only, and only from a fixed drive.  A file on a network share, a mapped network drive or a removable drive is never deleted: the command stops before anything changes.  Delete such a file yourself if you really want it gone.
- Afterwards the file is closed in the IDE and taken out of every project that held it.  If some step is refused, a message lists every file and what became of it: still on disk, in the Recycle Bin, closed, or still open in Delphi.

#### Read Only

Switches the attribute without losing the editor's unsaved changes: a writable file with changes is saved and then made read-only, and a read-only file with changes is made writable and then saved.  If Delphi refuses the save, a message says where your changes are.

#### Save First

Copy File To, Open With, Open in Notepad, Execute and Execute as Admin use the file as it is on disk.  If the file is open with unsaved changes, you are asked "Save <file> first?"  **Yes** (the default) saves and carries on, **No** carries on with the file on disk, and **Cancel** stops.

#### Command Line Here, Execute and Open With

The program starts on its own and keeps running when you close the IDE.  Saying No to the Windows permission prompt for "Execute as Admin", or closing "Open With" without choosing, is not an error.  "Command Line Here" on a network folder (`\\server\share\...`) cannot use that folder, because the command prompt does not accept one.  It says so and opens in the Windows folder instead; map the share to a drive letter and use that instead.

#### Options

| Caption | What it does |
|---|---|
| Associated extensions | The related files Delete File offers with a unit's source, separated by semicolons.  The default is `.pas;.dfm;.dcu`.  Leave it empty to delete only the chosen file. |
| File name length in menu captions | How long a file name may be in a menu before it is shortened, 10 to 120.  The default is 30.  A box without a number keeps the length as it was. |

#### When something looks wrong

- What Windows, the disk or another program refuses (a locked file, a full disk, a held clipboard) is shown in a message box.
- If the IDE has no Component menu, the "File Actions" menu on the menu bar is left out, with a note in the Messages window.  The Project Manager, the editor tab and the Tools menu still work.

### File Cleaner

Removes clutter the IDE leaves behind each time you save.

**Where to find it:** `Tools > Options > Third Party > DDevExtensions > Files > File Cleaner`.  It is on until you switch it off.

#### Options

| Caption | What it does |
|---|---|
| Active | Master switch.  On by default. |
| Automatically delete .ddp files | Deletes the .ddp files after a save.  Off by default. |
| Automatically delete empty "__history" directories | On by default. |
| Automatically delete empty "Model" directories | Off by default, because an empty Model folder is now usually deliberate.  Modules not yet saved to disk are skipped. |

A folder that is a shortcut to another place (a junction or symbolic link) is never removed.

### Reload Changed Files

When files you have open were changed by another program, shows one window for all of them, in place of the IDE's separate question for each file.

![The Reload changed files window: two files ticked, and one with unsaved changes not ticked](Help/Images/reload-changed-files.png)

**Where to find it:** it appears by itself when you switch back to Delphi.  It has no options.  **32-bit IDE only;** the 64-bit IDE asks in its own way.  With [External Mod Monitor](#external-mod-monitor) on, most changes have already been reloaded, so you see this window mainly for files that hold unsaved changes.

**Using it:**

1. The window "Reload changed files" lists each file with its form, status and folder.  Files with unsaved changes say "Unsaved changes" and are not ticked; files Delphi cannot reload say "Cannot be reloaded".
2. Tick the files to reload.  Right-click for quick choices: select the unmodified files, the modified files, all or none, invert the selection, or **Show in Explorer**.
3. If a compare tool is installed (Beyond Compare, or the one that comes with TortoiseSVN, TortoiseGit or TortoiseHg), choose a file and click **Diff**, or double-click it, to see what changed first.
4. Click **Reload**, or **Cancel** to keep what is in the editor.

**Take care:** reloading a file that has unsaved changes throws those changes away, so Delphi asks you first.

## IDE library paths

Two tools on the Tools menu help you look after the library paths the IDE keeps in the registry: the IDE Path Sorter arranges them, and the IDE Path Compactor shortens them.  Both are on until you switch them off.  Both keep their backups in one shared history, so one Restore list covers both.

### IDE Path Sorter

Shows the IDE's library paths, lets you put them in order, remove the ones you no longer need, and write them back, with a backup and a way to restore.

![The IDE Path Sorter window: a duplicate path in red and one whose folder is missing in blue](Help/Images/ide-path-sorter.png)

**Where to find it:** `Tools > IDE Path Sorter...`.

**Using it:**

1. Choose **Path Type** (Library Path, Browsing Path, Debug DCU Path, HPP Output Directory, Namespace Prefixes, Package DCP Output, Package DPL Output, Translated Debug Library Path, Translated Library Path or Translated Resource Path) and **Platform** (Win32, Win64, and any other the IDE has).  The **Show Platforms** boxes (All, Windows and any other group the IDE has installed, such as Android, iOS, ARM, macOS or Linux) narrow the Platform list.  Your choice of boxes is remembered.
2. The left panel, **Original Paths**, shows the paths as stored and cannot be edited.  The right panel, **Working Panel**, starts as a copy in the same order.  Each label counts its paths.
3. Arrange the right panel:
   - **A-Z** sorts it alphabetically.
   - **|<**, **^**, **v** and **>|** move the selected entries to the top, up, down or to the bottom, together and in their order.  You can also drag an entry.
   - **>>** copies the original order back into the Working Panel.
   - Right-click an entry and choose **Delete Entry** to remove it.
4. The colours help you check your work:
   - Red bold in the Working Panel: a duplicate.  Two entries are duplicates when they are the same folder once macros such as `$(BDS)` are expanded.  Click an entry to highlight its matches in the left panel.
   - Blue: the folder does not exist.  An entry with a macro that cannot be resolved is not marked.
   - Pink background with maroon bold text in the Original Paths: a path missing from the Working Panel.  A warning shows in the status bar when the counts differ.  Right-click the left panel and choose **Show Missing Paths...** to list them.
   - **Deleted:** counts the entries you deleted.  If it does not match the difference between the panels, it shows a **WARNING!**: some paths were lost in some other way.
5. Click **Apply Working Panel to Registry**.  Read the warning and confirm.  With **Auto-backup before apply** ticked (it is by default), a backup is made first; with it off, the question warns you that none will be made.
6. **Close and reopen Delphi.**  The change takes effect only then.  Until you do, do not press Save in `Tools > Options > Language > Delphi > Library`.  The IDE keeps the old paths in memory and would write them back over your change.  The message shown after Apply says so.

If you have not applied your arrangement, you are asked before another path type or platform is loaded and before the window closes.  Answer No to keep it.

**Backups:** **Create Backup** makes a named backup at any time (you are asked for a description).  The **Backup History** lists each backup with its date and time, path type, platform and description.  Select one and click **Restore Selected**, or **Delete Backup** to remove it.  Restoring backs up the value it replaces first.  If the backup uses variables that are no longer defined, for example ones you removed with the Path Compactor, the question lists them.  A backup of a path type this version does not know is shown but cannot be restored.  The form's size and position, and the width of the two panels, are remembered.  Drag the bar between the panels, or the one above the Backup History, to resize them.  The window can be made only as low as still shows every button.

**Options:**

| Caption | What it does | Default |
|---------|--------------|---------|
| Auto-backup before apply | Makes a backup before the paths are written. | On |

**Why the order matters.**  The first matching unit found wins when you compile.  RTL and VCL paths should normally come first, third-party paths next, and your own project paths last.  The paths are shown in their stored order, not sorted, until you press A-Z, because sorting is your choice.  Namespace prefixes are always shown in their stored order, because their order decides which unit is found.  Removing paths left by uninstalled components, and removing duplicates, can speed up compiling and avoid confusion.

**When something looks wrong:**

- **"This library path has been changed outside the Path Sorter since it was loaded. Nothing was written."**  Something else changed the paths while the window was open.  They are reloaded.  Arrange them again and press Apply.
- **"Failed to create backup: ... Continue anyway?"**  The backup could not be made.  Say No unless you are sure.
- **"CRITICAL WARNING! The working panel has N fewer paths than the original ..."**  More paths are missing than you deleted.  Click **>>** to start again, unless you meant it.
- **"Failed to write the library paths to the registry:"**  The paths could not be written, or did not read back as written.  They have been read again from the registry.  Check them, and restore a backup if they are wrong.
- **"No paths to apply."**, **"No changes detected."**, **"No paths to backup."** or **"Please select a backup to restore."**  There is nothing to do until you choose something.
- **"ERROR: Sort would have lost N paths!"**  The sort was cancelled and the Working Panel put back as it was.
- **"Backup history unavailable: ..."**  The history file could not be read.  A file that cannot be read is set aside with a warning.
- **Show Diagnostic Info...** (right-click menu) gives counts and the start of the stored text.  It is for support.

### IDE Path Compactor

Makes the IDE's library path strings shorter, instead of putting them in order.  It finds folders repeated in many entries and replaces them with variables, and can remove entries that are no longer any use.

![The IDE Path Compactor window after Analyse, with the lengths before and after](Help/Images/ide-path-compactor.png)

**Where to find it:** `Tools > IDE Path Compactor...`, below IDE Path Sorter.

**Two different lengths.**  The tool reports two lengths before and after, because there are two limits and they are fixed in different ways:

| Length | What it is | Do variables help? |
|--------|------------|--------------------|
| Stored length | The string as the IDE keeps it.  This is what the IDE's "path too long" warning measures. | Yes |
| Expanded length | The string with every variable filled in.  This is what the compiler's command line holds. | No |

If you are hitting the compiler's command-line limit, variables will not help.  Both lengths are shown, so you can see which limit you are near.

**Using it:**

1. Choose the **Platforms** and the **Path types** to look at.  You need at least one of each.
2. Tick what you want removed, under **Hygiene and scope**.  All three are off until you tick them:
   - **Remove duplicate entries**: the same folder, with variables filled in, compared without regard to capitals, within one path set.
   - **Remove entries whose directory is missing**.  A folder that exists only on some machines, or on a share that is not connected, is not necessarily dead, so think before you tick it.  It never removes Package DCP Output, Package DPL Output or HPP Output Directory entries, because a missing folder is normal there.
   - **Remove entries whose macro is undefined (dead)**: a variable that nothing defines.
3. Tick **Also define as Windows user environment variables (for hand-edited .dproj files)** only if you edit project files by hand and need the new variables there.  Names such as SRC or COMMON are common and can collide with build scripts, so you are asked to confirm.
4. Click **Analyse**.  Nothing is written yet.  The **Summary** shows the lengths before and after.  **Proposed variables** lists each new variable, what it expands to, how many entries use it and the characters it saves.  Untick a variable to leave it out.  **Preview** shows the rewritten entries for one path set.  If you change the platforms, path types or removal options afterwards, the results are cleared and you press **Analyse** again.
5. Click **Apply**.  The variables are read again first; if one the analysis used has changed, nothing is written and you are asked to press Analyse again.  You then see the list of entries to be removed, each with its reason, and the platforms concerned, and are asked to confirm.  A folder that has come back (a share that reconnected, say) is kept, and you are told how many were saved.
6. **Restart the IDE.**  It reads the variables only when it starts.  Until then, do not open `Tools > Options` in any running IDE, 32-bit or 64-bit: pressing Save there can write the old paths back.

**Safety:**

- Every changed value is backed up first into the same history as the IDE Path Sorter, with a "Before compaction" description.  Use the Path Sorter's Restore to roll back.  "Before compaction" backups are never trimmed.  If the history file is damaged, it is set aside, a new one is started, and a message says where the old one is.
- Apply is all or nothing.  If a value changed since you pressed Analyse, or any step fails, everything written is undone and you are told.
- An entry that uses a variable the 32-bit and the 64-bit IDE define differently (or only one of them defines) is **divergent**: it is reported, but never removed, rewritten or counted as a duplicate, because it may still work in the other IDE.  `$(ProgramFiles)` and `$(CommonProgramFiles)` are always treated this way.  The way to fix such an entry is to define the variable for both IDEs, which Apply does for every variable it creates.
- A Windows environment variable is used in a path only when its value is the same now as when Delphi started.
- Entries written as relative paths are left alone.
- An entry whose variable leads to `$(Platform)`, `$(Config)` or `$(LangDir)` is left alone, because only a build knows those values.  So is one that uses an IDE folder whose value is not known.

**Remove Unused...** removes variables the Compactor created that nothing uses any more, for example after you restored a backup.  It searches the IDE's registry settings, the Windows user environment, and every open project's options, project file and option sets.  It tells you plainly that closed projects were not searched, so check before you answer Yes.  It lists each variable with its value and says when a backup uses it: restoring that backup would need the variable again.  A variable whose value you have changed since is left alone.  Variables created in the 32-bit and in the 64-bit IDE are both remembered, also when the two run side by side.

**When something looks wrong:**

- **"Select at least one platform and one path type."**  Tick at least one of each.
- **"The IDE's Options dialog appears to be open. Close it before applying ..."**  That page holds its own copy of the library path and would write it back over your changes.  Close the dialog and press Apply again.
- **"These library paths have changed since the analysis, so nothing was written:"**  Press Analyse again, then Apply.
- **"A variable has been defined, changed or removed since the analysis, so nothing was written."**  Press Analyse again, then Apply.
- **"The backup of ... failed, so nothing was written:"** or **"The compaction could not be prepared, and nothing was written:"**  Nothing changed.
- **"The compaction failed and everything it had written has been undone:"**  Nothing changed.  If it says undoing was incomplete, restore the values from the "Before compaction" backups in the IDE Path Sorter.
- **"The compaction was applied, but:"**  The paths are changed.  What follows says what was not kept: variables that Remove Unused will not offer, because they could not be recorded, or your choices in this window.
- **"The Path Compactor's record of the variables it created could not be taken over from an older version."** (when the IDE starts)  Remove Unused may not offer some older variables yet.  It is tried again the next time the IDE starts.
- **"The Path Compactor's record of the variables it created could not be read:"** (Remove Unused...)  Nothing was removed.  The message says why.
- **"The Path Compactor's record of them could not be updated:"** (Remove Unused...)  The variables are gone; only the note of them could not be saved.
- **"The Path Compactor has not created any variables."** (Remove Unused...)  There is nothing to remove.
- **"There is nothing to remove: N variable(s) the Path Compactor created are still in use."**  Variables you have changed are listed and left alone.

## IDE

### Action Hints

Gives the hint of a toolbar button (or any other control that runs an IDE command) a hint window of its own: the command's name in bold with its shortcut at the right, a longer description below it when the command has one, and the note "Not available at the moment" in italics when the command cannot be used just now.

**Where to find it:** It works by itself: rest the mouse on a toolbar button.  It is on until switched off.  There is no shortcut.  The options are on `Tools > Options > Third Party > DDevExtensions > IDE > Action Hints`.

**Options:**

| Option | Default | What it does |
|---|---|---|
| Active: hints of controls bound to an action show the action's own text | On | Off gives the IDE's usual hints back |

Under the tick box a line says whether the feature is working: "In place: hints of controls bound to an action show the action's own text."

**When something looks wrong:**

- The line reads "Not in place: the IDE's hint event no longer reaches TApplicationEvents handlers (see the Messages view)."  Another add-in has taken over the hint display, so the hints stay as the IDE draws them.  The Messages view says so once.  Switching the other add-in off, or reporting it, is the only cure.
- Most IDE commands carry a short hint only, so most hints show just the name, the shortcut and, where it applies, the "Not available at the moment" note.  That is expected.
- A hint that another add-in has claimed for itself is left alone.
- A very long title is cut short with an ellipsis so the hint never runs off the screen.

### Console

A command prompt or PowerShell inside the IDE, in a window you can dock and that is saved with your desktop.  **Run in Console** makes the active project and runs it in that window, with its run parameters, so the program's text output stays in the IDE.

![The Console window with a command prompt running](Help/Images/console.png)

**Where to find it:** On until switched off.  No shortcut.

- `View > Tool Windows > Console` opens the window.
- `Run > Run in Console` (after Run Without Debugging) builds and runs the active project in it.
- `Tools > DDevExtensions > Shell > Console` and `Tools > DDevExtensions > Shell > Run in Console` do the same two things.
- Options: `Tools > Options > Third Party > DDevExtensions > IDE > Console`, or the **Options** button in the window.

#### Using it

1. Open the window.
2. Type a command in the box at the bottom and press **Enter**.  If the shell is not running yet it starts first, in the active project's folder (or your user folder when no project is open).
3. The arrow on the box lists your last 24 commands, newest first.

| Button | What it does |
|---|---|
| Start | Starts the shell chosen in the options |
| Stop | Ends the shell and everything it started |
| Clear | Clears the output |
| Copy | Copies the selected text, or all of it when nothing is selected |
| Folder | Opens Windows Explorer at the folder the shell's last prompt showed |
| Options | Opens the Console options page |

- A status line shows "Not started", the shell's name and "running", "Stopped" or "Ended (exit code ...)".
- Typing `cls` clears the window (in PowerShell, `clear` and `Clear-Host` do too).
- The window keeps about the last million characters of output; older lines go first.
- Stop, or closing the IDE, ends the shell and every program it started.  Nothing is left running behind the IDE.
- The shell is hidden and works through pipes, not a real console window.  A program that reads lines gets what you type in the box.  One that draws boxes or menus, or reads single keys, needs a real command prompt window.
- Long output is shown in batches, and the shell waits when the window falls behind, so Stop always answers and no output is lost.
- While you have scrolled back or selected text, new output does not move the window.  Go to the end to follow it again.
- Typing `exit` ends the shell.  A program it left running goes on until the console starts again or the IDE closes; the window says so.

#### Run in Console

1. Choose `Run > Run in Console`.  The project is made first (the progress box closes by itself when it succeeds).
2. The program then runs, using the working folder and parameters from `Run > Parameters`.  For a package or DLL project, the host application named there runs instead.

The shell reads the parameters, so `%NAME%` is expanded, and `&`, `|`, `<` and `>` act as they would if you typed them.

#### Options

| Option | Default | What it does |
|---|---|---|
| Shell: Command Prompt (cmd), Windows PowerShell, PowerShell 7 (pwsh) | Command Prompt (cmd) | The shell to use.  One that is not installed is listed but cannot be chosen.  A new choice is used the next time the shell starts |
| Font... | Consolas, 10 pt | A fixed-width font, 6 to 48 pt, for the output and the command box |
| Text colour, Background | Light grey on black | The output's colours (not the IDE theme's).  A sample line shows the result |

A value that cannot be used (an unknown shell, an empty font name, a size out of range) reads as its default.

**When something looks wrong:**

- "... is not installed.  Choose another shell on the Console options page."  Pick a shell that is installed.
- "Run in Console needs an open project."  Open a project first.
- "The console is busy: wait for its prompt, or Stop it, then Run in Console again."  A program is still running in the shell.
- "Make failed: ... was not run."  The project did not build; nothing was run.
- "... builds ..., which cannot be run on its own: name a host application in Run > Parameters."  A package or DLL needs a host program.
- "... does not exist."  The program was not built, or the host application's path is wrong.
- A command holding a character that the console's code page cannot carry is refused, rather than sent with the character changed.
- When the IDE has no menu item the feature wants to sit beside (a later IDE renaming it), that one item is left out and the Messages view says so.  The `Tools > DDevExtensions > Shell` items remain.

### Export Options

Saves every DDevExtensions option to one file, and reads such a file back: to set up another machine the same way, or to go back to an earlier state.  It covers DDevExtensions' own options only; the IDE's own settings are Delphi's own migration tool's job.

**Where to find it:** `Tools > Options > Third Party > DDevExtensions > IDE > Export Options`.  On until switched off.

#### Exporting

1. Press **Save** first if you have changed options on other pages: an export holds the options as last saved.  Then choose **Export...**.
2. Tick **Include the Library Path Sorter's backup history** if you want that history in the file too.
3. Name the file (it suggests "DDevExtensions settings" and today's date; it is a zip file) and save it.

The file holds every feature's options, the Dependency Viewer's layer configuration when you have one, and, when the tick box is set, the Library Path Sorter's backup history.  The Path Compactor's record of the IDE variables it created is not in it, because it names variables that belong to this machine's IDE; an import leaves it as it is.

#### Importing

1. Close every other Delphi IDE.  The import is refused while another one of this version runs, because it would write its own settings back over the imported ones.
2. Choose **Import...** and pick the file.
3. A box says what the file holds, who wrote it and when, and asks before it does anything.  Answer Yes to go on.
4. Restart Delphi.  The imported settings are used from then on.

Before anything is written, the settings you were using are saved as an export of their own, in `%APPDATA%\DDevExtensions\Backups`, named "Before import" with the date.  To undo an import, import that file, with **Include the Library Path Sorter's backup history** ticked.  When your settings could not be read, their files are copied as they are into a "Before import" folder instead; so an import also repairs damaged settings.

- An export made without a layer configuration removes this machine's layer configuration.  The question before the import says so.
- When the import fails before your settings are replaced, the message says that they were not changed, and DDevExtensions goes on as before.
- After an import, until Delphi restarts, DDevExtensions saves no settings at all, so that nothing it still holds in memory writes the old values over the imported ones.  A change you make in that time is not kept; the layer configuration and the Library Path Sorter say so.
- A file written by another Delphi version is accepted: an option this version does not have is ignored.

**When something looks wrong:**

- "Another Delphi IDE of this version is running.  Close it, then import: it would write its own settings back over the imported ones."  Close it and try again.
- "Export failed: ..." or "Import failed: ..." with a reason, for example the file is not a readable zip file, its manifest cannot be read, or a settings document is damaged.  Pick a different file.  After a failure partway through an import a message warns that some files may already be replaced; import the "Before import" backup to put them back.
- The line under the buttons reads "Settings were imported.  Restart Delphi to use them ..." after an import, and "An import takes effect when Delphi restarts.  Close any other Delphi IDE first." otherwise.

### Key Bindings

Extra keyboard shortcuts and better cursor movement for the code editor.  The same page also sets the shortcuts of Collapse Structure View, Activate Project (and Switch Project), Watch Property Groups and Visual Forms.

**Where to find it:** `Tools > Options > Third Party > DDevExtensions > IDE > Key Bindings`.  On until switched off.

#### Options

**Active** is the master switch: untick it and none of the editor key bindings below work.

| Option | Default | What it does |
|---|---|---|
| Indent text block with TAB | On | Tab indents the selected lines and Shift+Tab unindents them |
| Allow single line indention | Off | Also indents or unindents when the selection is only part of one line.  When off, Tab replaces such a selection, as usual; but if CnPack is installed, it may indent the line all the same |
| Extended HOME | On | Pressing Home in the first column moves the caret to the first character that is not a blank |
| First jump to first non-whitespace char | Off | Reverses it: Home goes to the first non-blank character first, and a second press goes to the start of the line (available only when Extended HOME is on) |
| Extended Ctrl+Left/Right | Off | Word-by-word movement that works like Visual Studio's |
| Find declaration on Ctrl+Alt+PgUp | On | Ctrl+Alt+PgUp finds the declaration of the word under the caret |
| Move line/block up/down | On | Moves the current line, or the selected lines, up or down without cut and paste.  The two keys are set in "Move up shortcut" and "Move down shortcut"; the defaults are Ctrl+Alt+Shift+Up and Ctrl+Alt+Shift+Down |
| Toggle interface/implementation section | Off | Jumps the caret between the unit's interface and implementation sections.  Choose the two keys in "Toggle up shortcut" and "Toggle down shortcut".  They start blank, so the IDE's own Ctrl+Shift+Up and Ctrl+Shift+Down (declaration and body) keep working until you choose keys |

#### Other shortcuts on this page

| Caption | What it sets |
|---|---|
| Collapse Structure View | Collapses the Structure View tree.  No default |
| Activate Project | Opens the Activate Project list.  No default |
| Switch Project | Opens the Switch Project popup, or steps it forwards.  Default Ctrl+Alt+Shift+D |
| Switch Project back | Steps the popup backwards.  Default Ctrl+Alt+Shift+B |
| Create preview | Saves the picture on the clipboard as the active project's Switch Project picture.  No default |
| Watch Property Groups | Opens the Watch Property Groups window.  No default |
| Visual Forms | Opens the Visual Forms window.  Default Ctrl+Shift+F12 |

A shortcut box is greyed out when its feature has been switched off.  Every shortcut on this page must include Ctrl or Alt, or be a function key, so that it never runs while you type; otherwise it is not saved, and a message says so.

#### Using it

- **Tab indentation:** select several lines, then press Tab or Shift+Tab.
- **Extended Home:** press Home once to go to the first non-blank character, and again for column 1.
- **Move line/block:** put the caret on a line (or select several) and press the move keys.
- **Section toggle:** from anywhere in a unit, jump to the interface or implementation keyword with the keys you chose.

**When something looks wrong:**

- "DDevExtensions: shortcut clash".  A key you changed is already used by another DDevExtensions feature that is switched on, and the message names the clash.  The settings are saved all the same, but only one of the two features will react to that key.  Choose different keys to use both.  Keys changed on the Find Unit/Use Unit and Component Selector pages are checked too.
- "DDevExtensions: the Watch Property Groups shortcut was not saved."  The key needs Ctrl or Alt, or must be a function key.  The same message can name Move up, Move down, Toggle up, Toggle down, Collapse Structure View or Component Selector (on its own page).
- In the 64-bit IDE, moving a line or block works, but undoing a move is less tidy than in the 32-bit IDE (the move may not undo in one step).
- In the 64-bit IDE, another add-in that also uses the Home or Tab key may not get its turn.

### Smart Desktop

Chooses which saved desktops Delphi opens with, by the number of monitors, for a computer that is sometimes docked: a Startup (Welcome Page), an Editing and a Debugging desktop for 1, 2, 3, and 4 or more monitors.

**Where to find it:** `Tools > Options > Third Party > DDevExtensions > IDE > Smart Desktop`.  On until switched off, but every desktop is "(Delphi's own)", so nothing changes until you choose one.

#### Using it

1. In Delphi itself, save a desktop layout for each setup (the desktop drop-down in the title bar, Save Desktop): for example "Laptop" and "Two Screens".
2. Open the options page.  The note at the top says how many monitors this computer has now.
3. In the table, choose a desktop for each number of monitors (1 monitor, 2 monitors, 3 monitors, 4 or more) and each purpose: Startup (Welcome Page), Editing and Debugging.  The row that fits this computer today is marked "(now)".
4. Save the page and restart Delphi.  The choice takes effect the next time Delphi starts.

**Options:**

| Option | What it does |
|---|---|
| Active: choose the desktops Delphi opens with by the number of monitors | Untick to switch Smart Desktop off |
| (Delphi's own) | Leaves that desktop to Delphi, as before.  It writes nothing: Delphi keeps whatever desktop is already set, which may be one chosen here on an earlier start |

**When something looks wrong:**

- If you delete a desktop you chose, the choice stays in the table so saving the page does not lose it, and Delphi uses the desktop already set until you choose another.
- If Windows refuses the change, a message appears once Delphi has finished starting.  The rest of DDevExtensions is not affected.

### Extended IDE Settings

A page of small switches for IDE behaviour.  Each does one thing.

**Where to find it:** `Tools > Options > Third Party > DDevExtensions > IDE > Extended IDE Settings` (also `Tools > DDevExtensions > Options...`).  The page is headed "Configure extended IDE settings".

**Options:**

| Caption | Default | What it does |
|---|---|---|
| Disable Package Cache (requires IDE restart) | Off | Stops the IDE using its package and component palette cache, which cures packages that are not picked up after a change.  Takes effect at the next start |
| Disable Source Formatter hotkey (Ctrl+D) | Off | Takes the shortcut off the IDE's built-in source formatter, so it cannot be triggered by accident.  You can still format from the menu |
| Replace Open File At Cursor (Projectgroup support) | Off | Replaces the IDE's "Open File At Cursor" with a better one: it searches the project, library and browsing paths, understands unit scope names such as System.SysUtils, searches every project in the project group, and falls back to the usual file dialog when it finds nothing |
| Don't break when starting spawned processes | Off | Stops the debugger breaking into a program your program starts, so you do not have to resume it after each launch |
| Show confirmation dialog for Ctrl+F1 while debugging | On | When you press Ctrl+F1 (Help) during debugging, asks "Do you want to invoke the context help?" first, so you do not wait for the help to start when you meant Ctrl+F2 (Stop) |
| Editor tab double click action | Zoom | What a double click on an editor tab does: **Disabled** (nothing), **Zoom** (a larger editor, with the other panels hidden) or **Super-Zoom** (as much of the screen as possible for the editor).  Double-click again to restore |
| Disable alpha-sort class completion | Off | Class completion adds new methods in the order you declared them, instead of alphabetically |
| Search bar at the top of the editor (requires IDE restart) | Off | Shows the editor's search bar (Ctrl+F) at the top of the editor instead of the bottom.  It uses the IDE's own setting, so it is also ticked if that was set outside DDevExtensions.  Works in the 32-bit and 64-bit IDE |
| Delete the global atoms a killed program left behind | On | A Delphi program that is stopped by force (Program Reset, a crash, a stopped test run) leaves entries in a Windows table that is cleared only when you log off.  When that table is full, copy and paste and the administrator prompt stop working in every program.  This removes what such programs left: shortly after the IDE starts, after each debug session, and every five minutes.  It keeps an entry whenever a running program may still need it, so some stay until those programs end.  It works in both IDEs; the 64-bit IDE can remove more |

This page also holds [Show All Inheritable Modules](#show-all-inheritable-modules), described on its own.

#### Force close the IDE (Ctrl + close)

Ends a 32-bit IDE that is slow or stuck while it shuts down.  There is no option for it: it is always on in the 32-bit IDE.

1. Hold **Ctrl** while you close the IDE's main window (the close button, Alt+F4 or File > Exit).
2. Answer any save prompts as usual.  When the close goes ahead, the IDE is ended at once.

**Warning:** this skips the IDE's own shutdown.  The desktop, the IDE options and any other setting saved on exit are NOT saved.  Holding Ctrl by accident while closing loses those changes.

When something goes wrong while the main window closes, the IDE shows the error and asks, in English, "An exception occurred while quitting. Do you want to kill Delphi/BCB now?"

**When something looks wrong:**

- **Not available in the 64-bit IDE:** these options are greyed out there, and their hint reads "Not available on the 64-bit IDE": Replace Open File At Cursor, Don't break when starting spawned processes, Show confirmation dialog for Ctrl+F1 while debugging, Disable alpha-sort class completion and Editor tab double click action.  Their settings are kept for the 32-bit IDE that shares them.  The Ctrl + close kill is also 32-bit only.
- The page does not grey out Disable Package Cache or Disable Source Formatter hotkey in the 64-bit IDE.
- **Copy and paste stops working everywhere, or the administrator prompt does not appear:** the Windows table described at "Delete the global atoms a killed program left behind" may already be full.  Log off and on again to clear it, and keep that option ticked.
- The search bar option writes an IDE setting that the IDE does not document.  After a RAD Studio update, check that the bar still moves.
- Do not run another add-in that moves the search bar beside the search bar option.

### Small automatic helpers

Two small helpers work by themselves.  They have no options, and work in the 32-bit IDE only.

- **Focus back to the editor:** when the IDE changes its desktop layout, for example as debugging starts or ends, the cursor goes back to the code editor.
- **Tab accepts a suggestion:** in the code completion list, Tab chooses the highlighted entry, as Enter does.

## Debugger and wizards

### Watch Property Groups

While debugging, shows the values of a named group of properties of one object (say Left, Top, Width and Height of a control) in one window, without adding a watch for each.

![The Watch Property Groups window while the program is paused, showing the Position group of a button: Left, Top, Width, Height, Caption, Enabled and Visible with their values](Help/Images/watch-property-groups.png)

**Where to find it:** On until switched off.

- `View > Debug Windows > Watch Property Groups` (just after Watches).
- `Tools > DDevExtensions > Debugger > Watch Property Groups`.
- A shortcut of your own: set it on `Tools > Options > Third Party > DDevExtensions > IDE > Key Bindings` under "Watch Property Groups:".  There is none to start with.  It needs Ctrl or Alt, or a function key.

The window can be docked, and is kept in your desktop like the IDE's own debug windows.  Delphi switches to a separate debug desktop when you start debugging, so open the window once while debugging and Delphi remembers it there.

#### Using it

1. Run your program in the debugger and stop at a breakpoint (or step).
2. Open the window.
3. **Object:** type the object whose properties you want, such as Button1 or Form1.Panel2.  If you had selected a name on one line in the editor, it is filled in for you.  Leave it blank to mean Self.
4. **Groups:** choose a group and click **Show** (or double-click it).  **New...** and **Edit...** open the Modify Property Group dialog.  **Delete** asks first.
5. **Values:** one row per property, with the expression and its value.  **Refresh** reads them again.  A status line says what is happening.

The dialog (New Property Group or Modify Property Group) takes a **Group name** (not blank, and not the same as another group's, in any case), and the **Property names, one per line**.  Blank lines and repeats are dropped.  A name that starts with a dot, such as `.Items.Count`, is added to the object as it is.  The dialog remembers its size.  Groups are kept between sessions.

#### How the values behave

- Values come only from a paused program.  When nothing is paused, the window says so.
- Each time the program pauses again, the group shown is read again, but only while its window can be seen.  Hidden behind another tab or closed, it reads nothing; when you show it again it reads the group once.  While it runs, the values of the last pause stay and the window says so.  When the program ends, the values are cleared.
- Reading a property can run code in your program (a getter), as a watch with function calls allowed would.
- A value longer than the debugger can carry ends in "(cut)".
- The box under the list shows the whole value of the row you choose.  The row and your place in the list are kept.
- When the debugger is busy, the window tries again for about two seconds, then says so: click **Refresh**.
- Deleting the group shown stops it and empties the list.  Groups added in another running IDE are kept.
- An object that is more than a plain name (for example a cast) is read as a whole, so the property applies to all of it.
- Nothing is added to the IDE's own Watches window.

**When something looks wrong:**

- "Choose a group first."  Pick a group before Show, Edit or Delete.
- "Give the group a name." / "There is already a group named ..." / "Give the group at least one property name."  Fix the dialog and try again.
- "No process is being debugged: run the program in the debugger and pause it."
- "The process is running: the values are shown when it pauses."
- "The process has ended." and rows reading "(process ended)": the debug session finished.
- "Waiting for the debugger to finish an evaluation..." : a slow property; the rows after it wait.
- "The process paused before the debugger finished an evaluation: click Refresh if the values do not appear."
- "A property getter stopped at a breakpoint, so the group is not evaluated again by itself: click Refresh to evaluate again."  A breakpoint inside a property's method stopped the reading.  Run on (F9) as usual, then click **Refresh**, or show a group again.
- A row may carry the debugger's own message when it cannot read a value (for example that the expression was interrupted because it took too long); click Refresh again.  A property that is very slow to read may never show a value here.
- When the stored groups cannot be read, none can be changed, and the status line says why.  The groups are not overwritten.
- When the IDE's Watches menu item cannot be found, the menu item is left out and the Messages view says so.  The Tools menu item remains.

### Debug Visualizer Wizard

Writes a debugger visualizer for you: a value replacer (the text the debugger shows for a type), an external viewer (a window that shows a value) or both, with an optional viewer frame and a design-only package to install it.

![The first page of the New Debug Visualizer wizard](Help/Images/debug-visualizer-wizard.png)

**Where to find it:** On until switched off.  No shortcut.

- `File > New > Other`, in Delphi's New category: **Debug Visualizer**.
- `Tools > DDevExtensions > Debugger > New Debug Visualizer...` (after Watch Property Groups).  When the DDevExtensions menu is not there, the item is left out and the Messages view says so.

#### The wizard

Next and Back move between the pages.  A page the type you chose does not use is skipped.

| Page | What it asks |
|---|---|
| Visualizer type | Value Replacer, External Viewer, or Both |
| Visualizer details | The name and description the IDE lists under `Tools > Options > Debugger > Visualizers`, an identifier prefix and identifier (keep them unique, with your company's name, say) and, for a viewer, the menu text of its command |
| Class | The class name and the types it handles, named as the debugger names them.  Type one and click **Add** (or press Enter; Next also adds one still in the box); select one and click **Remove**.  To handle every version of a generic type, leave its parameters open.  Tick "Support all descendants of the supported types" to include descendants |
| Value Replacer code | The code that works out the text to show, or leave it empty for the default (the value unchanged) |
| External Viewer code | Tick "Create the viewer frame" for a window that shows the value, and "Give the frame an Evaluate method" to read more values from the paused program.  The code box is optional with the frame, and required without it |
| Output | The folder (the active project's, otherwise Delphi 13's projects folder), the file name, "Make the folder if it does not exist", "Create a design-only package holding the units", the package name and description, and "Open in the IDE when finished (the package joins the project group)" |
| Finish the visualizer | The files to be written, and any that will be replaced.  **Finish** writes them |

The wizard lists every problem on a page before you can go on.  It refuses:

- an output folder that is not a full path or holds a character no folder may hold;
- a file or package name Windows keeps for a device (such as CON, NUL, COM1 or LPT1);
- a class, file or package name the generated code uses itself;
- a package description holding a closing brace;
- a path too long for Windows (259 characters).

The files are written all or none: if one cannot be written, the folder is put back as it was.  Files that already exist are replaced only after you agree.  When you choose to open the result, your own projects stay open; the package joins the project group and the units open.

#### Installing the visualizer you made

1. In the Project Manager, check the package's target platform matches the IDE you install it in (Windows 64-bit for the 64-bit IDE, Windows 32-bit for the 32-bit one).  Add it under Target Platforms if it is missing.
2. Right-click the package and choose **Install**.  The visualizer appears in `Tools > Options > Debugger > Visualizers` and works the next time you debug a program that uses one of its types.
3. After changing its code, build and install it again.

**When something looks wrong:** Close every one of the visualizer's viewer windows before you uninstall or reinstall its package: the IDE once faulted when this was not done.  If the Messages view says a viewer window could not be closed, restart the IDE before you build or install that package again.  A visualizer made with an earlier version does not have this protection: make it again.

### Code Template Wizard

Makes or edits an IDE code template (the text the IDE types for you when you enter a short name and press Tab, or Ctrl+J) without writing its XML by hand.

![The first page of the New Code Template wizard](Help/Images/code-template-wizard.png)

**Where to find it:** On until switched off.  No shortcut and no options page; the only things it remembers are the author and folder you last used, for the next new template.

- `File > New > Other`, category Other: **Code Template Wizard**.
- `Edit > Edit Code Template...` (after Select All): enabled when the file in the editor is an `.xml` file.  It edits that template.
- `Tools > DDevExtensions > Files > New Code Template...`.

When the IDE has no Select All item, only the Edit item is left out and the Messages view says so.  The other two ways still work.

#### The pages

Next and Back move between the four pages.

| Page | What it holds |
|---|---|
| Template details | Name (what you type to use the template), author, description, file name (".xml" is added when left out), folder (for Save to Folder), **Surround** (the template surrounds the selected text), **Inplace** (points are edited in place) and **Invoke**: Auto (the IDE offers it as you type), Manual (only when you ask) or None |
| Template code and points | Language (Delphi, HTML, XML, SQL, JavaScript, CSS or INI), context (may be "(none)"), delimiter (the character that marks a point), the points with **Insert** and **Remove**, and the code.  Choose "Add new point..." to open the New Point box (Name, Text, Hint, Editable, and "Default (the caret starts here)"); it adds the point and puts it in the code at the caret.  Three points are always there: end (the caret), * (an indent) and selected (the selection) |
| Template scripts | Optional Delphi script functions the IDE runs at the template's enter, leave, validate and exit moments.  Pick a function, insert it, tick when it runs, then **Add Script**.  **Clear** and **Delete** remove them.  Scripts attached to a point are kept as the file has them but cannot be edited here |
| Finish the template | The XML as it will be written.  **Install and Finish** writes it to `Documents\Embarcadero\Studio\code_templates\<language>`, where the IDE finds it.  **Save to Folder and Finish** writes it to the folder on the first page.  Tick **Open the template in the editor** to see the file afterwards |

- Esc acts as Cancel on the wizard (it asks first when there are changes) and on the New Point box.  In an open drop-down list it closes the list.
- Changing the delimiter rewrites the points in the code.  It is refused, and the old delimiter stays, when the new one already appears in the code.
- The template's scripts are not changed with the delimiter.  If any of them names points with the old delimiter, a message says how many: check that they still work.
- If you press Next with a script typed but not added, you are asked whether to add it.

#### Writing the template

- Before writing, a list names everything still missing: name, author, description, file name, folder (for saving), language, delimiter, code, a point with no name, a point holding the delimiter, a point named twice.  The wizard then opens the page with the first of them.
- The folder must be a full path (a drive or a share) with no character Windows refuses.  The file name may not hold a folder, a forbidden character, a trailing dot or space, or a device name such as CON, NUL or COM1.
- A different file already at the target is replaced only after you say Yes (No is the default).
- A file open in the editor with unsaved changes is not written over: save or close it first.  One open without changes is reloaded.
- When you edit a file and save it back over itself, nothing is asked, unless the file held parts the wizard does not keep (comments, a second template, unknown settings, a language it does not know).  Those are listed, and dropped only after you say Yes.
- The template is written safely: a failure leaves the old file as it was, and the reason is shown (for example a read-only file or access denied).
- The file is plain UTF-8, in the IDE's own shape.  The elements are written in a fixed order; the IDE reads them by name, so the order does not matter.
- After a new template is written, the author and folder are remembered.  If they cannot be saved, a message says so; the template stays written.

**When something looks wrong:**

- "... is not a code template: the Code Template Wizard edits only .xml files."  Open a template file.
- "Save ... first: the Code Template Wizard edits the file as it is on disk."  Save the file, then try again.
- A file that is not a code template is refused, with the reason.
- A file naming a language the wizard does not know opens with no language chosen, and says so.  Choose one on the code page before writing.
- "Code Template Wizard wrote ..., but the IDE could not open it."  The file is written; open it by hand.

## When something goes wrong

### A feature or menu item is missing

1. Check the feature is switched on, on its page in Options.
2. If it is one of the 32-bit-only features, it does not appear in the 64-bit IDE ( see [The 64-bit IDE](#the-64-bit-ide) ).
3. Restart Delphi.
4. If Delphi itself misbehaves and you suspect one feature, a feature can be switched off without opening Options: set
   the Windows environment variable `DDevExtensions.DisabledFeatures` to its name ( several separated by `;` ) and start
   Delphi.  The name is usually the feature's name in this guide without spaces, for example `CompileBackup`,
   `ParallelBuild`, `MethodSeparators`, `Keybindings`, `SmartDesktop`, `Console`, `VisualForms`, `FileActions`, `UnitSelector` ( Find
   Unit / Use Unit ) or `DSUFeatures` ( Extended IDE Settings ).  A name DDevExtensions does not know is reported once.
   Remove the variable to switch the feature on again.

### An access violation when Delphi starts or closes ( 32-bit IDE, LMD DialogPack )

Up to version 4.18.13 this could happen on a computer with LMD's DialogPack.  Delphi removes LMD's "Construct A Dialog"
menu item while it starts, and LMD goes on using it.  Update DDevExtensions: it now keeps that menu item, just
above `Tools > Configure Tools`.

### A shortcut does nothing

1. Check the feature is switched on.
2. Check the same key is not used twice.  Saving a shortcut that another DDevExtensions feature already uses gives a
   warning; a clash with Delphi or another plug-in does not.
3. Some shortcuts only work where they make sense, such as in the code editor.

### A scan finds nothing

1. Open a project and make it active.
2. Press the window's scan button.
3. Check the filters and tick-boxes in the window are not hiding the results.

### Delphi is slow

1. Switch off features you do not use.
2. On a large project, use the filters to narrow a scan.

### Reporting a fault

If the 64-bit Delphi shows an error as it closes, look at the end of `%APPDATA%\DDevExtensions\Win64Shutdown.log`.  New
lines there name the step that failed; include them in your report, with the version from
**Tools > DDevExtensions > About...**.
