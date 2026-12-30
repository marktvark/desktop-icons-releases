# Desktop Icons releases

![Desktop Icons: your icons, back where you left them](DesktopIcons-hero.png)

Builds of **Desktop Icons**, a small tray tool for Windows by Marek Veselý. It remembers where your desktop icons are
and puts them back when Windows shuffles them, for example after docking a laptop. This repository holds only the
released files, no source code.

## Download

1. Get `DesktopIcons.exe` from the [latest release](https://github.com/marktvark/desktop-icons-releases/releases/latest).
2. Put it in a folder of its own where you can write, for example `Documents\Desktop Icons`. It keeps its data next to itself.
3. Run it. No installation and no admin rights are needed.

Windows may warn that the file isn't commonly downloaded (it isn't code-signed): choose **More info → Run anyway**.

## Usage

Right-click the pink icon next to the clock.

![The tray menu, light and dark](menu.png)

| Menu item | What it does |
|---|---|
| **Save layout...** | Asks for a name and saves the current positions for the connected monitors |
| **Restore** | Lists your layouts and the last 10 automatic saves |
| **Delete layout** | Deletes one of your layouts |
| **Restore automatically when monitors change** | Puts the icons back after docking or undocking |
| **Save automatically every 30 minutes** | Saves only if something moved |
| **Start with Windows** | On by default |

Each monitor setup has its own layouts.

## Update

Choose **Exit** in the menu, replace `DesktopIcons.exe` with the new one and run it. Your layouts stay.
Every [release](https://github.com/marktvark/desktop-icons-releases/releases) says what it brings.

## Uninstall

Turn off **Start with Windows**, choose **Exit** and delete the folder.
