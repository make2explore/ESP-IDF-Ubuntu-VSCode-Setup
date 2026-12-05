# ESP-IDF on Ubuntu: Complete Installation & Setup Guide

A step-by-step guide to installing **Visual Studio Code**, setting up
**Espressif's ESP-IDF Installation Manager (EIM)**, configuring the
**ESP-IDF VS Code extension**, and building/flashing your first ESP-IDF
application.

> **Tested setup:** Ubuntu 24.04 LTS · ESP-IDF v6.1.1 · EIM v0.23.2 · VS
> Code v1.149.0 · ESP-IDF VS Code extension v2.3.0\
> **Test board:** ESP32-C6-DevKitC-1\
> **Last updated:** 5 December 2026

This guide follows the newer EIM-based installation workflow. For
ESP-IDF v6.0 and newer, Espressif recommends using EIM on Linux rather
than the older manual Git-based installation workflow.

------------------------------------------------------------------------

## Table of contents

-   [1. Introduction](#1-introduction)
-   [2. System requirements](#2-system-requirements)
-   [3. Install prerequisite packages](#3-install-prerequisite-packages)
-   [4. Install Visual Studio Code](#4-install-visual-studio-code)
-   [5. Install the ESP-IDF VS Code
    extension](#5-install-the-esp-idf-vs-code-extension)
-   [6. Install ESP-IDF using EIM](#6-install-esp-idf-using-eim)
-   [7. Configure the ESP-IDF
    extension](#7-configure-the-esp-idf-extension)
-   [8. Verify the installation](#8-verify-the-installation)
-   [9. Create and build the Blink
    example](#9-create-and-build-the-blink-example)
-   [10. Flash the firmware](#10-flash-the-firmware)
-   [11. Serial monitor](#11-serial-monitor)
-   [12. Troubleshooting and common
    issues](#12-troubleshooting-and-common-issues)
-   [13. Useful commands](#13-useful-commands)
-   [14. References](#14-references)

------------------------------------------------------------------------

## 1. Introduction

ESP-IDF (Espressif IoT Development Framework) is Espressif's official
development framework for ESP32-series microcontrollers. It provides the
toolchain, build system, libraries, configuration tools, and debugging
utilities required to develop firmware for supported ESP chips.

The recommended Linux installation workflow for current ESP-IDF releases
uses the **ESP-IDF Installation Manager (EIM)**. EIM manages ESP-IDF
versions and the associated tools and Python environments.

In this guide, we will:

1.  Install the required Ubuntu packages.
2.  Install the official VS Code `.deb` package.
3.  Install Espressif's ESP-IDF extension.
4.  Launch EIM from VS Code and install ESP-IDF.
5.  Select the installed ESP-IDF version for the workspace.
6.  Run the extension's Doctor diagnostic.
7.  Create, build, flash, and monitor the `get-started/blink` example.

### Installation workflow

``` text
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
Launch ESP-IDF Installation Manager (EIM)
       |
       v
Install ESP-IDF + tools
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

------------------------------------------------------------------------

## 2. System requirements

This tutorial was prepared and tested using the following environment:

  Component                      Tested configuration
  ------------------------------ ----------------------
  Operating system               Ubuntu 24.04 LTS
  Development environment        Visual Studio Code
  VS Code version                1.149.0
  ESP-IDF VS Code extension      2.3.0
  ESP-IDF Installation Manager   0.23.2
  ESP-IDF version                6.1.1
  Example target                 ESP32-C6
  Development board              ESP32-C6-DevKitC-1

The commands in this guide are intended for Ubuntu and other compatible
Debian-based distributions. Package names and installation procedures
may differ on other Linux distributions.

------------------------------------------------------------------------

## 3. Install prerequisite packages

Open a terminal and update the package index:

``` bash
sudo apt update
```

Install the common development dependencies and utilities:

``` bash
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

These packages provide common build utilities, Python support, USB
utilities, and libraries used by embedded development tools.

### 3.1 Configure serial-port permissions

On Ubuntu, access to USB serial devices is commonly controlled by the
`dialout` group.

Add your current user to this group:

``` bash
sudo usermod -a -G dialout $USER
```

**Important:** Log out of your Ubuntu session and log back in (or
reboot) for the new group membership to take effect.

After logging back in, check your group membership:

``` bash
groups
```

Confirm that `dialout` appears in the output.

> **Note:** The EIM APT installation method can install EIM without
> manually installing the prerequisite list above. The commands are
> included here as a useful baseline for the development environment.

------------------------------------------------------------------------

## 4. Install Visual Studio Code

Download the official **Visual Studio Code `.deb` package for
Debian/Ubuntu**:

https://code.visualstudio.com/download

Choose the package matching your system architecture. For a typical
64-bit Ubuntu PC, download the Debian/Ubuntu `.deb` package.

Open a terminal and navigate to the Downloads directory:

``` bash
cd ~/Downloads
```

Install the downloaded package:

``` bash
sudo apt install ./code_*.deb
```

APT resolves and installs the required package dependencies.

Launch Visual Studio Code from the applications menu, or run:

``` bash
code
```

### Why use the official `.deb` package?

The official `.deb` package integrates with Ubuntu's package-management
system. During installation, it can configure Microsoft's APT repository
and signing key so that VS Code can receive updates through the package
manager.

**Installation note:** This guide uses the official `.deb` package
rather than the Snap build. The Snap sandbox can interfere with
launching EIM on some systems; see the troubleshooting section.

------------------------------------------------------------------------

## 5. Install the ESP-IDF VS Code extension

1.  Open Visual Studio Code.
2.  Open the Extensions view using `Ctrl + Shift + X`.
3.  Search for **ESP-IDF**.
4.  Install **ESP-IDF**, published by **Espressif Systems**.

You can also open the extension directly from the Visual Studio Code
Marketplace:

https://marketplace.visualstudio.com/items?itemName=espressif.esp-idf-extension

After installation, open the Command Palette:

``` text
Ctrl + Shift + P
```

Search for and run:

``` text
ESP-IDF: Open ESP-IDF Installation Manager
```

This command launches the ESP-IDF Installation Manager workflow.

------------------------------------------------------------------------

## 6. Install ESP-IDF using EIM

The **ESP-IDF Installation Manager (EIM)** installs and manages ESP-IDF
versions and their required tools.

### 6.1 Install EIM on Ubuntu (optional standalone route)

When EIM is launched through the VS Code extension, the extension can
download and start the manager for you. If you prefer to install EIM
separately using Ubuntu's APT package manager, use Espressif's official
repository.

Install the repository signing key:

``` bash
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://dl.espressif.com/dl/eim/eim.gpg \
    -o /etc/apt/keyrings/eim.gpg
sudo chmod 0644 /etc/apt/keyrings/eim.gpg
```

Add the Espressif APT source:

``` bash
sudo curl -fsSL https://dl.espressif.com/dl/eim/eim.sources \
    -o /etc/apt/sources.list.d/espressif.sources
```

Update package information:

``` bash
sudo apt update
```

Install the graphical interface and CLI:

``` bash
sudo apt install eim
```

Or install only the command-line version:

``` bash
sudo apt install eim-cli
```

> **Which package should you choose?** Install `eim` for the graphical
> manager and CLI. Install `eim-cli` if you only need terminal-based
> installation.

### 6.2 Launch EIM from VS Code

If you have not installed EIM separately, return to VS Code and run:

``` text
ESP-IDF: Open ESP-IDF Installation Manager
```

Wait for the manager to download and launch.

### 6.3 Choose the installation method

In EIM:

1.  Select **New Installation**.
2.  Choose **Easy Installation**.
3.  Select the ESP-IDF version you want to install.
4.  Continue through the installation prompts.
5.  Allow EIM to download and install the framework, tools, and Python
    environment.

For this tested setup, the selected version was:

``` text
ESP-IDF v6.1.1
```

The installation completed under:

``` text
/home/<username>/.espressif/
```

The paths observed on the test machine were:

``` text
ESP-IDF:
~/.espressif/v6.1.1/esp-idf

ESP-IDF tools:
~/.espressif/tools
```

The exact installation path can differ depending on the user account and
the choices made in EIM.

### 6.4 EIM command-line alternative

If the graphical interface is unavailable, EIM also provides an
interactive terminal wizard.

For an APT installation:

``` bash
eim wizard
```

If EIM was installed using the VS Code extension's bundled/downloaded
GUI location, the executable may be available here:

``` bash
~/.espressif/eim_gui/eim
```

Launch its wizard with:

``` bash
~/.espressif/eim_gui/eim wizard
```

Complete the prompts to install ESP-IDF and the required tools.

------------------------------------------------------------------------

## 7. Configure the ESP-IDF extension

Once EIM has completed the installation, configure VS Code to use the
installed ESP-IDF version.

### 7.1 Open an ESP-IDF project workspace

Before selecting the ESP-IDF version, open a project folder in VS Code.

For example, create a workspace directory:

``` bash
mkdir -p ~/esp/projects
```

In VS Code, use **File → Open Folder** and open:

``` text
~/esp/projects
```

Opening a workspace is important because the extension stores the
selected ESP-IDF setup in the workspace context.

### 7.2 Select the installed ESP-IDF version

Open the Command Palette:

``` text
Ctrl + Shift + P
```

Run:

``` text
ESP-IDF: Select Current ESP-IDF Version
```

The extension should detect the ESP-IDF installations registered by EIM.

Select the version you installed, for example:

``` text
ESP-IDF v6.1.1
```

The extension will configure the environment for the current workspace.

### 7.3 Run the ESP-IDF Doctor diagnostic

Open the Command Palette and run:

``` text
ESP-IDF: Doctor Command
```

The diagnostic checks the ESP-IDF extension configuration and related
tool paths.

On the tested system, the report showed **PASS** for the overall
configuration and detected the ESP-IDF path, tools path, Python
environment, Python/pip, CMake, and Ninja.

### 7.4 Activate ESP-IDF in the integrated terminal

The ESP-IDF extension provides an **ESP-IDF Terminal** with the selected
environment configured.

On the tested machine, the environment could also be activated
explicitly with:

``` bash
. "$HOME/.espressif/tools/activate_idf_v6.1.1.sh"
```

Check the installed version:

``` bash
idf.py --version
```

Expected output for this tutorial's tested setup:

``` text
ESP-IDF v6.1.1
```

> **Important:** The activation script name contains the ESP-IDF
> version. If you install a different version, use the activation script
> generated for that version. Prefer the ESP-IDF Terminal opened by the
> VS Code extension when working inside VS Code.

------------------------------------------------------------------------

## 8. Verify the installation

At this stage, the following should be true:

-   VS Code opens normally.
-   The Espressif ESP-IDF extension is installed.
-   EIM has installed an ESP-IDF version and its tools.
-   **ESP-IDF: Select Current ESP-IDF Version** lists the installation.
-   **ESP-IDF: Doctor Command** reports a successful configuration.
-   `idf.py --version` reports the expected ESP-IDF version in an
    ESP-IDF-enabled terminal.

If any of these checks fail, consult [Troubleshooting and common
issues](#12-troubleshooting-and-common-issues) before proceeding.

------------------------------------------------------------------------

## 9. Create and build the Blink example

Let's verify the toolchain with Espressif's `get-started/blink` example.

### 9.1 Create the example project

1.  Open the Command Palette (`Ctrl + Shift + P`).

2.  Run:

    ``` text
    ESP-IDF: Show Examples Projects
    ```

3.  Browse to:

    ``` text
    get-started → blink
    ```

4.  Create the example project in your workspace.

5.  Open the created project folder in VS Code.

### 9.2 Select the target chip

Set the target chip to match your hardware.

For the ESP32-C6-DevKitC-1 used in this tutorial:

``` text
esp32c6
```

Use the ESP-IDF extension's target selection command or the
corresponding target control in the VS Code status bar.

For a terminal-based project, the equivalent command is:

``` bash
idf.py set-target esp32c6
```

> **Important:** Select the target that matches your actual ESP32 board.
> Do not use `esp32c6` for an ESP32, ESP32-S3, ESP32-C3, or another
> chip.

### 9.3 Configure the onboard RGB LED

The ESP32-C6-DevKitC-1 used for this test has an addressable RGB LED.
The example must be configured for an LED strip rather than a
conventional single GPIO LED.

Open the project configuration menu:

``` bash
idf.py menuconfig
```

Navigate to:

``` text
Example Configuration
    └── Blink LED type (LED strip)
```

Use these settings:

  Setting                        Value
  ------------------------------ ---------------
  Blink LED type                 LED strip
  LED strip backend peripheral   RMT (default)
  Blink GPIO number              8
  Blink period                   1000 ms

Save the configuration and exit `menuconfig`.

These are the settings verified for the ESP32-C6-DevKitC-1 test board.
Other boards may use a different LED type, GPIO, or configuration.

### 9.4 Build the project

Run:

``` bash
idf.py build
```

Alternatively, use the **Build** action in the ESP-IDF VS Code
interface.

A successful build should complete without errors and produce the
application binary.

------------------------------------------------------------------------

## 10. Flash the firmware

Connect the development board to your Ubuntu computer using a suitable
USB cable.

### 10.1 Identify the serial device

On Linux, the board may appear as a device such as:

``` text
/dev/ttyUSB0
```

or:

``` text
/dev/ttyACM0
```

The test ESP32-C6-DevKitC-1 appeared as:

``` text
/dev/ttyACM0
```

The exact device name depends on the board's USB interface and the host
system.

You can inspect connected serial devices with:

``` bash
ls /dev/ttyACM* /dev/ttyUSB* 2>/dev/null
```

### 10.2 Select the connection and flashing option

In the ESP-IDF VS Code interface:

1.  Select the detected serial port.
2.  Start the Flash operation.
3.  If prompted for the flashing method, select the option appropriate
    for the connected interface and bootloader workflow.

For the tested ESP32-C6 setup, the following combination worked:

  Item                       Selection
  -------------------------- ----------------
  Physical board connector   ESP32-C6 USB
  Linux device               `/dev/ttyACM0`
  ESP-IDF flashing option    UART

The flash operation completed successfully and the onboard RGB LED
started blinking.

**UART vs. USB connector:** In this tested workflow, selecting **UART**
in the ESP-IDF flashing options was successful even though the physical
connector used was labelled **ESP32-C6 USB**. The connector/interface
used by the board and the flashing transport option shown in the
extension are separate selections. Do not assume that choosing UART
means you must use a separate USB-to-UART connector.

JTAG is generally used for hardware debugging. It is not necessary for
this basic serial-bootloader flash workflow.

### 10.3 Flash from the terminal

The equivalent terminal command is:

``` bash
idf.py -p /dev/ttyACM0 flash
```

Replace `/dev/ttyACM0` with the serial device detected on your computer.

------------------------------------------------------------------------

## 11. Serial monitor

After flashing, open the serial monitor to view application logs.

From the ESP-IDF terminal:

``` bash
idf.py -p /dev/ttyACM0 monitor
```

You can also build, flash, and start the monitor in one command:

``` bash
idf.py -p /dev/ttyACM0 flash monitor
```

To exit the ESP-IDF serial monitor, press:

``` text
Ctrl + ]
```

------------------------------------------------------------------------

## 12. Troubleshooting and common issues

The following issues cover problems encountered during setup and common
configuration checks for this workflow. Some fixes are
environment-specific; apply them only when the described symptom matches
your system.

### Issue 1: EIM does not launch from VS Code

**Possible symptom**

-   The EIM window does not appear.
-   The extension reports that the installer could not be launched.
-   The launch fails when VS Code is installed through Snap.
-   A process exits with code `127`.

**Cause**

On some Ubuntu installations, the Snap sandbox can interfere with EIM's
ability to launch external processes and libraries.

**Recommended fix: use the official VS Code `.deb` package**

If you installed VS Code using Snap and are comfortable replacing that
installation:

``` bash
sudo snap remove code
```

Then install the official `.deb` package downloaded from:

https://code.visualstudio.com/download

From the Downloads directory:

``` bash
cd ~/Downloads
sudo apt install ./code_*.deb
```

Reopen VS Code and try:

``` text
ESP-IDF: Open ESP-IDF Installation Manager
```

**Alternative workaround**

If you want to keep the Snap installation, try launching EIM manually
from a normal Ubuntu terminal, outside the VS Code sandbox:

``` bash
~/.espressif/eim_gui/eim
```

Then return to VS Code and run:

``` text
ESP-IDF: Select Current ESP-IDF Version
```

This workaround depends on EIM already being present at that path.

### Issue 2: EIM opens as a blank, white, or black window

**Possible symptom**

EIM starts, but its graphical interface is blank or does not render
correctly.

**Possible cause**

On some Ubuntu systems using Wayland, the WebKitGTK renderer may have
problems allocating a graphics buffer.

**Workaround**

Launch EIM with the DMA-BUF renderer disabled:

``` bash
WEBKIT_DISABLE_DMABUF_RENDERER=1 ~/.espressif/eim_gui/eim
```

If EIM was installed globally through APT, try:

``` bash
WEBKIT_DISABLE_DMABUF_RENDERER=1 eim
```

This is a workaround for the affected graphical-rendering issue; it is
not required on every Ubuntu installation.

### Issue 3: Missing WebKitGTK library when launching EIM

**Possible symptom**

EIM fails to launch and reports a missing WebKitGTK-related shared
library.

**Fix used during setup**

Install the WebKitGTK 4.1 runtime package:

``` bash
sudo apt update
sudo apt install -y libwebkit2gtk-4.1-0
```

Then retry launching EIM.

> This package was installed as part of troubleshooting the EIM GUI on
> the tested Ubuntu environment. If your system reports a different
> missing library, investigate the exact missing dependency rather than
> installing unrelated packages.

### Issue 4: ESP-IDF extension says no workspace folder is open

**Possible symptom**

The extension asks you to open a workspace folder before selecting an
ESP-IDF version.

**Fix**

Open your ESP-IDF project directory or a workspace folder:

``` text
VS Code → File → Open Folder
```

For example:

``` text
~/esp/projects
```

Then run:

``` text
ESP-IDF: Select Current ESP-IDF Version
```

### Issue 5: No ESP-IDF installation appears in "Select Current ESP-IDF Version"

**Possible causes**

-   EIM did not finish installing ESP-IDF.
-   The extension cannot locate EIM's installation registry.
-   The workspace was not opened.
-   The EIM installation metadata is missing or points to invalid paths.

**Checks and fixes**

1.  Confirm that EIM completed the ESP-IDF installation.

2.  Open a project folder in VS Code.

3.  Run **ESP-IDF: Select Current ESP-IDF Version** again.

4.  If the installation still does not appear, check whether EIM's
    installation registry exists:

    ``` bash
    ls -l ~/.espressif/tools/eim_idf.json
    ```

5.  If the file exists but the extension does not detect the
    installation, inspect the paths recorded in it and confirm that they
    exist.

6.  If the registry is stored somewhere else, configure the extension
    setting `idf.eimIdfJsonPath` to point to the correct file.

Do not manually edit the registry unless you understand its format and
have a backup.

### Issue 6: ESP-IDF Doctor reports a configuration problem

**Fix and diagnostic sequence**

1.  Open the correct ESP-IDF project folder.

2.  Run **ESP-IDF: Select Current ESP-IDF Version**.

3.  Select the intended installed version.

4.  Open the **ESP-IDF Terminal**.

5.  Run:

    ``` bash
    idf.py --version
    ```

6.  Run **ESP-IDF: Doctor Command** again.

If the issue persists, review the paths and Python environment reported
by Doctor. Do not assume that a successful VS Code launch means the
toolchain is configured correctly.

### Issue 7: `idf.py: command not found`

**Possible cause**

The current terminal does not have the ESP-IDF environment activated.

**Fix**

Open the ESP-IDF Terminal provided by the VS Code extension.

For the tested ESP-IDF v6.1.1 installation, the environment can be
activated manually:

``` bash
. "$HOME/.espressif/tools/activate_idf_v6.1.1.sh"
```

Then verify:

``` bash
idf.py --version
```

Use the activation script corresponding to the ESP-IDF version installed
on your system.

### Issue 8: Permission denied when accessing `/dev/ttyACM0` or `/dev/ttyUSB0`

**Possible cause**

Your user account does not have permission to access the serial device.

**Fix**

Add your user to the `dialout` group:

``` bash
sudo usermod -a -G dialout $USER
```

Log out and log back in. Then check:

``` bash
groups
```

Reconnect the board and retry the flash operation.

### Issue 9: Serial port is not detected

**Checks**

1.  Confirm that the USB cable supports data, not only charging.

2.  Try another USB port or cable.

3.  Reconnect the development board.

4.  Check the available serial devices:

    ``` bash
    ls /dev/ttyACM* /dev/ttyUSB* 2>/dev/null
    ```

5.  Check recent kernel messages after connecting the board:

    ``` bash
    dmesg | tail -n 30
    ```

6.  Confirm that the correct board USB connector is being used.

The serial device name can vary between boards and USB interfaces.

### Issue 10: Flash operation fails or the board does not enter download mode

**Checks**

-   Confirm that the selected serial port belongs to the connected
    board.
-   Confirm that the selected ESP-IDF target matches the actual chip.
-   Check the USB cable and connection.
-   Close any other application that may be holding the serial port.
-   Follow the board manufacturer's instructions for entering
    download/bootloader mode if automatic reset does not work.

Do not change the flashing interface at random. First confirm the
physical connector, detected serial device, and supported flashing
method for the board.

### Issue 11: Build succeeds, but the onboard LED does not blink

**Possible causes**

-   The example is configured for the wrong LED type.
-   The GPIO number does not match the board.
-   The board uses an addressable RGB LED rather than a conventional
    GPIO LED.
-   The wrong target chip was selected.

**For the tested ESP32-C6-DevKitC-1**

Open:

``` bash
idf.py menuconfig
```

Verify:

  Setting             Expected value
  ------------------- ----------------
  Blink LED type      LED strip
  LED strip backend   RMT
  Blink GPIO          8
  Blink period        1000 ms

Build and flash again after saving the configuration.

These settings are board-specific and should not be copied blindly to
other ESP32 development boards.

### Issue 12: Multiple ESP-IDF versions are installed

Use the VS Code Command Palette:

``` text
ESP-IDF: Select Current ESP-IDF Version
```

Choose the version required by the current project. The selected setup
is associated with the current workspace.

Avoid mixing environment variables from one ESP-IDF installation with
another. If you previously configured `IDF_PATH`, `IDF_TOOLS_PATH`, or
`IDF_PYTHON_ENV_PATH` manually, review those settings before switching
to an EIM-managed setup.

------------------------------------------------------------------------

## 13. Useful commands

### Ubuntu packages and permissions

``` bash
sudo apt update
sudo apt install -y git wget flex bison gperf python3 python3-pip python3-venv cmake ninja-build ccache libffi-dev libssl-dev dfu-util libusb-1.0-0

sudo usermod -a -G dialout $USER

groups
```

### EIM installation using APT

``` bash
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://dl.espressif.com/dl/eim/eim.gpg \
    -o /etc/apt/keyrings/eim.gpg
sudo chmod 0644 /etc/apt/keyrings/eim.gpg

sudo curl -fsSL https://dl.espressif.com/dl/eim/eim.sources \
    -o /etc/apt/sources.list.d/espressif.sources

sudo apt update
sudo apt install eim
```

### EIM CLI wizard

``` bash
eim wizard
```

### Activate the tested ESP-IDF v6.1.1 environment

``` bash
. "$HOME/.espressif/tools/activate_idf_v6.1.1.sh"
```

### Verify ESP-IDF

``` bash
idf.py --version
```

### Configure, build, flash, and monitor

``` bash
idf.py set-target esp32c6
idf.py menuconfig
idf.py build
idf.py -p /dev/ttyACM0 flash
idf.py -p /dev/ttyACM0 monitor
```

Build, flash, and monitor in one command:

``` bash
idf.py -p /dev/ttyACM0 flash monitor
```

Exit the monitor using `Ctrl + ]`.

------------------------------------------------------------------------

## 14. References

Use Espressif's official documentation for the latest installation
instructions and version-specific information.

-   [ESP-IDF Programming Guide --- Installation on
    Linux](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/get-started/linux-setup.html)
-   [ESP-IDF Installation Manager ---
    Documentation](https://docs.espressif.com/projects/idf-im-ui/en/latest/)
-   [ESP-IDF Installation Manager --- APT
    installation](https://docs.espressif.com/projects/idf-im-ui/en/latest/index.html)
-   [ESP-IDF VS Code Extension ---
    Installation](https://docs.espressif.com/projects/vscode-esp-idf-extension/en/latest/installation.html)
-   [ESP-IDF VS Code Extension ---
    GitHub](https://github.com/espressif/vscode-esp-idf-extension)
-   [Visual Studio Code --- Install on
    Linux](https://code.visualstudio.com/docs/setup/linux)
-   [Visual Studio Code ---
    Download](https://code.visualstudio.com/download)

------------------------------------------------------------------------

## License and contributions

You may adapt this guide for your own ESP-IDF setup documentation or
tutorial. If you find an outdated command or a version-specific change,
please verify it against Espressif's official documentation before
applying it.

**Happy building with ESP-IDF!**
