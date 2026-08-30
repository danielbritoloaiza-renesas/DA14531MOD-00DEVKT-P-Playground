# Prox Reporter - DA14531

This repository contains a base project for the BLE application `prox_reporter` running on DA14531/DA14535/DA14585/DA14586 devices using the Renesas DA145xx SDK.

## What is this project about?

`prox_reporter` is a BLE example application that implements a proximity reporting device within the Proximity Profile. It is intended to demonstrate BLE stack usage and DA14531 module configuration for proximity-monitoring and beaconing scenarios.

This project is a starting point for:

- learning BLE application development with DA145xx
- understanding the SDK project structure
- compiling and flashing firmware onto DA14531-based modules
- customizing profile logic and hardware configuration

## Project structure

- `src/` : main application source code
- `src/config/` : system and profile configuration files
- `src/platform/` : peripheral and platform configuration
- `Eclipse/` : Eclipse / e2studio project files
- `e2studio/` : e2studio project files
- `IAR/` : IAR Embedded Workbench project configuration
- `Keil_5/` : Keil µVision project configuration
- `DA14531.code-workspace` : Visual Studio Code workspace for the project

## Requirements

- DA145xx SDK 6.0.x
- Renesas/Dialogs DA14531-compatible toolchain for Eclipse, Keil, or IAR
- J-Link or compatible programmer for firmware flashing
- A configured build environment according to the selected IDE

## How to build

The exact procedure depends on the toolchain being used.

### Eclipse / e2studio
1. Open the project from the `e2studio` folder or workspace.
2. Import the project into the IDE workspace.
3. Build using the project makefile or configuration.

### Keil 5
1. Open `Keil_5/prox_reporter.uvprojx`
2. Build the project
3. Flash the firmware with J-Link

### IAR
1. Open the `.eww` file inside `IAR/`
2. Build the project
3. Load the binary into the target device

## Typical usage

Once built, the firmware can be used to:

- transmit BLE proximity-related data
- test communication with a central device
- validate advertising, service, and profile configuration

## Important files

- `src/user_proxr.c` : main application logic
- `src/user_proxr.h` : application definitions and prototypes
- `src/config/user_config.h` : general user configuration
- `src/config/user_profiles_config.h` : profile configuration
- `src/platform/user_periph_setup.c` : peripheral and GPIO setup

## Note

This repository is intended as an educational and development project to understand how a BLE example works on DA14531 and how to adapt a project from the SDK to a specific application.

---

Developed for training, evaluation, and prototyping with DA14531 / DA145xx.
