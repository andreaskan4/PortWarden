<div align="center">

# PortWarden

**See which ports are open on your computer, what opened them and who can reach them. Then close them.**

[![Build](https://github.com/andreaskan4/PortWarden/actions/workflows/build.yml/badge.svg)](https://github.com/andreaskan4/PortWarden/actions/workflows/build.yml)
![.NET 10](https://img.shields.io/badge/.NET-10-512BD4?logo=dotnet&logoColor=white)
![Platforms](https://img.shields.io/badge/platforms-Windows%20%7C%20macOS%20%7C%20Linux%20%7C%20Android-informational)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

</div>

PortWarden is a cross-platform port monitor and firewall manager written in C# and .NET 10.
It lists every port that is listening on your Windows, macOS or Linux computer, tells you which program opened it, who can reach it and how risky that is, and lets you **block the port** or **stop the service behind it** from a local web interface.

A smaller **Android companion app** finds devices on your Wi-Fi and scans them. It is the easiest way to check from outside whether your firewall rules really work.

---

## Features

| | |
|---|---|
| **Ports** | Everything that is listening, which process owns it and who can reach it (this computer only, one network or every network). Each port gets a risk rating and plain-language advice. Save a **baseline** so new ports stand out later, and download a **Markdown report**. |
| **Firewall** | Block chosen ports, or switch to *"block everything except the ports I allow"*. PortWarden shows the exact rules it creates (nftables, pf or Windows Firewall). |
| **Services** | Start, stop and restart background services and choose which ones start at boot (systemd, launchd or Service Control Manager). Critical services are protected, so you can't lock yourself out. |
| **Devices** | Finds everything connected to your network using ARP and mDNS, with names and manufacturers. The manufacturer list ships with the app, so nothing is looked up online. |
| **Scan** | A fast parallel TCP port scanner that also reads the **banner** each service sends back. It is limited to private networks. |
| **Connections** | Which programs are talking to which computers right now. |
| **Activity** | A log of every change made through the app. |

### How the risk rating works
A rule of thumb that combines **who can reach the port** with **what usually runs there**. It draws on a built-in guide of 59 well-known ports, each marked harmless, meant to be shared or dangerous.

| Situation | Rating |
|---|---|
| Only reachable from this computer, or blocked by your firewall rule | 🟢 Low |
| Reachable from the network, and the service is meant to be shared (SSH, HTTP…) | 🟡 Medium |
| Reachable from the network, and the port is unknown | 🟡 Medium |
| Reachable from the network, and the service is rarely safe to expose (Telnet, RDP, Redis, VNC, databases…) | 🔴 High |

---

## Engineering highlights

- **One codebase, four platforms.** Everything that differs between operating systems sits behind small interfaces (`Platform/Contracts.cs`) with a Linux, Windows and macOS implementation each. The scanner, device finder, port guide and risk logic live in a shared `PortWarden.Core` library that the Android app reuses.
- **Least privilege.** The app runs as your normal user. Only single firewall or service commands are elevated, via polkit, UAC or the macOS password prompt.
- **Defensive by design.** An app that can stop services is a target itself, so it guards its own API. [Details below](#security-design).
- **Tested on real machines.** GitHub Actions runs the test suite on Ubuntu, Windows and macOS after every push. It also applies **real firewall rules** on those throwaway runners. On Linux, a test builds two virtual computers in network namespaces and checks that the nftables rules really block traffic.
- **Ships everywhere.** CI produces self-contained builds for Windows, macOS (Intel and Apple silicon), Linux (x64 and ARM64, including Raspberry Pi) and an Android APK.

---

## Quick start

### Run from source
You need the **.NET 10 SDK**. On Linux you also need systemd, `ss` (iproute2), `nft` (nftables) and `pkexec` (polkit), which most desktop distributions include.

```bash
git clone https://github.com/andreaskan4/PortWarden.git
cd PortWarden
dotnet run --project src/PortWarden
```

Your browser opens by itself. If it doesn't, open the link printed in the terminal. In Rider or Visual Studio, open `PortWarden.slnx` and press Run.

> Start it as **yourself**, not with `sudo` or as administrator. It asks for permission only when you change the firewall or a service.

| Option | Meaning |
|---|---|
| `--port 5200` | Use another port (default `5199`) |
| `--browser false` | Don't open the browser |
| `--data /some/folder` | Keep settings in another folder |

Options go after `--`, for example `dotnet run --project src/PortWarden -- --port 5200`.

### Download a ready-made build
Every successful CI run packs a folder that runs **without installing .NET**. Sign in to GitHub, open the latest green run on the [**Actions**](https://github.com/andreaskan4/PortWarden/actions) tab and download it under *Artifacts*.

| Computer | Build | Start |
|---|---|---|
| Windows | `win-x64` | Double-click `PortWarden.exe` |
| Mac with Apple silicon | `osx-arm64` | `./PortWarden` in Terminal |
| Older Mac with Intel | `osx-x64` | `./PortWarden` in Terminal |
| Linux | `linux-x64` | `./PortWarden` in a terminal |
| Raspberry Pi (64-bit) | `linux-arm64` | `./PortWarden` in a terminal |

To build one yourself, run `dotnet publish src/PortWarden -p:PublishProfile=portable -r win-x64`. It ends up in `portable/<system>/`. Keep `wwwroot` next to the program.

The app isn't signed by a registered developer, so the first start needs an extra step:
- **Windows** may show "Windows protected your PC". Choose *More info* → *Run anyway*.
- **macOS** may refuse to open it. Run `xattr -dr com.apple.quarantine .` inside the folder once.

---

## Android companion

Requires Android 8 or newer. Download `PortWarden-Android` from the [Actions](https://github.com/andreaskan4/PortWarden/actions) tab, or build it yourself (see below).

1. Copy the APK to your phone, or connect it by USB and run `adb install PortWarden.apk`.
2. Open it. Android asks to allow installing apps from this source, because it isn't from the Play Store.

The app finds devices on your Wi-Fi, scans them and checks the phone's own ports. It can't block ports or say which app opened one, because Android doesn't allow that.

**Best use: testing your computer's firewall.** Block a port on the computer, scan the computer from your phone, and see whether the port is really closed.

<details>
<summary>Build the APK yourself</summary>

Run `./build-android.sh` on Linux or macOS. You need Java 21, the Android SDK (Android Studio installs both) and .NET with its Android tools. To keep those apart from your normal .NET:

```bash
curl -L https://dot.net/v1/dotnet-install.sh | bash -s -- --channel 10.0 --install-dir ~/.local/share/dotnet-android --no-path
~/.local/share/dotnet-android/dotnet workload install android
```

The APK is signed with a debug key that differs on every computer and every CI build. If an update won't install, uninstall the old version first.
</details>

---

## Security design

| Threat | Defence | Where |
|---|---|---|
| Other computers connecting | Listens on `127.0.0.1` only | `Program.cs` |
| Other users, or websites in your browser, calling the API | A new random secret on every start, required in a custom header | `Security/RequestGuard.cs` |
| DNS rebinding: a website pointing its own name at `127.0.0.1` | Checks the `Host` header | `Security/RequestGuard.cs` |
| The secret leaking through the process list | It is never passed on a command line | `BrowserLauncher.cs` |
| Command injection | Never uses a shell, and validates names and numbers first | `Commands/CommandRunner.cs` |
| A scanned device sending back `<script>` | Banners and names are sanitised and only ever inserted as text, behind a strict Content Security Policy | `Core/Scanning/PortScanner.cs`, `Core/Devices/Mdns.cs`, `wwwroot/js/ui.js` |
| A bug handing out administrator rights | The app runs as you, and only single firewall and service commands run elevated | `Platform/*/*Elevation.cs` |
| Locking yourself out | Services the system depends on (networking, login screen…) can't be stopped | `Platform/*/*Services.cs` |
| Passwords in reports | Reports leave out command lines, which can contain secrets | `Report.cs` |

---

## Architecture

```
src/
├── PortWarden.Core/        shared by every version
│   ├── Scanning/           TCP scanner + banner grabbing
│   ├── Devices/            ARP / mDNS device finder, manufacturer lookup
│   └── Ports/              port guide, exposure & risk rating
├── PortWarden/             desktop app: ASP.NET Core minimal API + vanilla JS UI
│   ├── Platform/           Linux · Windows · macOS implementations
│   ├── Firewall/           rule generation and state
│   ├── Security/           request guard (secret + Host check)
│   ├── Storage/            baseline, activity log, settings
│   └── wwwroot/            the web interface
└── PortWarden.Android/     Android app (WebView + the same Core library)
tests/PortWarden.Tests/     xUnit v3 tests, including a network-namespace firewall lab
```

| | Linux | Windows | macOS |
|---|---|---|---|
| Open ports | `ss` | IP Helper API | .NET and `lsof` |
| Firewall | nftables | Windows Firewall | pf |
| Services | systemd | Service Control Manager | launchd |
| Asking permission | polkit | User Account Control | macOS password window |

The Android project isn't part of `PortWarden.slnx`, so everything else builds without the Android tools.

### Tests
```bash
dotnet test                                    # unit and integration tests
sudo env "PATH=$PATH" PORTWARDEN_TEST_FIREWALL=1 dotnet test   # also change the real firewall (CI does this on throwaway machines)
```

---

## Things to try

1. Run `python3 -m http.server 8000` and watch port 8000 appear, open to every network.
2. Stop it and run `python3 -m http.server 8000 --bind 127.0.0.1`. Why does the rating change?
3. Start the first command again, block port 8000, then open `http://<your address>:8000` from your phone. Unblock it and try again.
4. Scan your own computer. Which services give away their version? Why would an attacker want to know that?
5. Switch the firewall to *"Keep it out, unless I allowed the port"* and read the rules it creates.

## Good to know

- **On Linux and macOS, firewall rules are cleared when the computer restarts.** The app tells you and offers to load them again. Windows keeps them.
- The app remembers the rules it loaded, because reading them back can need administrator rights. If another program clears them, the app won't notice.
- It doesn't read rules made by other firewalls such as ufw, Docker or Windows Firewall itself, so a port shown as open may already be blocked. On Windows that's common.
- On macOS, the Services page only lists services added by apps, Homebrew or you. Apple's own can't be changed.
- Scanning your computer from itself bypasses the firewall. Test your rules from another device.
- Devices that are asleep or on guest Wi-Fi may not show up.
- Risk ratings are based on the port number and listening address. They don't check for known vulnerabilities.

---

## ⚠️ Responsible use

Only scan computers and networks **you own or have explicit permission to test**. Port scanning other people's systems may be illegal where you live.

## License

Released under the [MIT License](LICENSE).
The font is Atkinson Hyperlegible Next, under the SIL Open Font License (`src/PortWarden/wwwroot/fonts/LICENSE.txt`).
Manufacturer names come from the public IEEE list of hardware addresses.

## Author

**Andreas Kandilas** · [@andreaskan4](https://github.com/andreaskan4)
