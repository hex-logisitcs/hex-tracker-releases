# HEX Logistics Tracker

Official Windows releases for HEX Logistics. Update manifests are signed; application source stays private.

[Download the 0.0.4-dev Windows installer](https://github.com/hex-logisitcs/hex-tracker-releases/releases/download/v0.0.4-dev/HEX-Tracker-Setup-x64.exe)

Run **HEX-Tracker-Setup-x64.exe**. Setup adds HEX Logistics to your Windows apps and Start menu, checks the map runtime and offers ETS2 telemetry setup. The game and Discord are separate prerequisites. Missing WebView2 installation needs internet access; protected game folders or the Microsoft Visual C++ runtime can require a Windows permission prompt. Existing game plugins are preserved.

A [portable ZIP](https://github.com/hex-logisitcs/hex-tracker-releases/releases/download/v0.0.4-dev/HEX-Tracker-Windows-x64.zip) is also available. Extract the entire package into a writable folder and start **HEX Tracker.exe**. Discord sign-in and active HEX membership are required. No GitHub account is needed to download public releases. Normal uninstallation preserves your local profile and shared Microsoft/game components.

## Automatic updates

Clients verify signed update metadata and package checksums before installation. Installation waits until there is no active job and the truck is stationary.

Development numbering starts at **0.0.1-dev**, followed by **0.0.2-dev**, **0.0.3-dev**, etc. These builds follow the development channel. Existing 5.x preview installations first receive the signed **5.1.0-alpha.5** transition update, then join the development channel. Stable clients continue to follow the stable channel.

Older clients using the previous feed need a one-time installation of a GitHub-enabled package.

This repository contains public update manifests, release notes and packaged downloads. Third-party notices and corresponding source, where required, are included in each Windows package.
