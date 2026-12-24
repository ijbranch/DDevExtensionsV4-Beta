# DDevExtensions V4 Beta

> **The formal release of version 4, including its source code, is expected on 31 December 2026 ( UTC+11 ).**
> 4.5.17 Beta is the last beta planned here.  The fixes made since then will come with the release, and this page will
> say where to get it.  Please keep reporting what you find in the meantime.

> **There is NO source code here at the moment.**  This repository offers only the compiled plug-in ( DLLs ), its installer
> ( EXE ) and the user guide as a Windows help file.  The "Source code" archives on the release page are added by GitHub itself and hold only
> these pages.  See [Source code](#source-code).

**Download: [DDevExtensions-4.5.17-Beta.zip](https://github.com/ijbranch/DDevExtensionsV4-Beta/releases/download/v4.5.17-beta/DDevExtensions-4.5.17-Beta.zip)** ( the plug-in, its installer and the user guide )  
**User guide on its own: [DDevExtensions-User-Guide.chm](https://github.com/ijbranch/DDevExtensionsV4-Beta/releases/download/v4.5.17-beta/DDevExtensions-User-Guide.chm)** ( a Windows help file, see [Reading the user guide](#reading-the-user-guide) )  
**What's changed: [CHANGELOG](CHANGELOG.md)**  
Everything is on the [release page](https://github.com/ijbranch/DDevExtensionsV4-Beta/releases/tag/v4.5.17-beta).

DDevExtensions adds tools to the Delphi 13 IDE: code checks, faster navigation, build helpers, form designer helpers,
debugger windows and wizards.  It works in both the 32-bit and the 64-bit IDE.

**This is a beta, version 4.5.17 Beta.**  It is a best effort, with no guarantees: use it at your own risk.  Most of it is
well tried, but some features are new.

## What you need

- Delphi 13 or RAD Studio 13 ( product version 37.0 ).  Older versions are not supported; use
  [DDevExtensions V3](https://github.com/ijbranch/DDevExtensionsV3) for those.
- It was built and tested with IDE build 37.0.60952.  With an earlier build of 13 it has not been tried.

## Install or update

1. Download [DDevExtensions-4.5.17-Beta.zip](https://github.com/ijbranch/DDevExtensionsV4-Beta/releases/download/v4.5.17-beta/DDevExtensions-4.5.17-Beta.zip).
2. Right-click the zip, choose **Properties**, tick **Unblock** if it is there, and click **OK**.  Do this before you extract it, or the user guide shows empty pages.
3. Extract every file into one folder.
4. Close every Delphi IDE.
5. Run `DDevExtensionsReg.exe`, tick the IDEs you want and click **Install**.

The files are not digitally signed, so Windows may show a warning when you start the installer.  [SHA256SUMS.txt](https://github.com/ijbranch/DDevExtensionsV4-Beta/releases/download/v4.5.17-beta/SHA256SUMS.txt)
lets you check your downloads.

The files are copied to `%APPDATA%\DDevExtensions`.  Your settings are kept when you update, from V3 as well.  V3 and V4
cannot both run in the same IDE: installing V4 into Delphi 13 replaces V3 there.

After a start of the IDE the tools are in **Tools > DDevExtensions**, and the options in
**Tools > Options > Third Party > DDevExtensions**.

## Known limits

Nearly everything works in both IDEs.  These features work **only in the 32-bit IDE**; where one has an option, it is
greyed out in the 64-bit IDE:

- **Building:** Compile Progress ( the progress bar ), Release Compiler Unit Cache, Switch Project for File and Show
  Project for Active File.
- **Finding things:** Replace Open File At Cursor.
- **Debugging:** Don't break when starting spawned processes, and the Ctrl+F1 confirmation.
- **Other:** the editor tab double-click action, Disable alpha-sort class completion, the Reload Changed Files window, and
  closing Delphi at once with Ctrl.

Also in the 64-bit IDE:

- Undoing a move of a line or block may take more than one step.
- Another plug-in that also uses the Home or Tab key may not get its turn.

## Reading the user guide

Every feature is described in the user guide, with pictures.  Once DDevExtensions is installed, open it in the IDE:
**Tools > DDevExtensions > User Guide**.

To read it before you install, open `DDevExtensions-User-Guide.chm`, a Windows help file.  It is in the zip, and also a
download of its own.

**If you see the contents list but every page is empty,** Windows has blocked the file because it came from the Internet.
Close it, right-click it, choose **Properties**, tick **Unblock**, click **OK** and open it again.  A guide extracted from
a zip that you unblocked first ( step 2 above ) opens without this.  Keep it on a local drive, because Windows does not
show help files from a network folder.

## Remove

Close every Delphi IDE, run `DDevExtensionsReg.exe` again, tick the IDEs and click **Uninstall**.  Your settings are kept.

## If something goes wrong

Please [report it here](https://github.com/ijbranch/DDevExtensionsV4-Beta/issues/new/choose): a form asks for what is needed.  Say which IDE it was ( 32-bit or 64-bit ), its build number from
**Help > About**, what you did and what you saw.

## The files

| File | What it is |
|---|---|
| `DDevExtensionsReg.exe` | The installer, which also removes the plug-in |
| `DDevExtensionsD130.dll` | The plug-in for the 32-bit IDE |
| `DDevExtensionsD130x64.dll` | The plug-in for the 64-bit IDE |
| `CompileInterceptorW.dll` | A helper the 32-bit plug-in needs |
| `CompileInterceptorWx64.dll` | The same helper for the 64-bit plug-in |
| `DDevExtensions-User-Guide.chm` | The user guide |
| `CHANGELOG.md` | What changed in each beta |
| `LICENSE.txt`, `THIRD-PARTY-NOTICES.txt` | The licences, and whose work is included |

## Credits

- **Andreas Hausladen** wrote DDevExtensions: https://www.idefixpack.de/ddev
- **The DelphiPraxis fork** ( https://github.com/DelphiPraxis/DDevExtensions ) and everyone who contributed to either:
  TetzkatLipHoka, Bart Coppens, Sven Harazim, Fred Schetterer, Stefan Glienke, cmgeuze, baka0815, kalwados, Hiroyuki Hori,
  Zane Duffield, Oliver Rick, Michael Koch and Joshua Gardner.
- **Jeremy North** ( JED Software ) wrote XE Plus Pack, and **Dave Nottage** ( Delphi Worlds ) began Plus Pack, which set
  out to bring it to Delphi 13.  Many of V4's new features come from them, among them
  Activate Project, File Actions, Smart Desktop, Visual Forms, Console, Code Template Wizard, Watch Property Groups,
  Bookmark Guide, Action Hints, Debug Visualizer Wizard, Form Mouse Scroll, Export Options and Structure View collapse.
- **Petr Vones and the JEDI Code Library contributors**: import hooking, from `JclPeImage.pas`.
- **Miha Remec**, with Collin Wilson, Primoz Gabrijelcic, Khaled Shagrouni, Eric Pascual and Larry Steeger: version
  information, from mrExperts.
- **Ideas:** Method Separators from Samer Assil's Tulip Method Separators, External Mod Monitor from VSoft Technologies'
  VSoft.ExternalModDetector, and part of the form file reader from Cesar Romero's delphi-dfm-noise-filter.
- **V4** is by Ian Branch and Claude Code.

## Licence

DDevExtensions is under the Mozilla Public License 2.0, in [LICENSE](LICENSE).  The parts from the JEDI Code Library and
mrExperts are under the Mozilla Public License 1.1, in [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).

Up to 4.4.15 two parts came from Plus Pack and were **not** under the Mozilla licence: the timer and the dockable window
base that some of the tools use.  From 4.4.16 both are written anew by us.  ( Corrected 2026-12-24: this page named
Jeremy North as their author.  Plus Pack's own files name Delphi Worlds; we are confirming it with Dave Nottage. )
The features that came from XE Plus Pack's and Plus Pack's ideas are credited above.

### Source code

The source of version 4 is not published at the moment.  It is expected with the formal release on 31 December 2026.

The source of every file covered by the Mozilla licences is available free of charge: open an issue in this repository
asking for it.  The complete source of version 3 is at https://github.com/ijbranch/DDevExtensionsV3.
