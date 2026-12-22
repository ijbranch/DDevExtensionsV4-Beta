# DDevExtensions V4 Beta

DDevExtensions adds tools to the Delphi 13 IDE: code checks, faster navigation, build helpers, form designer helpers,
debugger windows and wizards.  It works in both the 32-bit and the 64-bit IDE.

**This is a beta, version 4.0.0 Beta.**  It is a best effort, with no guarantees: use it at your own risk.  Most of it is
well tried, but some features are new.

This repository holds the compiled plug-in and its installer, not the source ( see [Source code](#source-code) ).

## What you need

- Delphi 13 or RAD Studio 13 ( product version 37.0 ).  Older versions are not supported; use
  [DDevExtensions V3](https://github.com/ijbranch/DDevExtensionsV3) for those.
- It was built and tested with IDE build 37.0.60952.  With an earlier build of 13 it has not been tried.

## Install or update

1. Download `DDevExtensions-4.0.0-Beta.zip` from the Releases page.
2. Right-click the zip, choose **Properties**, tick **Unblock** if it is there, and click **OK**.
3. Extract every file into one folder.
4. Close every Delphi IDE.
5. Run `DDevExtensionsReg.exe`, tick the IDEs you want and click **Install**.

The files are not digitally signed, so Windows may show a warning when you start the installer.  `SHA256SUMS.txt` on the
Releases page lets you check your download.

The files are copied to `%APPDATA%\DDevExtensions`.  Your settings are kept when you update, from V3 as well.  V3 and V4
cannot both run in the same IDE: installing V4 into Delphi 13 replaces V3 there.

After a start of the IDE the tools are in **Tools > DDevExtensions**, and the options in
**Tools > Options > Third Party > DDevExtensions**.

## Remove

Close every Delphi IDE, run `DDevExtensionsReg.exe` again, tick the IDEs and click **Uninstall**.  Your settings are kept.

## If something goes wrong

Please open an issue in this repository.  Say which IDE it was ( 32-bit or 64-bit ), its build number from
**Help > About**, what you did and what you saw.

## The files

| File | What it is |
|---|---|
| `DDevExtensionsReg.exe` | The installer, which also removes the plug-in |
| `DDevExtensionsD130.dll` | The plug-in for the 32-bit IDE |
| `DDevExtensionsD130x64.dll` | The plug-in for the 64-bit IDE |
| `CompileInterceptorW.dll` | A helper the 32-bit plug-in needs |
| `CompileInterceptorWx64.dll` | The same helper for the 64-bit plug-in |

## Credits

- **Andreas Hausladen** wrote DDevExtensions: https://www.idefixpack.de/ddev
- **The DelphiPraxis fork** ( https://github.com/DelphiPraxis/DDevExtensions ) and everyone who contributed to either:
  TetzkatLipHoka, Bart Coppens, Sven Harazim, Fred Schetterer, Stefan Glienke, cmgeuze, baka0815, kalwados, Hiroyuki Hori,
  Zane Duffield, Oliver Rick, Michael Koch and Joshua Gardner.
- **Jeremy North** ( JED Software ) wrote XE Plus Pack and Plus Pack.  Many of V4's new features come from them, among them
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
mrExperts are under the Mozilla Public License 1.1 ( https://www.mozilla.org/MPL/1.1/ ).

Two parts are the work of Jeremy North ( JED Software ), remain his copyright and are **not** under the Mozilla licence:
the timer and the dockable window base that some of the tools use.

### Source code

The source of every file covered by the Mozilla licences is available free of charge: open an issue in this repository
asking for it.  The complete source of version 3 is at https://github.com/ijbranch/DDevExtensionsV3.
