# SPOILER: You need to build it yourself

# Camgobeg One P1 Pro

<p align="center">
  <strong>LINUXIBILITY.</strong><br/>
  Your phone. Your platform. Your rules.
</p>

<p align="center">
  An experimental Android/Linux developer phone built on the Allwinner A733 platform.
</p>

---

## About

**Camgobeg One P1 Pro** is an experimental developer-phone project based on the **Xunlong Orange Pi Zero 4** single-board computer.

The project aims to combine Android, Linux, open development tools and accessible firmware recovery in a handheld device.

Unlike traditional smartphones, One P1 Pro is designed around user ownership and developer freedom.

We believe that unlocking a bootloader, installing another operating system or experimenting with firmware should not be an unnecessarily difficult experience.

**Your device should belong to you.**

## Hardware Platform

| Component | Specification |
|---|---|
| Base board | Xunlong Orange Pi Zero 4 |
| SoC | Allwinner A733 |
| CPU | ARM Cortex-A76 + Cortex-A55 |
| RAM | 6 GB LPDDR5 |
| GPU | Imagination PowerVR BXM-4-64 |
| NPU | Up to 3 TOPS |
| Primary Android platform | Manufacturer Android 13 BSP |
| Additional OS target | Android 16 and Linux |

Hardware compatibility and peripheral integration are subject to testing on the physical board.

## Project Philosophy

### User Ownership

The user should be able to control the software running on their device.

Our design principles:

- No manufacturer-only bootloader ecosystem.
- No permanent warranty flag triggered solely by bootloader unlocking.
- User-controlled bootloader configuration.
- Support for custom operating systems and kernels.
- Documented firmware recovery procedures.
- No unnecessary restrictions on developer access.

### User-Owned Verified Boot

Verified Boot should protect users without forcing them to trust only the manufacturer's keys.

Planned capabilities:

- User-enrollable AVB public keys.
- Custom ROM verification.
- Clear boot-state warnings.
- User-controlled bootloader locking.
- Recovery options when verification fails.

The final hardware security configuration will be verified on the physical board.

## Bootloader & Firmware

The project uses the Allwinner A733 platform and its manufacturer-provided software development resources.

Planned development areas:

- U-Boot customization.
- Boot-logo and warning-screen customization.
- Bootloader configuration and recovery.
- User-controlled Verified Boot.
- FEL-based firmware recovery.

Some early boot components, including DDR initialization and FBL, may remain proprietary.

## Recovery

An initial TWRP-based recovery image has been built.

The recovery environment is intended to provide:

- Custom Android installation.
- GSI installation workflow.
- System backup and restoration.
- A/B slot management, subject to partition-layout validation.
- Emergency firmware recovery.

Hardware boot testing is pending.

### FEL Recovery

FEL is intended to serve as an additional recovery path.

Planned recovery options:

- USB-based FEL firmware restoration.
- SD-card-based firmware restoration.
- PC-assisted recovery using compatible Allwinner tools.
- Recovery access independent of the normal Android installation.

FEL recovery integration is still under development.

## Developer Hardware Access

One P1 Pro is intended to expose useful development interfaces.

Planned interfaces and controls:

- UART serial console (TX, RX, GND).
- Dedicated FEL access.
- Physical reboot and reset controls.
- Fastboot access where supported.
- Recovery access.
- Accessible firmware restoration.

Electrical specifications and pin assignments will be documented before hardware integration.

## Camgobeg Software Ecosystem

### Camgobeg ROM Store

A planned ROM management application designed to make operating-system installation easier.

Its intended capabilities include:

- Discovering compatible ROMs.
- Checking image compatibility.
- Verifying image integrity.
- Installing supported Android GSIs.
- Integrating with the recovery environment.
- Providing clear installation and rollback information.

### Operating Systems

The project currently investigates:

- Manufacturer Android 13 BSP.
- Android 16 compatibility.
- Android GSI distributions.

 [Base Board: Xunlong Orange Pi Zero 4] [SoC: Allwinner A733] [Secure Boot: TBD] [Freedom: YES]
