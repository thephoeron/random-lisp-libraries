# Survey: OPEN-CAPI (working name)

Date: 2026-12-25, revision 1 · Goes with [the pitch](2026-12-25-open-capi.md)
Author: Claude (Anthropic) · Orchestrator: "the Phoeron" Colin J.E. Lupton

## Summary

**Verdict: partly novel.** No general open-source implementation of LispWorks' CAPI was found in the Quicklisp dist (2026-11-29), Ultralisp (dist 20261225185000), GitHub code search or the web. One program, OpenMusic, has a partial stand-in for its own use on SBCL.

**Native interfaces.** The newest that Lisp can call are WinUI 3 on Windows, AppKit on macOS, and GTK 4 with libadwaita on Linux. SwiftUI can't be called. GTK 4 has a good Lisp wrapper. Windows and macOS need new ones, with parts to learn from. No Lisp use of WinUI 3 was found.

**Shared libraries.** libui is too thin. The IUP 4 fork is the best of them, and is kept here as the considered alternative.

**Terminal.** croatoan is the best ncurses wrapper, and it needs work for Windows.

For Common Lisp libraries this is mostly a **metadata survey**: names, descriptions and code-search hits, then the sources of the closest candidates. A feature buried in a larger library can be missed.

## How big CAPI is

Source: the LispWorks 8.1 [CAPI User Guide and Reference Manual](https://www.lispworks.com/documentation/lw81/capi-w/capi.htm), Windows edition, dated February 2025. A Common Lisp script read the reference pages and counted entries, documented names (an entry can document several, such as a class with its accessors) and the initargs listed on each class.

| Chapter | Package | Entries | Documented names | Class entries | Initargs listed |
| --- | --- | --- | --- | --- | --- |
| 21 | `capi` | 553 | 813 | 111 | 564 (419 distinct) |
| 22 | `graphics-ports` | 173 | 196 | 5 | 3 |
| 23 | `lw-gt` | 19 | 40 | 8 | 3 |
| 24 | `color` | 29 | 29 | 0 | 0 |
| | **Total** | **774** | **1,078** | **124** | **570** |

Treat these as close, not exact. At least one listed "initarg" is a slip in the manual's own markup. The Windows, macOS and Linux editions weren't compared.

The manual's own code also uses `editor`, `mp`, `sys` (gesture specs), `com`, `lw-tools` and others, so CAPI code isn't confined to the four packages.

**Definers among them:** `define-interface`, `define-layout`, `define-menu`, `define-command` and `define-ole-control-component` in `capi`, and `define-color-models` in `color`. `define-font-alias` and `define-color-alias` are functions.

**CAPI's own back-end design** (manual, 1.1 and [19.5](https://www.lispworks.com/documentation/lw81/capi-w/capi-host-window-system-ug-5.htm)): the model is kept apart from the window system, which it reaches through libraries named `:win32`, `:cocoa`, `:gtk` and `:motif`. `default-library`, `installed-libraries` and `convert-to-screen` expose them. open-capi's back ends follow the same idea.

## What real programs use

24 public repositories that use CAPI, found with GitHub code search, were cloned and read by a script. It counts a name when it is package-qualified, or when it appears bare and hyphenated in a file that uses CAPI. Bare one-word names (`button`, `item`) are missed and a few matches will be false.

- Documented names used by at least one program: `capi` 362, `graphics-ports` 112, `color` 14, in all 488.
- The most used are `define-interface`, `column-layout`, `row-layout`, `display`, `text-input-pane-text`, `push-button`, `apply-in-pane-process`, `choice-selected-item` and `execute-with-interface`.

| Names used by at least | Names | Median share of a program's names | Lowest share | Programs fully covered |
| --- | --- | --- | --- | --- |
| 8 programs | 77 | 60% | 28% | 0 of 24 |
| 5 programs | 164 | 75% | 54% | 3 of 24 |
| 4 programs | 218 | 82% | 65% | 4 of 24 |
| 3 programs | 274 | 89% | 71% | 5 of 24 |
| 2 programs | 353 | 94% | 82% | 7 of 24 |

- Other LispWorks packages, by number of programs: `mp` 20, `sys` 15, `lw` 15, `objc` 13, `fli` 12, `editor` 12, `hcl` 11, `win32` 10.
- 23 of the 24 contain `define-interface`, and 11 use `editor-pane`.

**The sample:** 40ants/lw-add-ons, 40ants/multitrainer, Bradford-Miller/s79-simulator, CogWorks/CogWorld, CogWorks/SANLab-CM, RyanHope/ACT-R, ashok-khanna/lisp-notes, boxer-project/boxer-sunrise, cac-t-u-s/om-sharp, calsys456/charapainter, calsys456/lw-plugins, cxxxr/window-manager, dbmcclain/Lisp-Actors, dbmcclain/LispPlotter, elrzn/7guis-capi, elrzn/quicklisp-capi, lambdamikel/RacerPorter, massung/capi_utils, openmusic-project/openmusic, sebafonte/MetaHeuristicExplorer, stylewarning/lisp-random, svetlyak40wt/ping-pong, tdrhq/slite, tuscland/lw-dns-sd.

## Prior art

| Project | Licence, last commit seen | What it is | Overlap |
| --- | --- | --- | --- |
| [OpenMusic](https://github.com/openmusic-project/openmusic), SBCL port | GPL 3, 2026-12-25 | Re-implements OpenMusic's CAPI layer on [alloy-desktop](https://github.com/PHRaposo/alloy-desktop) (GPL 3), itself on Alloy and GLFW. `lw-compat.lisp` makes a `capi` package it calls a stub (63 exports), a `gp` package with one export, and stand-ins for `mp`, `hcl` and `system`. alloy-desktop has a small `fli`. | The closest. One program, SBCL only, no `define-interface`, and GPL, so no code can move here |
| [cluiless](https://github.com/yitzchak/cluiless) | MIT, 2021-06-25 | Native windows from Lisp on Win32, Cocoa and GTK, with its own interface. About 1,200 lines, mostly windows and menus | The same plan as this one for back ends; stopped early |
| [cl-stack](https://github.com/egao1980/cl-stack) with [ui-backend-iup](https://github.com/egao1980/ui-backend-iup) | MIT, 2026-12-25 | A model-view-update window protocol with IUP and web-view back ends. Its notes list a CAPI-compatible layer as "not now". | The IUP alternative, already built; a different interface. Its author says most of its code is written by LLM agents |
| [McCLIM](https://github.com/McCLIM/McCLIM) 1.0.0 | LGPL 2, in the 2026-11-29 dist | The CLIM II toolkit. Its README names CLX (X11) as the supported back end; an SDL2 one is alpha | A different interface; draws its own controls |
| [charmed-mcclim](https://github.com/parenworks/charmed-mcclim) | MIT, 2026-05-21 | A terminal back end for McCLIM | Shows one interface on windows and terminals |
| [Alloy](https://github.com/Shirakumo/alloy) | zlib, 2025-08-13 on GitHub | A toolkit protocol with OpenGL drawing; its README says it is still in its design phase | None |
| [CLOG](https://github.com/rabbibotton/clog) | BSD 3, 2026-10-30 | GUI in a browser or web view | None |

The pages of the LispWorks users' list archived in 40ants/lisp-hug were searched for an open CAPI, with no hit. Nobody is known to have finished one, but absence from a search isn't proof.

## Each system's current interface

### Windows

- **The recommendation.** Microsoft's [developer FAQ](https://learn.microsoft.com/en-us/windows/apps/get-started/windows-developer-faq) (May 2026): "If you're building a new Windows-only app, we recommend using WinUI." WinUI 3 comes with the Windows App SDK, whose latest stable release is [2.7.2](https://learn.microsoft.com/en-us/windows/apps/windows-app-sdk/release-notes/windows-app-sdk-2-0) (8 December 2026). It follows SemVer since 2.0, and runs on Windows 10 1809 and later.
- **Languages.** Microsoft supports C# and C++. There is no flat C interface. The controls are Windows Runtime objects, a form of COM: each method is a numbered slot in an interface's table, and returns a status code with its result written through a pointer. That suits CFFI, and avoids returned structures.
- **XAML at run time.** [`XamlReader.Load`](https://learn.microsoft.com/en-us/windows/windows-app-sdk/api/winrt/microsoft.ui.xaml.markup.xamlreader) turns a XAML string into live objects. The string has one root, can't name a class or event handlers, and its result is added to content that already exists. Named objects can be found inside it. XAML files needn't be compiled for this.
- **Hosting.** [`DesktopWindowXamlSource`](https://learn.microsoft.com/en-us/windows/windows-app-sdk/api/winrt/microsoft.ui.xaml.hosting.desktopwindowxamlsource) puts WinUI content inside an ordinary Win32 window.
- **Start-up** needs an application object with two interfaces that the caller implements, so that the controls' styles are found. IUP's C++ driver and Microsoft's Rust library both do this. In Lisp it means a COM object made of callbacks.
- **The runtime isn't part of Windows.** It is [installed once](https://learn.microsoft.com/en-us/windows/apps/package-and-deploy/unpackage-winui-app) with Microsoft's installer, or its files are [copied beside the program](https://learn.microsoft.com/en-us/windows/apps/package-and-deploy/self-contained-deploy/deploy-self-contained-apps). Microsoft says the second makes the output "significantly larger". It also needs a manifest inside the program file, and for a Lisp that file is the Lisp's own. Untested.
- **Tables.** [`TableView`](https://learn.microsoft.com/en-us/windows/apps/develop/ui/controls/table-view) is experimental and "might change or be removed". IUP builds its table from `ListView` in about 4,200 lines of C++.
- **Win32 instead.** Its controls are plain C and part of Windows. Microsoft's [dark mode guide](https://learn.microsoft.com/en-us/windows/apps/desktop/modernize/ui/apply-windows-themes) for Win32 covers detecting the setting and the title bar, and leaves the rest to the program.

**Precedent outside Microsoft's tools:**

| Project | Language | What it shows |
| --- | --- | --- |
| [windows-reactor](https://github.com/microsoft/windows-rs/tree/master/crates/libs/reactor), Microsoft, preview | Rust | WinUI 3 with no XAML compiler, bindings generated from metadata, runtime installed or beside the program, tested on GitHub's Windows machines |
| [waterui](https://github.com/water-rs/waterui/issues/596) | Rust | The same by an outside author; much of it still unvalidated by its own account |
| IUP 4's WinUI driver | C++ | WinUI 3 inside Win32 windows, controls placed in a `Canvas`, drawing by Direct2D, `XamlReader` for list templates; 36,500 lines |
| [modus](https://github.com/modus-lisp/modus) (MIT, 2026-12-25) | Common Lisp, own compiler | XAML strings loaded, controls found by name, handlers attached, inside a Win32 window. It uses the older XAML built into Windows, not WinUI 3. Its metadata reader is plain Common Lisp |

**Common Lisp and .NET:**

| | [DotCL](https://github.com/dotcl/dotcl) | [Bike](https://github.com/Lovesan/bike) |
| --- | --- | --- |
| What it is | A Common Lisp that runs on .NET | A Quicklisp library that starts .NET inside another Lisp, through CFFI |
| Licence | MIT | MIT |
| State | 0.1.39, 2026-12-23. Public since April 2026. 51 of 65 commits by one person | 0.15.0, last commit 2026-11-07. One author |
| Standard | ansi-test passes "except for one deliberate deviation", by its README | not applicable |
| Libraries | alexandria, bordeaux-threads, closer-mop and trivial-main-thread load. CFFI loads with a patch, and fails 16 of its 688 tests. croatoan and cl-falsify aren't in its list | runs on SBCL and CCL on Windows; ECL doesn't there |
| Can define .NET classes | yes | can make objects that .NET can call; subclassing a control wasn't found |
| Handlers | yes | yes; CCL has trouble when another thread calls back |
| WinUI 3 | through MAUI in its sample, which [uses WinUI 3 on Windows](https://learn.microsoft.com/en-us/windows/apps/windows-dotnet-maui). Its Windows page names WinUI only in a heading | no example. It has a WPF one, which loads its window from XAML |
| macOS and Linux | MAUI has no Linux, and uses Mac Catalyst on macOS, not AppKit | same .NET libraries |
| What users need | .NET, or a self-contained program | .NET, Bike's interop DLL, and the Windows App Runtime |

### macOS

- **SwiftUI can't be reached.** Its views are Swift generics. Even the bridge to AppKit, [`NSHostingView<Content>`](https://developer.apple.com/documentation/swiftui/nshostingview), is a Swift generic class, which the Objective-C runtime can't create. Using it would need a compiled Swift library for each kind of view.
- **AppKit is current.** Apple's 2026 session [Modernize your AppKit app](https://developer.apple.com/videos/play/wwdc2026/289/) adds AppKit interfaces for macOS 27. The [2025 session](https://developer.apple.com/videos/play/wwdc2025/310/) says of the new design: "build your app with Xcode 26. A lot of the new design will start working right away."
- **The program file decides.** The look depends on the kit that the main program file was built with. CPython has an [open issue](https://github.com/python/cpython/issues/139404) for the same reason: its interpreter is the program file. SBCL's 2.4.0 file for Apple silicon, the newest macOS one on sbcl.org, records kit 14.2 (read from the file). Changing the recorded number with Apple's `vtool` may work; no confirmed case was found.
- **Structures.** SBCL's `sb-alien` passes and returns structures by value since 2.6.1, on x86-64 and arm64. Its callbacks can return them too, as almighty-bolt does. CFFI does it on other Lisps with an extra system based on libffi.
- **First thread.** AppKit takes work only on the program's first thread. The author of barista found that trivial-main-thread stops delivering once AppKit's loop runs, and uses the system's main queue instead.
- **Interface files** (nibs) are compiled by Xcode's tools (from memory), so they don't help a Lisp library.

### Linux

- **No system toolkit.** GNOME's is GTK 4 (4.24.2 stable) with [libadwaita](https://github.com/GNOME/libadwaita) (1.10.0), whose README calls it "building blocks for modern GNOME applications". KDE's is Qt, in C++ only.
- **GTK 5** doesn't exist yet. GTK's notes on it say the old tree and list widgets will go, so we would use `GtkColumnView`.
- **Window positions** are gone from GTK 4, and Wayland doesn't let programs set them. The CAPI manual says that LispWorks ignores `x` and `y` on Wayland for the same reason.
- **GtkBuilder** makes windows from XML at run time. It saves little here, because GTK's functions are plain C.

### Fit with what CAPI needs

| CAPI needs | WinUI 3 | AppKit (from memory, unless linked above) | GTK 4 |
| --- | --- | --- | --- |
| Controls at given positions | yes, `Canvas` | yes | yes, `GtkFixed` |
| Trees | yes, `TreeView` | yes | yes, with some assembly |
| Multi-column lists | **experimental**; build from `ListView` | yes | yes, `GtkColumnView` |
| Menus and pop-up menus | yes | yes | yes |
| Drawing, transforms, images | yes, Direct2D | yes, Core Graphics | yes, Cairo |
| Off-screen drawing | yes, Direct2D to an image | yes | yes, Cairo |
| Input methods in a canvas | not checked | yes | yes |
| File, font and colour dialogs | yes, from Win32 | yes | yes |
| Printing | yes; needs the window's handle | yes | yes |
| Drag and drop, clipboard | yes | yes | yes |
| Window position | yes, from the Win32 frame | yes | **no** on Wayland |
| Modal dialogs that return a value | from Win32, or a nested loop | yes | needs a nested loop |
| Accessibility | built into the controls (from memory) | built in (from memory) | good on Linux |

LispWorks' own CAPI runs on Win32, Cocoa and GTK, which shows that native interfaces of these families are sufficient.

### Existing Lisp wrappers

| Project | System | Licence, last commit | Use here |
| --- | --- | --- | --- |
| [cl-cffi-gtk4](https://github.com/crategus/cl-cffi-gtk4) | GTK 4 | MIT, 2026-12-22 | **reuse**. Developed on SBCL and Ubuntu, runs on Windows. Not in Quicklisp or Ultralisp. GitHub holds a current mirror |
| [cl-gtk4](https://github.com/bohonghuang/cl-gtk4) | GTK 4, libadwaita | LGPL 3, 2025-06-03 | second choice. In Quicklisp. Needs GTK's introspection files at run time |
| [FTW](https://github.com/fjames86/ftw) | Win32 | MIT, 2026-09-11 | **reuse** for frames and dialogs. In Quicklisp; about 700 definitions |
| [Doors](https://github.com/Lovesan/doors) | Win32, COM | MIT, 2024-11-21 | a model for COM objects written in Lisp |
| [Zulu-Inuoe/win32](https://github.com/Zulu-Inuoe/win32) | Win32 | CC0, 2022-06-01 | reference |
| [modus](https://github.com/modus-lisp/modus) | WinRT, older XAML | MIT, 2026-12-25 | **adapt** its metadata reader; learn from its XAML code |
| [cocoas](https://github.com/Shinmera/cocoas) | Objective-C | zlib, 2025-08-13 | small helper for message calls; in Quicklisp |
| [calsys456/objc](https://github.com/calsys456/objc) | Objective-C | 0BSD, 2026-02-22 | maps classes to CLOS; a candidate base |
| [coca](https://github.com/li-yiyang/coca-libffi) | AppKit | LLGPL, 2026-03-22 | tested on macOS 26.2 with SBCL only |
| [cl-nextstep](https://github.com/byulparan/cl-nextstep) | AppKit | public domain or 0-clause MIT, 2026-09-10 | needs a compiled C part |
| [barista](https://github.com/40ants/barista) | AppKit menus | Unlicense, 2026-08-23 | its notes on threads and callbacks |
| [almighty-bolt](https://github.com/killianarts/almighty-bolt) | macOS, Windows | MIT, 2026-12-15 | draws its own controls, but shows SBCL defining Objective-C classes, and COM objects for screen readers on Windows x64 and ARM64 |

`cl-winui`, `cl-appkit` and `cl-adwaita` had no hit in Quicklisp, Ultralisp or Common Lisp code search.

### How much code a native back end takes

IUP 4 is the best yardstick found, since each of its drivers covers about the same set of controls as CAPI needs. Lines counted from its sources, comments included:

| Driver | Lines |
| --- | --- |
| Win32 | 51,000 |
| Cocoa | 48,400 |
| WinUI | 36,500 |
| GTK 3 | 32,300 |
| GTK 4 | 32,200 |

Lisp should need fewer, and open-capi's core does work that IUP's drivers repeat. My guess is 8,000 to 10,000 lines of Lisp for each adapter and hand-written wrapper, against about 6,000 for one IUP back end. For three systems that is about five times as much.

## Shared GUI libraries compared (the alternative)

"Read" means the repository, headers or documentation were read for this survey. None of these was run except GTK 3.

| | Licence | State | C API | Native controls | Windows, macOS, Linux | Accessibility | Lisp binding |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **IUP 4** ([gen2brain/iup-go](https://github.com/gen2brain/iup-go)) | MIT | 4.2.0; last commit 2026-12-07; one author | yes, about 310 functions | yes | Win32, Cocoa, GTK 3 by default; also WinUI, GTK 4, Qt | names settable on all three; descriptions not on Win32 | [cl-stack-iup](https://github.com/egao1980/cl-stack-iup) (MIT, IUP 4.0.0); [lispnik/iup](https://github.com/lispnik/iup) (MIT, IUP 3.29) |
| **IUP 3** (PUC-Rio) | MIT | not checked; its site was refused | yes | yes | Windows and Linux | not checked | lispnik/iup, [cl-iup](https://github.com/klimenko-serj/cl-iup) (2013) |
| **libui-ng** ([repo](https://github.com/libui-ng/libui-ng)) | MIT | last commit 2025-03-15; "mid-alpha" | yes | yes | all three | not checked | [cl-ui](https://github.com/jinwoo/cl-ui) (2016), [cl-libui](https://github.com/yitzchak/cl-libui) (2020, "not ready") |
| **libui** ([repo](https://github.com/andlabs/libui)) | MIT | last commit 2021-01-02 | yes | yes | all three | not checked | the same two |
| **GTK 4** ([repo](https://github.com/GNOME/gtk)) | LGPL 2 or later | 4.24.2 stable; very active | yes | on Linux; draws its own elsewhere | all three | good on Linux; AccessKit on Windows and macOS | [cl-cffi-gtk4](https://github.com/crategus/cl-cffi-gtk4) (MIT, 2026-12-22), [cl-gtk4](https://github.com/bohonghuang/cl-gtk4) (LGPL 3) |
| **GTK 3** | LGPL 2 or later | 3.24.52; fixes only, next release due March 2027 | yes | as GTK 4 | all three | not checked | [cl-cffi-gtk3](https://github.com/crategus/cl-cffi-gtk3) (MIT; its author calls it deprecated) |
| **Qt 6** | LGPL 3, GPL or commercial | very active | C++; C shims exist ([libqt6c](https://github.com/rcalixte/libqt6c), MIT) | imitates native styles | all three | not checked | CommonQt (2020), Qtools (2023); none for Qt 6 found |
| **wxWidgets** ([repo](https://github.com/wxWidgets/wxWidgets)) | LGPL with an exception | active | C++ only | yes | all three | not checked | none maintained found |
| **Tk 9** ([repo](https://github.com/tcltk/tk)) | BSD-style | 9.1.0 tagged | yes, small; driven by Tcl strings | themed | all three | screen-reader commands documented | nodgui (LLGPL, needs Tk 9), LTK (2022); both use a separate process |
| **FLTK** ([repo](https://github.com/fltk/fltk)) | LGPL with exceptions | active | C++; [cfltk](https://github.com/MoAlyousef/cfltk) shim (MIT) | no | all three | not checked | none found |

These would have been one layer over every system. Revision 1 goes to each system directly instead, and keeps this comparison in case that proves too much.

### Fit of the shared libraries

| CAPI needs | IUP 4 | libui-ng | GTK 4 | Tk 9 |
| --- | --- | --- | --- | --- |
| Controls at given positions (pinboard, computed layouts) | yes, `IupCbox` | **no** | yes | yes |
| Trees | yes | **no** | yes | yes |
| Multi-column lists | yes, `IupTable` | table | yes | yes |
| Pop-up menus | yes | **no** | yes | yes |
| Canvas with transforms, clipping, transparency | yes | yes | yes, with Cairo | partial (from memory) |
| Images in a canvas | yes | **no** | yes | yes |
| Off-screen drawing | **not documented**; a canvas's drawing can be read back as an image | not found | yes | partial (from memory) |
| Text input through input methods in a canvas | yes, `TEXTINPUT_CB` | not found | yes | partial (from memory) |
| File, font and colour dialogs | yes | files; buttons for the others | yes | yes |
| Printing | yes, `IupPrintDlg` | **no** | yes | yes |
| Drag and drop | yes | not found | yes | files and data: not checked |
| Window position | yes (from memory, Wayland leaves placement to the desktop) | not checked | **removed**; needs platform calls | yes |
| Modal dialogs that return a value | yes, `IupPopup` | file and message boxes | `gtk_dialog_run` removed | yes |

**Why IUP 4 is the best of these.** It is the only one found that is native on all three platforms, plain C, permissively licensed and close to complete for CAPI. cl-stack's author reached the same view independently, and its binding's CI builds and tests on Windows, macOS and Linux.

**Its risks.** One person wrote all of the last 400 commits (1 November to 7 December 2026). Drawing calls are documented as valid only between begin and end on a canvas or print page. `IupDrawGetImage` returns that canvas's drawing as an image, but nothing documents drawing without a canvas, so pixmap ports need a solution. cl-stack's notes report a custom-drawn button on macOS; not confirmed here.

**GTK everywhere.** LispWorks' own CAPI runs on GTK 3 by default on Linux, so GTK is known to be sufficient. GTK 4's migration guide confirms that window positioning and `gtk_dialog_run` are gone, and `GtkTreeView` is deprecated since 4.10.

## Terminal libraries compared

| Library | In Quicklisp | Licence | What it gives | Windows |
| --- | --- | --- | --- | --- |
| **croatoan** 0.4 | 2026-11-29 | MIT | ncurses through CFFI, with forms, fields, menus, dialogs, drop-downs, layouts, text areas and trees in Lisp. Developed on Ubuntu with SBCL | no Windows entry in its library definition |
| **cl-charms** 0.2.0 | 2026-01-01 | MIT | thin CFFI layer over curses | an entry for an ncurses or PDCurses DLL; its README says colours aren't supported there |
| **cl-ncurses** 0.1.4 | 2010-10-06 | MIT-style | UFFI bindings, for Unix | no |
| **cl-tui** | 2020-04-27 | MIT | higher layer on cl-charms | "rarely tested" |
| **cl-termbox** | 2021-10-20 | MIT | termbox, no curses | Linux only |
| **uncursed** 0.7.0 | 2026-11-29 | BSD 3; examples GPL 3 | no curses; mouse, colours, thread-safe wake-up; no widgets yet | yes |
| **charmed** 0.1.0 | 2026-11-29 | MIT | pure Lisp escape sequences | Windows Terminal listed as a terminal; the Lisps it supports are listed for Linux |
| **cl-tuition** 2.6.0 | 2026-11-29 | MIT | model-view-update terminal programs | not checked |

croatoan is the only one with both ncurses and most of the controls CAPI needs. It says its API isn't stable before 1.0, so the adapter should pin a release. Its upstream repository isn't on GitHub; this plan works from the Quicklisp release.

ncurses itself builds for native Windows with MinGW, and its notes call that port "work in progress". PDCursesMod is a mostly public-domain alternative for the Windows console.

## Lisps, callbacks and threads

- **CFFI** lists ABCL, Clasp, CLISP, Clozure CL, CMUCL, ECL, LispWorks and SBCL among its supported Lisps. All seven back ends of interest here have callback code. Its CI runs SBCL, CCL, ECL, ABCL, CLISP and CMUCL on Linux, SBCL and CCL on macOS, and SBCL on Windows. Clasp isn't in it.
- **ABCL** goes through Java Native Access.
- **CMUCL** is 32-bit x86, by CFFI's own CI notes, so it needs 32-bit native libraries.
- **ECL** needs its dynamic FFI to load a library at run time.
- **SBCL:** CFFI's manual says callbacks aren't supported on every platform. They are on the three used here, by the projects above.
- **Threads:** WinUI, AppKit and GTK each want one thread, and each has a way to queue work to it (its dispatcher queue, the main dispatch queue, `g_idle_add`). croatoan's README says ncurses isn't thread-safe and offers a queue to its thread. CAPI on Cocoa also runs every interface in one thread ([manual, 4.1](https://www.lispworks.com/documentation/lw81/capi-w/capi-general-considerations-ug-1.htm)).
- **Main thread:** trivial-main-thread (zlib) has code to find it on SBCL, CCL, ECL, Clasp, CMUCL and LispWorks, but not ABCL or CLISP.

## Feasibility check

Two small probes were written and run on SBCL 2.6.11, Linux x86-64, with CFFI from Quicklisp and libraries already installed:

1. **GTK 3 under a virtual screen (Xvfb).** A window with a button was built. Clicking it from code called a Lisp function on the UI thread, and a second thread posted work that also ran on the UI thread. Floating-point traps were masked.
2. **ncurses inside tmux.** A box and a label were drawn, and tmux returned the screen as text, so a terminal back end can be compared as text.

No probe ran on Windows or macOS, and neither used IUP or croatoan. By the survey's safety rule, downloaded sources were read, not run.

## Legal background

Facts and sources only.

- *Google LLC v. Oracle America, Inc.* (US Supreme Court, 2021): copying Java's declaring code for a new implementation was fair use; whether such code can be copyrighted was left open. Read in the [Congressional Research Service summary](https://www.congress.gov/crs_external_products/LSB/PDF/LSB10597/LSB10597.1.pdf), not in the opinion.
- *SAS Institute v. World Programming*, C-406/10 (Court of Justice of the EU, 2012): functionality, programming language and data-file formats aren't protected by copyright; reproducing a manual can infringe. A UK court later upheld the claim about the manual. Read in [Wikipedia's article](https://en.wikipedia.org/wiki/SAS_Institute_Inc_v_World_Programming_Ltd), not in the judgments.
- **LispWorks licence** ([text](https://www.lispworks.com/products/lw-eula.txt)): section 3 bars reverse engineering, decompiling and derivative works of the licensed program; section 8 gives no right in LispWorks' trademarks.
- **CAPI manual** ([notice](https://www.lispworks.com/documentation/lw81/capi-w/capi-legal-page.htm)): all rights reserved. LispWorks and KnowledgeWorks are named as registered trademarks; CAPI isn't.
- Not researched: Canadian law, trademark registers outside one US listing, patents.

## Naming check

- **open-capi:** no system or project by that name in Quicklisp or Ultralisp, and no Common Lisp hit in code search. **Clash in another field:** [OpenCAPI](https://www.hpcwire.com/2022/08/01/opencapi-to-be-folded-into-cxl/), an interconnect standard for processors.
- **CAPI** also names the Common ISDN API, Microsoft's CryptoAPI and IBM's Coherent Accelerator Processor Interface.
- US trademark filings listed for LispWorks Ltd by [Justia](https://trademark.justia.com/owners/lispworks-limited-477786): LISPWORKS, DATAWORKS, DATAWORKS/LS, LIQUID COMMON LISP. None for CAPI.
- **cl-capi:** no hit by name in Quicklisp or Ultralisp. The new wrappers' names are covered above.
- Still open: GitHub's repository search failed (HTTP 502), so an unindexed repository by either name isn't ruled out.

## What was searched

- **Quicklisp** 2026-11-29: the system and release lists by name. Quickdocs: capi, gui, toolkit, ncurses, curses, tui, terminal, libui, iup, gtk, qt, wxwidgets, tk.
- **Ultralisp:** capi, open-capi, libui, iup, ncurses, curses, gtk4, gui, qt, tk, and the release list by name.
- **GitHub code search, Common Lisp:** `capi:define-interface`, `capi:execute-with-interface`, `capi:pinboard-layout`, packages named CAPI or graphics-ports, `defmacro define-interface`, libui and IUP bindings. For revision 1: Windows Runtime, COM, Objective-C runtime, `NSWindow`, libadwaita and `Microsoft.UI.Xaml` calls.
- **Web:** open-source CAPI clones, the names, the legal cases, libui-ng's state, and the current state of WinUI 3, AppKit, GTK 4 and libadwaita. Some Microsoft, Apple and GitHub pages were read as stored copies from September to December 2026.
- **Archives read from the dist**, MD5-checked, extracted into their own directories, never loaded: croatoan, cl-charms, cl-ncurses, cl-termbox, uncursed, charmed, cl-tuition, cl-tui, McCLIM, LTK, nodgui, cocoas, Hemlock, cl-cffi-gtk, cl-gtk4, FTW, classowary, trivial-main-thread.
- **Refused by the network settings**, so not read at their own sites: gtk.org, doc.qt.io, docs.wxwidgets.org, tcl-lang.org, the PUC-Rio IUP site, invisible-island.net (ncurses), pdcurses.org, cliki.net, repology.org, mcclim.common-lisp.dev, supremecourt.gov and eur-lex.europa.eu. Their GitHub repositories or other sources were used where available.
