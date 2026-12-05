# ESP-IDF Setup on Ubuntu Using VS Code and EIM

A step-by-step guide to installing **Espressif ESP-IDF on Ubuntu through Visual Studio Code (VS Code)** using the **ESP-IDF Installation Manager (EIM)** workflow integrated with the ESP-IDF VS Code extension.

> **Tested configuration**
>
> - Ubuntu 24.04 LTS
> - Visual Studio Code 1.149.0 (official `.deb` package)
> - ESP-IDF VS Code extension 2.3.0
> - ESP-IDF Installation Manager (EIM) 0.23.2
> - ESP-IDF v6.1.1
> - Development board: ESP32-C6-DevKitC-1
>
> **Last updated:** 5 December 2026

This guide documents the VS Code-based EIM installation workflow used and verified during the tutorial. It does **not** cover standalone EIM installation through APT or command-line installation.

---

## Table of contents

1. [Introduction](#1-introduction)
2. [System requirements](#2-system-requirements)
3. [Install prerequisite packages](#3-install-prerequisite-packages)
4. [Install Visual Studio Code](#4-install-visual-studio-code)
5. [Install the ESP-IDF VS Code extension](#5-install-the-esp-idf-vs-code-extension)
6. [Install ESP-IDF using EIM from VS Code](#6-install-esp-idf-using-eim-from-vs-code)
7. [Configure the ESP-IDF extension](#7-configure-the-esp-idf-extension)
8. [Verify the installation](#8-verify-the-installation)
9. [Create and build the Blink example](#9-create-and-build-the-blink-example)
10. [Flash the firmware](#10-flash-the-firmware)
11. [Open the serial monitor](#11-open-the-serial-monitor)
12. [Troubleshooting](#12-troubleshooting)
13. [Useful commands](#13-useful-commands)
14. [Official references](#14-official-references)

---

## 1. Introduction

ESP-IDF (Espressif IoT Development Framework) is Espressif's official development framework for ESP32-series microcontrollers. It provides the toolchain, build system, libraries, configuration tools, and debugging utilities required to develop firmware for supported ESP chips.

For this tutorial, ESP-IDF is installed using the **ESP-IDF Installation Manager (EIM) launched from the ESP-IDF extension in VS Code**.

The workflow covered here is:

1. Install Ubuntu development prerequisites.
2. Install Visual Studio Code.
3. Install the Espressif ESP-IDF extension.
4. Launch EIM from VS Code.
5. Use EIM's Easy Installation workflow to install ESP-IDF and its tools.
6. Select the installed ESP-IDF version in the VS Code workspace.
7. Run the ESP-IDF Doctor diagnostic.
8. Create, build, flash, and monitor the `get-started/blink` example.

### Installation workflow

```text
Ubuntu 24.04 LTS
       |
       v
Install prerequisites
       |
       v
Install Visual Studio Code
       |
       v
Install ESP-IDF VS Code extension
       |
       v
Launch EIM from the VS Code extension
       |
       v
Install ESP-IDF + tools using Easy Installation
       |
       v
Select ESP-IDF version in VS Code
       |
       v
Run ESP-IDF Doctor
       |
       v
Create -> Build -> Flash -> Monitor
```

---

## 2. System requirements

The tutorial was prepared and tested with the following configuration:

| Component | Tested configuration |
|---|---|
| Operating system | Ubuntu 24.04 LTS |
| Development environment | Visual Studio Code |
| VS Code version | 1.149.0 |
| ESP-IDF VS Code extension | 2.3.0 |
| ESP-IDF Installation Manager | 0.23.2 |
| ESP-IDF version | 6.1.1 |
| Example target | ESP32-C6 |
| Development board | ESP32-C6-DevKitC-1 |

Commands are written for Ubuntu 24.04 LTS. Package names and procedures may differ on other Linux distributions.

---

## 3. Install prerequisite packages

Open a terminal and update the Ubuntu package index:

```bash
sudo apt update
```

Install the development dependencies and utilities:

```bash
sudo apt install -y \
    git \
    wget \
    flex \
    bison \
    gperf \
    python3 \
    python3-pip \
    python3-venv \
    cmake \
    ninja-build \
    ccache \
    libffi-dev \
    libssl-dev \
    dfu-util \
    libusb-1.0-0
```

These packages provide common build utilities, Python support, USB utilities, and libraries used by embedded development tools.

### 3.1 Configure serial-port permissions

On Ubuntu, access to USB serial devices is commonly controlled by the `dialout` group.

Add your current user to this group:

```bash
sudo usermod -a -G dialout $USER
```

**Important:** Log out of your Ubuntu session and log back in (or reboot) for the new group membership to take effect.

After logging back in, check your group membership:

```bash
groups
```

Confirm that `dialout` appears in the output.

---

## 4. Install Visual Studio Code

Download the official **Visual Studio Code `.deb` package for Debian/Ubuntu**:

https://code.visualstudio.com/download

Choose the package matching your system architecture. For a typical 64-bit Ubuntu PC, download the Debian/Ubuntu `.deb` package.

Open a terminal and navigate to the Downloads directory:

```bash
cd ~/Downloads
```

Install the downloaded package:

```bash
sudo apt install ./code_*.deb
```

Launch Visual Studio Code from the applications menu, or run:

```bash
code
```

**Note:** This tutorial uses the official VS Code `.deb` package. It does not use the Snap build.

---

## 5. Install the ESP-IDF VS Code extension

1. Open Visual Studio Code.
2. Open the Extensions view using `Ctrl + Shift + X`.
3. Search for **ESP-IDF**.
4. Install **ESP-IDF**, published by **Espressif Systems**.

You can also open the extension from the Visual Studio Code Marketplace:

https://marketplace.visualstudio.com/items?itemName=espressif.esp-idf-extension

After installation, open the Command Palette:

```text
Ctrl + Shift + P
```

Search for and run:

```text
ESP-IDF: Open ESP-IDF Installation Manager
```

This command launches the EIM workflow from the VS Code extension.

---

## 6. Install ESP-IDF using EIM from VS Code

The **ESP-IDF Installation Manager (EIM)** installs and manages ESP-IDF versions and their required tools.

### 6.1 Launch EIM

In VS Code, open the Command Palette (`Ctrl + Shift + P`) and run:

```text
ESP-IDF: Open ESP-IDF Installation Manager
```

This launches the ESP-IDF Installation Manager (EIM) from the VS Code extension.

**First launch: missing WebKitGTK library**

On our Ubuntu 24.04 system, the first launch did not succeed. The terminal reported that the shared library `libwebkit2gtk-4.1.so.0` was missing.

Install the missing WebKitGTK package:

```bash
sudo apt update
sudo apt install -y libwebkit2gtk-4.1-0
```

After the package installation completes, run **ESP-IDF: Open ESP-IDF Installation Manager** again from the VS Code Command Palette.

**Next issue: EIM opens as a blank, white, or black window**

After installing the missing package, EIM launched, but its window was blank and the interface did not render correctly.

Close the blank EIM window before applying the workaround in the next subsection.

### 6.2 Resolve the blank EIM window

On our Ubuntu system, launching EIM with the WebKit DMA-BUF renderer disabled resolved the blank-window issue.

Run this command in a terminal:

```bash
WEBKIT_DISABLE_DMABUF_RENDERER=1 ~/.espressif/eim_gui/eim
```

EIM v0.23.2 then opened with its graphical interface rendered correctly.

This workaround was used after the WebKitGTK package was installed and after the normal launch from VS Code produced a blank window.

### 6.3 Install ESP-IDF using Easy Installation

Once the EIM interface is visible:

1. Select **Start Installation**.
2. Choose **Easy Installation**.
3. Select **ESP-IDF v6.1.1**.
4. Use the installation directory:

   ```text
   ~/.espressif
   ```

5. Continue with the installation. The package shown for our setup was approximately **2.40 GB**.
6. Select **Start Installation** and wait for the process to complete.
7. When prompted about the downloaded archive, select **Keep**.
8. Select **Go to Dashboard**.

EIM installs the ESP-IDF framework and the required tools and Python environment.

### 6.4 Installation paths

On the test system, the installation was located under:

```text
~/.espressif/
```

The paths observed were:

```text
ESP-IDF:
~/.espressif/v6.1.1/esp-idf

ESP-IDF tools:
~/.espressif/tools
```

The exact installation path can differ depending on the selected version and installation configuration.

---
## 7. Configure the ESP-IDF extension

After EIM completes the installation, configure VS Code to use the installed ESP-IDF version.

### 7.1 Open a workspace folder

Before selecting the ESP-IDF version, open a workspace folder in VS Code.

For example, create a projects directory:

```bash
mkdir -p ~/esp/projects
```

In VS Code, select **File → Open Folder** and open:

```text
~/esp/projects
```

Opening a workspace is important because the extension needs an open workspace when configuring the ESP-IDF environment.

### 7.2 Select the installed ESP-IDF version

Open the Command Palette (`Ctrl + Shift + P`) and run:

```text
ESP-IDF: Select Current ESP-IDF Version
```

The extension should detect the ESP-IDF installation registered through EIM.

Select the version installed in the previous step, for example:

```text
ESP-IDF v6.1.1
```

### 7.3 Run the ESP-IDF Doctor diagnostic

Open the Command Palette and run:

```text
ESP-IDF: Doctor Command
```

The diagnostic checks the ESP-IDF extension configuration and related tool paths.

On the tested system, the overall configuration result was **PASS**.

### 7.4 Open an ESP-IDF terminal and verify the version

Use the ESP-IDF Terminal provided by the VS Code extension. The extension configures this terminal with the selected ESP-IDF environment.

On the tested machine, the environment could also be activated explicitly with:

```bash
. "$HOME/.espressif/tools/activate_idf_v6.1.1.sh"
```

Check the installed version:

```bash
idf.py --version
```

Expected output for this tutorial's tested setup:

```text
ESP-IDF v6.1.1
```

**Important:** The activation script name contains the ESP-IDF version. If you install a different version, use the activation script generated for that version. When working inside VS Code, prefer the ESP-IDF Terminal provided by the extension.

---

## 8. Verify the installation

Before creating a project, confirm the following:

- VS Code opens normally.
- The Espressif ESP-IDF extension is installed.
- EIM completed the ESP-IDF installation.
- **ESP-IDF: Select Current ESP-IDF Version** lists the installation.
- **ESP-IDF: Doctor Command** reports a successful configuration.
- `idf.py --version` reports the expected version in an ESP-IDF-enabled terminal.

---

## 9. Create and build the Blink example

To verify the toolchain, create Espressif's `get-started/blink` example.

### 9.1 Create the example project

1. Open the Command Palette (`Ctrl + Shift + P`).
2. Run:

   ```text
   ESP-IDF: Show Examples Projects
   ```

3. Browse to:

   ```text
   get-started → blink
   ```

4. Create the example project in your workspace.
5. Open the created project folder in VS Code.

### 9.2 Select the target chip

Set the target chip to match your hardware.

For the ESP32-C6-DevKitC-1 used in this tutorial:

```text
esp32c6
```

Use the ESP-IDF extension's target selection command or the corresponding target control in the VS Code status bar.

The equivalent terminal command is:

```bash
idf.py set-target esp32c6
```

**Important:** Select the target that matches your actual ESP32 board.

### 9.3 Configure the onboard RGB LED

The ESP32-C6-DevKitC-1 used for this test has an addressable RGB LED. Configure the example for an LED strip rather than a conventional single GPIO LED.

Open the project configuration menu:

```bash
idf.py menuconfig
```

Navigate to:

```text
Example Configuration
    └── Blink LED type (LED strip)
```

Use these settings:

| Setting | Value |
|---|---|
| Blink LED type | LED strip |
| LED strip backend peripheral | RMT (default) |
| Blink GPIO number | 8 |
| Blink period | 1000 ms |

Save the configuration and exit `menuconfig`.

These settings were verified with the ESP32-C6-DevKitC-1. Other boards may use a different LED type, GPIO, or configuration.

### 9.4 Build the project

Run:

```bash
idf.py build
```

Alternatively, use the **Build** action in the ESP-IDF VS Code interface.

A successful build should complete without errors and produce the application binary.

---

## 10. Flash the firmware

Connect the development board to your Ubuntu computer using a USB cable that supports data.

### 10.1 Identify the serial device

On Linux, the board may appear as a device such as:

```text
/dev/ttyUSB0
```

or:

```text
/dev/ttyACM0
```

The test ESP32-C6-DevKitC-1 appeared as:

```text
/dev/ttyACM0
```

The exact device name depends on the board's USB interface and the host system.

List available serial devices:

```bash
ls /dev/ttyACM* /dev/ttyUSB* 2>/dev/null
```

### 10.2 Flash from the VS Code extension

In the ESP-IDF VS Code interface:

1. Select the detected serial port.
2. Start the **Flash** operation.
3. If prompted for the flashing method, select the option appropriate for the connected interface and bootloader workflow.

The following combination was used successfully with the test board:

| Item | Selection |
|---|---|
| Physical board connector | ESP32-C6 USB |
| Linux device | `/dev/ttyACM0` |
| ESP-IDF flashing option | UART |

The flash operation completed successfully and the onboard RGB LED started blinking.

**UART vs. USB connector:** Selecting **UART** in the ESP-IDF flashing options worked even though the physical connector used was labelled **ESP32-C6 USB**. The connector/interface used on the board and the flashing transport option shown in the extension are separate selections. Choosing UART in this workflow did not mean that the separate USB-to-UART connector had to be used.

### 10.3 Equivalent terminal command

The equivalent terminal command is:

```bash
idf.py -p /dev/ttyACM0 flash
```

Replace `/dev/ttyACM0` with the serial device detected on your computer.

---

## 11. Open the serial monitor

After flashing, open the serial monitor to view application logs.

From the ESP-IDF terminal:

```bash
idf.py -p /dev/ttyACM0 monitor
```

You can also flash and start the monitor in one command:

```bash
idf.py -p /dev/ttyACM0 flash monitor
```

To exit the ESP-IDF serial monitor, press:

```text
Ctrl + ]
```

---

## 12. Troubleshooting

The following notes cover issues encountered during this setup and common checks for this VS Code-based workflow. Some fixes are environment-specific; apply them only when the described symptom matches your system.

### Issue 1: EIM does not launch from VS Code

**Possible symptoms**

- The EIM window does not appear.
- The extension reports that the installer could not be launched.
- The launch fails when VS Code is installed through Snap.
- A process exits with code `127`.

**What to check**

This tutorial used the official VS Code `.deb` package, not the Snap build. If you installed VS Code through Snap and EIM fails to launch, the Snap environment may be interfering with EIM or its dependencies.

If you choose to replace the Snap installation, remove it:

```bash
sudo snap remove code
```

Then install the official `.deb` package from:

https://code.visualstudio.com/download

From the Downloads directory:

```bash
cd ~/Downloads
sudo apt install ./code_*.deb
```

Reopen VS Code and try **ESP-IDF: Open ESP-IDF Installation Manager** again.

### Issue 2: ESP-IDF extension says no workspace folder is open

**Possible symptom**

The extension asks you to open a workspace folder before selecting an ESP-IDF version.

**Fix**

In VS Code, select:

```text
File → Open Folder
```

Open your project directory or workspace folder, then run:

```text
ESP-IDF: Select Current ESP-IDF Version
```

### Issue 3: No ESP-IDF installation appears in the version selector

**Possible causes**

- EIM did not finish installing ESP-IDF.
- The extension cannot locate the EIM installation registry.
- No workspace folder is open.
- The installation metadata points to invalid paths.

**Checks**

1. Confirm that the EIM installation completed.
2. Open a project folder in VS Code.
3. Run **ESP-IDF: Select Current ESP-IDF Version** again.
4. Check whether the EIM installation registry exists:

   ```bash
   ls -l ~/.espressif/tools/eim_idf.json
   ```

5. If the file exists, check that the paths recorded in it point to existing locations.

Do not manually edit the registry unless you understand its format and have a backup.

### Issue 2: ESP-IDF Doctor reports a configuration problem

**Checks**

1. Open the intended ESP-IDF project folder.
2. Run **ESP-IDF: Select Current ESP-IDF Version**.
3. Select the intended installed version.
4. Open the ESP-IDF Terminal.
5. Check the version:

   ```bash
   idf.py --version
   ```

6. Run **ESP-IDF: Doctor Command** again.

If the issue persists, review the paths and Python environment reported by Doctor.

### Issue 3: `idf.py: command not found`

**Possible cause**

The current terminal does not have the ESP-IDF environment activated.

**Fix**

Open the ESP-IDF Terminal provided by the VS Code extension.

For the tested ESP-IDF v6.1.1 installation, the environment can also be activated manually:

```bash
. "$HOME/.espressif/tools/activate_idf_v6.1.1.sh"
```

Then verify:

```bash
idf.py --version
```

Use the activation script corresponding to the ESP-IDF version installed on your system.

### Issue 2: Permission denied when accessing a serial device

**Possible cause**

Your user account does not have permission to access the serial device.

**Fix**

Add your user to the `dialout` group:

```bash
sudo usermod -a -G dialout $USER
```

Log out and log back in, then check:

```bash
groups
```

Reconnect the board and retry the flash operation.

### Issue 3: Serial port is not detected

**Checks**

1. Confirm that the USB cable supports data, not only charging.
2. Try another USB port or cable.
3. Reconnect the development board.
4. List available serial devices:

   ```bash
   ls /dev/ttyACM* /dev/ttyUSB* 2>/dev/null
   ```

5. Check recent kernel messages after connecting the board:

   ```bash
   dmesg | tail -n 30
   ```

6. Confirm that you are using the correct USB connector on the board.

The serial device name can vary between boards and USB interfaces.

### Issue 2: Flash operation fails

**Checks**

- Confirm that the selected serial port belongs to the connected board.
- Confirm that the selected ESP-IDF target matches the actual chip.
- Check the USB cable and connection.
- Close any other application that may be using the serial port.
- Follow the board manufacturer's instructions for entering download/bootloader mode if automatic reset does not work.

### Issue 3: Build succeeds, but the onboard LED does not blink

**Possible causes**

- The example is configured for the wrong LED type.
- The GPIO number does not match the board.
- The board uses an addressable RGB LED rather than a conventional GPIO LED.
- The wrong target chip was selected.

For the tested ESP32-C6-DevKitC-1, reopen:

```bash
idf.py menuconfig
```

Verify these settings:

| Setting | Expected value |
|---|---|
| Blink LED type | LED strip |
| LED strip backend | RMT |
| Blink GPIO | 8 |
| Blink period | 1000 ms |

Save, build, and flash again.

### Issue 2: Multiple ESP-IDF versions are installed

Use the VS Code Command Palette:

```text
ESP-IDF: Select Current ESP-IDF Version
```

Choose the version required by the current project. The selected setup is associated with the current workspace.

Avoid mixing environment variables from one ESP-IDF installation with another. If you previously configured `IDF_PATH`, `IDF_TOOLS_PATH`, or `IDF_PYTHON_ENV_PATH` manually, review those settings before switching to an EIM-managed setup.

---

## 13. Useful commands

### Ubuntu prerequisites

```bash
sudo apt update

sudo apt install -y \
    git wget flex bison gperf \
    python3 python3-pip python3-venv \
    cmake ninja-build ccache \
    libffi-dev libssl-dev dfu-util libusb-1.0-0
```

### Serial permissions

```bash
sudo usermod -a -G dialout $USER
groups
```

### Activate the tested ESP-IDF v6.1.1 environment

```bash
. "$HOME/.espressif/tools/activate_idf_v6.1.1.sh"
```

### Verify ESP-IDF

```bash
idf.py --version
```

### Configure, build, flash, and monitor

```bash
idf.py set-target esp32c6
idf.py menuconfig
idf.py build
idf.py -p /dev/ttyACM0 flash
idf.py -p /dev/ttyACM0 monitor
```

Build, flash, and monitor in one command:

```bash
idf.py -p /dev/ttyACM0 flash monitor
```

Exit the monitor using `Ctrl + ]`.

---

## 14. Official references

- [ESP-IDF Programming Guide — Installation on Linux](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/get-started/linux-setup.html)
- [ESP-IDF Installation Manager — Documentation](https://docs.espressif.com/projects/idf-im-ui/en/latest/)
- [ESP-IDF VS Code Extension — Installation](https://docs.espressif.com/projects/vscode-esp-idf-extension/en/latest/installation.html)
- [ESP-IDF VS Code Extension — GitHub repository](https://github.com/espressif/vscode-esp-idf-extension)
- [Visual Studio Code — Install on Linux](https://code.visualstudio.com/docs/setup/linux)
- [Visual Studio Code — Download](https://code.visualstudio.com/download)

---

## License

This guide is distributed under the [MIT License](LICENSE).

---

**Happy building with ESP-IDF!**
