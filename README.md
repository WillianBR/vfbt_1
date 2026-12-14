<!-- Screenshot checklist (all PNG, all in docs/images/): 

	vfbt_splash.png Splash screen of the IDE 
	vfbt_ide_overview.png Whole IDE: designer, Toolbox, properties, Output 
	vfbt_form_designer.png Drawing controls with the mouse 
	vfbt_code_editor.png Code editor with an event procedure open 
	vfbt_build_run.png F9 build, Output panel, program running 
	vfbt_putty_ssh.png IDE running over SSH in PuTTY (+ tmux, for bragging rights) 
	vfbt_windows_terminal.png IDE running on Windows 11 
	vfbt_example_servicos.png examples/Servicos (systemd + GridView) 
	vfbt_example_clientes.png examples/Clientes (SQLite3) 
	vfbt_gridview.png GridView close-up 
	vfbt_menu_editor.png Menu editor 
	vfbt_msgbox.png A good old MsgBox 
	
	https://github.com/WillianBR/vfbt_1/
	
-->

<p align="center">
  <img src="docs/images/vfbt_splash.png" alt="VFBT splash screen" width="760">
</p>

<h1 align="center">VFBT: Visual FreeBasic for Terminal</h1>

<p align="center">
  <b>Draw your screen. Write the logic. Ship one executable.</b><br>
  <i>A visual RAD IDE that lives in the terminal and builds terminal applications.</i><br>
  <i>Yes, inside your SSH session. No, you don't need a GUI. Yes, the mouse works.</i>
</p>

<p align="center">
  <img alt="Status"    src="https://img.shields.io/badge/status-0.5%20pre--release-orange">
  <img alt="Platforms" src="https://img.shields.io/badge/platforms-Linux%20%7C%20Windows-blue">
  <img alt="Language"  src="https://img.shields.io/badge/language-FreeBASIC-6a5acd">
  <img alt="Engine"    src="https://img.shields.io/badge/engine-C%2B%2B17-informational">
  <img alt="Database"  src="https://img.shields.io/badge/database-SQLite3%20built--in-success">
</p>

---

## Table of contents

1.  [What is VFBT?](#what-is-vfbt)
2.  [Why does it exist?](#why-does-it-exist)
3.  [A quick look](#a-quick-look)
4.  [Main features](#main-features)
5.  [Strengths](#strengths)
6.  [Limitations (the honest section)](#limitations-the-honest-section)
7.  [Hello, terminal: a tiny example](#hello-terminal-a-tiny-example)
8.  [Getting started](#getting-started)
9.  [Why you should try it](#why-you-should-try-it)
10. [Calling all FreeBASIC programmers: build libraries!](#calling-all-freebasic-programmers-build-libraries)
11. [Feedback, bugs and ideas](#feedback-bugs-and-ideas)
12. [Sponsors](#sponsors)
13. [Roadmap](#roadmap)
14. [FAQ](#faq)
15. [Credits and license](#credits-and-license)

---

## What is VFBT?

**VFBT (Visual FreeBasic for Terminal)** is a **Rapid Application Development (RAD) environment** that runs
**inside a text terminal** and produces **native terminal applications** written in
[FreeBASIC](https://www.freebasic.net).

If you remember **Visual Basic** (or, if you're seasoned enough to have the mileage, **Visual Basic for MS-DOS**,
1992), you already know how it works:

1. **Draw** your form with the mouse: buttons, lists, text boxes, grids, menus.
2. **Double-click** a control and write what it does, in plain FreeBASIC.
3. **Press F9** and get **one native executable**, with the forms embedded inside it.
4. **Copy** that file to a server and run it. That's the whole deployment plan.

It runs on **Linux** (over SSH, in PuTTY, Windows Terminal, xterm, tmux...) and on the **Windows 10/11 console**.

Think of it as *VB-DOS on steroids*, minus the 80x25 screen, the 16 colors and the 1992 haircut.

---

## Why does it exist?

Because the modern cloud is a sea of Linux servers without a desktop, and the people who keep them alive work
in a black window over SSH, often at 3 AM, often under pressure.

Every team needs small tools there: a menu to start and stop services, a screen to look at message queues, a log
viewer with colors, a little form to register things in a local database. The **logic** of these tools is tiny.
The **interface** is what eats the week:

| Option today             | What you get                                 | What it costs you                                 |
|--------------------------|----------------------------------------------|---------------------------------------------------|
| Shell script with `read` | It works. Nobody else dares to use it        | Low effort, low quality, high regret              |
| `dialog` / `whiptail`    | One box at a time                            | No real forms, no events                          |
| C + ncurses              | Excellent results                            | Days of coordinates, key codes and `SIGWINCH`     |
| Python TUI frameworks    | Excellent results                            | An interpreter and libraries on every server      |
| A web dashboard          | Pretty pictures                              | HTTP server, open port, TLS and a security review |
| **VFBT**                 | **Visual forms, events, colors, mouse, SQL** | **Minutes to a few hours. One file to deploy**    |

VFBT was born from that daily pain, from a deep respect for what Visual Basic got right in the 90s, and from a
simple observation: **the terminal never went away. It just moved to the server room.**

Also, honestly: because building it is fun. Tools made by people who use them every day tend to be good tools.

---

## A quick look

<p align="center">
  <img src="docs/images/vfbt_ide_overview.png" alt="The VFBT IDE: designer, Toolbox, properties bar and Output" width="900"><br>
  <i>The whole IDE, in text mode. No pixels were harmed in the making of this screen.</i>
</p>

<p align="center">
  <img src="docs/images/vfbt_form_designer.png" alt="Drawing controls on a form with the mouse" width="900"><br>
  <i>Drag a rectangle, get a control. Grab a corner, resize it. Exactly like you remember.</i>
</p>

<p align="center">
  <img src="docs/images/vfbt_code_editor.png" alt="Code editor with an event procedure" width="900"><br>
  <i>Double-click a control and land right inside its event procedure.</i>
</p>

---

## Main features

### The IDE

| Feature                  | What it does                                                                               |
|--------------------------|--------------------------------------------------------------------------------------------|
| Text-mode IDE            | Runs inside SSH. No GUI needed on the server, nor on your side                             |
| Mouse **and** keyboard   | Click, drag, resize, wheel, double-click. Everything also reachable without a mouse        |
| Visual form designer     | Draw controls with the mouse, resize them by the handles, copy, paste, align               |
| Floating Toolbox         | VB-DOS style. Move it wherever it doesn't bother you                                       |
| Properties bar           | Pick a property and its value at the top, with lists instead of cryptic acronyms           |
| Object Inspector         | Select any control, even one that got lost outside the visible area                        |
| Code editor              | FreeBASIC syntax highlighting, line numbers, Event Procedures, Find/Replace (project-wide) |
| Menu editor              | Design the menu bar of your application                                                    |
| Build and run            | **F9** builds, **Shift+F9** builds and runs. Build options in a dialog                     |
| `vfbt_lint`              | Checks your code before the compiler does, and warns about risky practices                 |
| PuTTY-friendly shortcuts | `Ctrl+K` C / X / V / D / B / K for when the terminal "eats" your Shift keys                |
| Team Readme on startup   | Your IT/Infra team can show a "read this first" text when the IDE opens                    |
| English and Portuguese   | The IDE speaks `en` and `pt_BR`                                                            |

### The runtime (what your programs get)

| Feature                     | What it does                                                                    |
|-----------------------------|---------------------------------------------------------------------------------|
| Classic controls            | Form, Label, TextBox, Button, CheckBox, OptionButton, ListBox, ComboBox         |
| TextMemo                    | Multi-line text with scroll bars, line numbers, read-only mode                  |
| GridView                    | Spreadsheet-like data display, fed by events, with per-cell colors              |
| Timer                       | Interval in seconds (fractions allowed). Snake and Tetris say thank you         |
| Canvas                      | A character-cell drawing area                                                   |
| Menus and StatusBar         | Application menu bar and an always-visible status line                          |
| MsgBox / InputBox           | The best debugger of the 90s, still working                                     |
| Control arrays              | `Index` and `Count`, VB style                                                   |
| Keyboard events             | `KeyPress`, `KeyDown` with `vbKey*` constants, `KeyPreview` on the form         |
| Built-in **SQLite3**        | A full relational database in one file. No server, no driver, no installation   |
| Threads with typed messages | Worker threads talk to the UI through a message queue, without freezing it      |
| Run external programs       | Sync (with timeout) or async (live stdout/stderr through pipes)                 |
| `FormatEx` / `FormatMask`   | printf-style and VB-style mask formatting                                       |
| Error handling and LOG      | Templates for `On Local Error`, plus a log file you can read the morning after  |
| Truecolor                   | `#RRGGBB` everywhere, automatic fallback to 256 colors when the terminal is shy |
| Unicode / UTF-8             | Accents, box-drawing characters and symbols, without hacks                      |
| C/C++ API                   | The runtime also ships a C header (`vfbt_rt.h`) for the curious                 |

### The output

* **One native executable**, statically linked, with the forms embedded in it.
* **No interpreter**, no virtual machine, no loose files to forget on the way to production.
* Runs **inside the SSH session you already have**: no new ports, no new services, the same authentication
  and audit trail. Your security team may even smile. Results may vary.

<p align="center">
  <img src="docs/images/vfbt_build_run.png" alt="Building with F9 and running the program" width="900"><br>
  <i>F9. Coffee sip. Done.</i>
</p>

---

## Strengths

1. **Visual, in the terminal.** We don't know of another tool that offers a mouse-driven form designer running
   inside an SSH session and producing native executables. If you know one, tell us; we'll buy it a coffee.
2. **RAD productivity.** You draw instead of computing coordinates, and you only write the business logic.
3. **Zero-dependency deployment.** Copy one file. Run it. Works on hardened servers where installing packages
   requires three approvals and a sacrifice.
4. **Secure by design.** No web server, no open port. External content shown in the Canvas runs in a sandbox.
5. **Light on the network.** Text interfaces move very few bytes. Slow VPN at 3 AM? Still usable.
6. **Readable language.** FreeBASIC is easy to read, even for people who don't program all day. The person who
   inherits your tool will thank you (or at least won't curse you).
7. **Data included.** SQLite3 is built in, with an object-oriented, DAO-inspired API.
8. **Linux and Windows.** Start a project on Windows, finish it on Linux, or the other way around.
9. **Familiar from minute one.** `Caption`, `Text`, `ForeColor`, `Enabled`, `Button1_Click`... You know these.
10. **Engineered with care.** C++17 engine compatible with GCC 8 (RHEL 8), Doxygen-documented code and an
    automated test suite that runs on every change.

---

## Limitations (the honest section)

We'd rather you read it here than find out on a Friday night.

| Limitation                      | Details                                                                               |
|---------------------------------|---------------------------------------------------------------------------------------|
| **Pre-1.0 software**            | Version 0.5. Things work, things change, and some things will surprise you            |
| No IntelliSense (yet)           | A cheat sheet and a testers' guide are in `docs/` while we work on it                 |
| No step-by-step debugger        | `MsgBox`, `Debug.Print` and the LOG file are your friends for now                     |
| Minimum terminal size           | IDE needs **140x40** on Linux and **120x30** on Windows. Your programs can be smaller |
| Terminals have opinions         | PuTTY and tmux may swallow some Shift combinations. Use the `Ctrl+K` shortcuts        |
| Static executables only         | No shared-library build mode for now                                                  |
| Menus                           | One level of submenus                                                                 |
| No macOS (yet)                  | Linux and Windows 10/11 x64 only. macOS is on the wish list                           |
| Some examples are OS-specific   | E.g. `examples/Servicos` talks to `systemd`, so it is Linux-only by nature            |
| Not on the roadmap for 1.0      | TN3270 bridge, embedded Lua, other databases, custom-control plugins                  |
| Small team                      | One main developer (plus an AI pair programmer). That's why **you** are reading this  |
| You need to know some FreeBASIC | Not much. If you can read `If ... Then ... End If`, you're halfway there              |

---

## Hello, terminal: a tiny example

Draw a form with a `TextBox` (`txtName`), a `Button` (`cmdHello`) and a `Label` (`lblResult`).
Double-click the button and type:

```vb
'' Fired when the user clicks the button (or presses Enter on it)
Sub cmdHello_Click()
    Dim As String sName = Trim(txtName.Text)

    If sName = "" Then
        MsgBox "Please type your name first.", vbExclamation, "Hello"
        Exit Sub
    End If

    lblResult.ForeColor = "#55FF55"
    lblResult.Caption   = "Hello, " & sName & "! Welcome to the terminal."
End Sub
```

Press **Shift+F9**. That's it. The window, focus, Tab order, mouse, colors, redraw on resize and a clean exit were
already handled. You never had to learn what `termios`, `ioctl` or `ESC [ ? 1049 h` mean (but if you want to, the
engine source is right there).

<p align="center">
  <img src="docs/images/vfbt_msgbox.png" alt="A MsgBox in the terminal" width="600"><br>
  <i>Some things never go out of style.</i>
</p>

---

## Getting started

> Packages and installers are being prepared for the 1.0 release. Until then, this section is a work in progress,
> and so, frankly, is the author's sleep schedule.

| Platform                   | How                                                            | Status    |
|----------------------------|----------------------------------------------------------------|-----------|
| RHEL 8+ / Rocky Linux      | RPM package, installs under `/opt/WillianBR/vfbt`              | Testing   |
| Debian / Ubuntu / Zorin OS | DEB package                                                    | Planned   |
| Windows 10 / 11 x64        | Installer with FreeBASIC and the GNU toolchain bundled         | Planned   |
| From source                | `make release` (Linux) or MSYS2 MINGW64 (Windows). See `docs/` | Available |

The FreeBASIC compiler and the toolchain are **bundled and tested together**: you shouldn't have to hunt for
parts on the internet.

Once it's running:

1. `File > New Project`.
2. Draw something nice.
3. Double-click it and write something useful.
4. Press **F9**.
5. Show it to a colleague and watch them say "wait, that's a terminal?".

<p align="center">
  <img src="docs/images/vfbt_putty_ssh.png" alt="VFBT running over SSH in PuTTY" width="440">
  &nbsp;
  <img src="docs/images/vfbt_windows_terminal.png" alt="VFBT running on Windows 11" width="440"><br>
  <i>Left: Linux over SSH in PuTTY. Right: Windows 11. Same project, same IDE.</i>
</p>

---

## Why you should try it

* **You are a sysadmin or DevOps engineer** and you're tired of writing "just one more" shell menu that only
  you understand.
* **You lead an operations team** and want the night shift to click "Restart" on a screen that asks
  "Are you sure?", instead of typing `systemctl` on the wrong server.
* **You grew up with QuickBASIC, VB-DOS or VB6** and you miss that feeling of drawing a form and seeing it
  work five minutes later. (We miss it too. That's why we built this.)
* **You program in FreeBASIC** and want a visual front end for your code without leaving the console.
* **You teach programming** and want event-driven programming without first explaining a GUI toolkit.
* **You work with mainframes** and feel at home with screens, fields and PF keys.

Here are two real examples from the `examples/` folder:

<p align="center">
  <img src="docs/images/vfbt_example_servicos.png" alt="examples/Servicos: systemd services in a GridView" width="900"><br>
  <i><code>examples/Servicos</code>: systemd services collected by a worker thread and shown in a GridView,
  with colors by state. Start, Stop, Restart and logs, without typing a single command.</i>
</p>

<p align="center">
  <img src="docs/images/vfbt_example_clientes.png" alt="examples/Clientes: SQLite3 CRUD" width="900"><br>
  <i><code>examples/Clientes</code>: a small CRUD on SQLite3, with foreign keys and a background report.</i>
</p>

**So please: try it, break it, and tell us what happened.** A good bug report is worth more than a
thousand stars. (We'll take the stars too, though.)

---

## Calling all FreeBASIC programmers: build libraries!

VFBT gives you forms and events. **The world out there needs connectors.** The FreeBASIC community has always
been great at writing libraries; VFBT gives those libraries a visual home and an audience of people who
need them at work.

### What a VFBT library looks like

* A FreeBASIC **`Type`** with methods, split into **`.bi`** (declarations) and **`.bas`** (implementation),
  in the spirit of a VB6 `.cls` file.
* Or a **C library with a `.bi` wrapper**, which FreeBASIC calls natively.
* The `'#VFBT:unit` directive lets the IDE compile a library's `.bas` only once.
* Per-OS **object files** (`.o`) can be added to a project for linking, with a hash check so nobody mixes
  the Windows ones with the Linux ones by accident.

### Libraries we'd love to see

| Area                 | Ideas                                                               |
|----------------------|---------------------------------------------------------------------|
| Linux administration | systemd / D-Bus, journald, users and groups, processes, cron        |
| Messaging            | IBM MQ, MQTT, AMQP                                                  |
| Data formats         | JSON, YAML, CSV, XML helpers, XLS/XLSX readers                      |
| Network              | HTTP/REST client, SSH/SFTP, LDAP                                    |
| Databases            | PostgreSQL, MySQL/MariaDB, ODBC                                     |
| Security             | Hashing, encryption, password vaults                                |
| Mainframe            | TN3270 bridge, EBCDIC conversion                                    |
| UI goodies           | Charts in text mode, extra dialogs, a date picker that doesn't hurt |

Got one already? **Open an issue or a discussion** and tell us about it. We'll gladly link it from this README
and help make it fit nicely into VFBT projects.

---

## Feedback, bugs and ideas

VFBT is being shaped by the people who use it. Your feedback is not a courtesy: **it's a feature request
for the whole community.**

* 🐞 **Found a bug?** Open an issue with your OS, terminal (PuTTY, Windows Terminal, xterm, tmux...), terminal
  size, what you did, what you expected and what happened. The LOG file helps a lot.
* 💡 **Have an idea?** Open a discussion. Small, practical ideas tend to ship fastest.
* 🖼️ **Built something with VFBT?** Send us a screenshot. We may proudly show it here.
* 📝 **Spotted a typo or an unclear doc?** Pull requests are very welcome, especially in `docs/`.

Please be kind and specific. "It doesn't work" is a mood, not a bug report.

---

## Sponsors

VFBT is developed in spare time, on a personal laptop, mostly after the real job and before the coffee runs
out. Sponsorship turns "someday" into a date on the calendar.

**Your support would fund:**

| Item                        | Why it matters                                                       |
|-----------------------------|----------------------------------------------------------------------|
| Dedicated development hours | Reaching 1.0 (and 1.1, and beyond) faster                            |
| Test infrastructure         | VMs and CI for RHEL 8/9/10, SUSE, Debian/Ubuntu, Arch, Windows 10/11 |
| Code-signing certificate    | Windows installers without scary warnings, easier corporate adoption |
| Documentation and tutorials | A "VFBT for Dummies"-style guide, videos and more examples           |
| Packaging                   | RPM/DEB repositories, Windows installer and an update channel        |

**Companies:** if your teams live in SSH sessions, VFBT can save real hours of real people. Let's talk about
priorities for the features you need, training and support.

**Individuals:** every contribution helps, and so does a star, a share, or a nice word in a forum.

> 💛 Sponsorship links will be published here: *GitHub Sponsors: coming soon.*

---

## Roadmap

| Version | Focus                                                                      | Status           |
|---------|----------------------------------------------------------------------------|------------------|
| 0.5     | IDE, designer, code editor, build, runtime, SQLite3, threads, GridView     | **You are here** |
| 1.0     | Polish, installers (RPM, Windows), documentation, examples, public release | In progress      |
| 1.1     | GridView editing, more controls, DEB package, quality-of-life improvements | Planned          |
| Later   | IntelliSense, help system, custom-control plugins, TN3270, Lua, macOS      | Wish list        |

Wish list items depend on time, feedback and, let's be honest, sponsors.

---

## FAQ

**Is this Visual Basic?**
No. It's inspired by Visual Basic, it borrows its best ideas (and many of its names), but the language is
**FreeBASIC** and the target is the **terminal**.

**Do I need X11, Wayland or a desktop on the server?**
No. If you can SSH into it, VFBT can run there.

**Does the executable need VFBT installed on the target server?**
No. It's a single, statically linked native executable. Copy and run.

**Why FreeBASIC?**
Clear BASIC syntax, native 64-bit code through GCC, Linux and Windows support, direct calls to C libraries and
a license that lets you distribute your executables as you see fit. And over 20 years of community behind it.
(Fun fact: FreeBASIC was founded by a Brazilian, and so was VFBT.)

**Can I use it at work?**
That's exactly what it was built for. Check the license once it's published, and your company's policies.

**Why "for Terminal"?**
To avoid confusion with other "Visual FreeBASIC" projects for Windows GUIs, which are great in their own world.
The **T** is for **Terminal**, and it's the whole point.

**Is the answer to life, the universe and everything still 42?**
Yes. But it's now available in truecolor, with a fallback to 256 colors.

---

## Credits and license

* Created and maintained by **[@WillianBR](https://github.com/WillianBR)**.
* Built on the shoulders of giants: [FreeBASIC](https://www.freebasic.net),
  [SQLite](https://www.sqlite.org), [Expat](https://github.com/libexpat/libexpat), GCC and the MSYS2 project.
* In memory of the people who made programming approachable: John G. Kemeny and Thomas E. Kurtz, who created
  BASIC at Dartmouth in 1964, **on terminals**. We're just bringing it home.

**License:** *to be announced before the public 1.0 release.*

---

<div align="center">

[![Buy me a coffee](https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png)](https://www.buymeacoffee.com/willianbr)

</div>

<p align="center">
  <i>Visual FreeBasic for Terminal: the power of Visual Basic, the freedom of FreeBASIC,<br>
  and the ubiquity of the terminal.</i><br><br>
  <b>⭐ If VFBT made you smile, star the repo. If it made you productive, tell a friend.<br>
  If it saved your night shift, consider sponsoring. ⭐</b>
</p>
