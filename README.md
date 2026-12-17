<img align="right" src="media/cover.png" alt="Network Ops cover art" width="215">

# Network Ops

**From Student to Engineer** · Circuit NetCalc beta · Single player

A desk moved. A Finance PC went offline. Can you trace the cable, find the fault and prove your fix works?

Practise network engineering in a 3D office with **350 missions**, from a guided first shift to a 2:37 AM outage across three branches.

[Release notes](https://github.com/qxyyim100-hash/network-ops/releases/tag/circuit-netcalc-beta.1) · [Panduan Bahasa Melayu](PANDUAN.md) · [Game page on itch.io](https://muhammad-qayyim.itch.io/network-ops)

<br clear="right">

## Download the game

Choose **one ZIP** and extract the entire folder. Keep all the files together. GitHub's automatic “Source code” archives contain the documentation and pictures only.

| Download | Requirements | Open after extracting |
| --- | --- | --- |
| [Windows · 38.4 MB](https://github.com/qxyyim100-hash/network-ops/releases/download/circuit-netcalc-beta.1/NetworkOps-Circuit-Windows-NetCalc.zip) | Windows x64 | `NetworkOps.exe` |
| [macOS · 46.3 MB](https://github.com/qxyyim100-hash/network-ops/releases/download/circuit-netcalc-beta.1/NetworkOps-Circuit-macOS-NetCalc.zip) | macOS 12+, Intel or Apple silicon | Read `Panduan-Mac.txt` or `START-HERE.txt`, then open `NetworkOps.app` |
| [Linux · 35.7 MB](https://github.com/qxyyim100-hash/network-ops/releases/download/circuit-netcalc-beta.1/NetworkOps-Circuit-Linux-x64-NetCalc.zip) | x86-64, glibc 2.34+ | Run `./NetworkOps.x86_64` |

[SHA-256 checksums](SHA256SUMS.txt) · Each ZIP includes the full game, launch instructions and a NetCalc guide.

**Mac and Linux testers** — Native playtesting is still pending for these builds. This Mac beta has no Apple Developer ID signature or notarization. macOS may block it. Keep your security settings in place. If the app is flagged as damaged or malicious, stop and report the warning.

## Your first shift

1. Select **Beginner** in **Settings → Play mode**, then choose **Work**.
2. Walk to the lobby gate with **WASD**. Press **E** to scan your badge, then walk through.
3. For ticket **INC-101**, talk to the employee, check the link and test the repair. Press **Z** for directions, **T** for the guide or **F1** for controls.

| Trace the cable | Watch the incident |
| --- | --- |
| ![Patch leads on the access switch, router and firewall](media/rack.png) | ![Six screens in the Network Operations Centre show traffic, links and alarms](media/noc.png) |

## Try NetCalc

Press **B → IT laptop → NetCalc**. Enter `10.30.0.75/26` in the IPv4 calculator. Look for network `10.30.0.64/26` and broadcast `10.30.0.127`. Try splitting it into four `/28` subnets.

The laptop also supports IPv6, VLSM planning and route aggregation. The calculator runs offline and leaves the current mission unchanged. It was independently implemented for this game, inspired by [Fauzan Mustaffa's NetCalc](https://github.com/mhdfauzanmus99/netcalc).

## Feedback

Press **F12** to save a report locally. Check it for personal details before [opening a public issue](https://github.com/qxyyim100-hash/network-ops/issues/new). Include your operating system, ticket ID, what you tried and what happened. Screenshots are optional.

The game uses a simulated network. The optional Wikipedia search sends your query to Wikipedia.

Designed and developed by **MUHAMMAD QAYYIM BIN MOHD ZAMBRI**.
