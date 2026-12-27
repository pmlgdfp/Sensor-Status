# Sensor Status

State of the radars and other sensors.

**English** · [Português](README.pt.md) · [Download](download) · [Manual in PDF](manual/Sensor-Status-Manual-EN.pdf)

![Sensor Status](images/sensor-status.png)

## Install and use, in short

1. Download [`Sensor-Status-Setup.exe`](download/Sensor-Status-Setup.exe?raw=true), close EuroScope and open the installer. Choose the **Plugins** folder of the package of your vACC.
2. Open EuroScope: **OTHER SET** > **Plug-ins...** > **Load** > **Sensor-Status.dll**. In the same window, move your displays to the list **Allowed to draw on types**.
3. The window appears on the radar. Type `.LFRSENSOR` and press <kbd>Enter</kbd> to close it or open it again.

## Introduction

### What it is

The **Sensor Status** window tells which sensors are giving data.

### What it is for

- Notice if the connection is failing.

### What you need

- EuroScope 3.2 (Windows) with the package of your vACC working.

## Installation

### What there is to download

Everything is on the project page, in the folder [`download`](download). Choose **one** of these files:

| File | What it is for |
|---|---|
| [`Sensor-Status-Setup.exe`](download/Sensor-Status-Setup.exe?raw=true) | Installer. This is the easiest way. |
| [`Sensor-Status.zip`](download/Sensor-Status.zip?raw=true) | The plug-in, this manual and the licences, to copy by hand. |
| [`Sensor-Status.dll`](download/Sensor-Status.dll?raw=true) | Only the plug-in. |

### With the installer

1. Close EuroScope.
2. Open **Sensor-Status-Setup.exe**. If Windows says “Windows protected your PC”, click **More info** and then **Run anyway**: the program does not have a paid signature.
3. Choose the **Plugins** folder of the package of your vACC, inside the EuroScope folder (for example, `EuroScope\LPPC\Plugins`).
4. Press **Install** and wait until it ends.

### By hand

1. Close EuroScope.
2. Copy **Sensor-Status.dll** to the **Plugins** folder of the package of your vACC. Do not rename the file: the name tells the plug-in which part to switch on.

### Loading the plug-in in EuroScope

1. Open EuroScope and press **OTHER SET**, then **Plug-ins...**
2. Press **Load** and choose **Sensor-Status.dll**.
3. Click **Sensor Status** in the list at the top. Below it, move the displays where you want to see it (for example, **Standard ES radar screen**) from the list **Forbidden to draw on types** to the list **Allowed to draw on types**, with the **<<** button.
4. Press **Close**. When you close EuroScope, accept saving the profile.

> [!TIP]
> You can have several parts loaded at the same time: they join by themselves and do not disturb each other. If you want all of them at once, use the project **Radar-Tools**, which has everything in one file.

### Updating and removing

**To update:** close EuroScope and install over it, or replace **Sensor-Status.dll** with the new one. The positions of the windows are kept.

**To remove:** in **OTHER SET** > **Plug-ins...**, select **Sensor Status**, press **Unload** and delete the file. EuroScope goes back to what it was: none of its files are changed.

## The window

### The Sensor Status window

![The Sensor Status window](images/sensor-status-numbered.png)

| No. | What it is |
|---|---|
| **1** | Title bar: drag it to move the window. The square on the right closes it. |
| **2** | Shows or hides each group: **RADAR**, **WAM** and **ADS-B**. |
| **3** | **Type**: R is radar, W is multilateration and A is ADS-B. |
| **4** | **Unknown** in yellow: no data arrives from that sensor. |

## Step by step

### Opening and closing

1. Type `.LFRSENSOR` and press <kbd>Enter</kbd>. The window appears.
2. Drag the title bar to where you want it.
3. Next time it opens in the same place, open or closed as you left it.

> [!NOTE]
> The state comes from the data that EuroScope receives from the network.

## Commands

| Command | What it does |
|---|---|
| `.LFRSENSOR` | Opens or closes the window. |

## If something goes wrong

| Problem | What to do |
|---|---|
| Nothing appears on the radar. | In **OTHER SET** > **Plug-ins...** check that the display you are using is in the list **Allowed to draw on types**. |
| EuroScope says that it cannot load the plug-in. | Right-click the `.dll` file > **Properties** > tick **Unblock** > **OK**. Windows blocks files that come from the internet. |

If none of this helps, open an **Issue** on the project page (https://github.com/pmlgdfp/Sensor-Status/issues) with the EuroScope version, what you did and what appeared. A picture of the screen helps a lot.

## Source code

The code is in [`src`](src). All the tools come from the same code: the name of the DLL tells which part is switched on (the table is in `mod199.h`).

To build it: Python 3 with `pip install ziglang`, the file `EuroScopePlugIn.h` (EuroScope plug-in development files) in the folder `src/inc`, and then

```
bash src/build.sh Sensor-Status
```

## Licence

GPL-3.0: [LICENSE](LICENSE). The work of other people is in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md). For flight simulation only.
