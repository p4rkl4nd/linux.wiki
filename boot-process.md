# Computer Boot Process: From Power-On to Kernel Handoff

The boot process is a complex sequence that transforms a computer from powered-off hardware into a functioning system. Here's an overview of what happens before control is handed to the operating system kernel:

## 1. Power-On (Power Supply Initialization)
- When you press the power button, the power supply performs internal checks
- Stable power is delivered to all components
- A Power Good signal is sent to the motherboard

## 2. CPU Initialization
- The CPU resets its internal state and registers
- The processor begins executing instructions from a predetermined memory address
- On x86 systems, this address points to the BIOS/UEFI firmware in ROM

## 3. POST (Power-On Self Test)
- Basic hardware tests verify critical components are functioning
- Memory, CPU, and essential devices are checked
- Beep codes or error messages indicate hardware failures
- If successful, the boot process continues

## 4. BIOS/UEFI Execution
- **Legacy BIOS** (Basic Input/Output System):
  - Loads into memory from ROM/flash storage
  - Initializes and tests system hardware
  - Provides basic I/O routines

- **UEFI** (Unified Extensible Firmware Interface - modern replacement for BIOS):
  - More sophisticated interface with graphical capabilities
  - Runs in protected mode with access to all system memory
  - Supports modern features like Secure Boot

## 5. Device Initialization
- Firmware identifies and initializes devices attached to the system
- Configures hardware according to settings in CMOS/NVRAM
- Builds device trees and tables for the operating system

## 6. Boot Device Selection
- Firmware checks the boot sequence (configured in BIOS/UEFI settings)
- Attempts to locate bootable media (hard drive, SSD, USB drive, network, etc.)
- Reads the first sector of the selected boot device (MBR or GPT)

## 7. Boot Loader Stage 1
- **MBR** (Master Boot Record) systems:
  - First 512 bytes of the boot device are loaded
  - This primary bootloader has minimal functionality due to size constraints
  - Its only job is to locate and load the secondary bootloader

- **GPT** (GUID Partition Table) with UEFI:
  - UEFI firmware directly reads the EFI System Partition (ESP)
  - Locates EFI boot files (.efi files)

## 8. Boot Loader Stage 2
- More complex boot loader loads (GRUB, LILO, Windows Boot Manager, etc.)
- Presents boot menu if multiple operating systems are installed
- Loads necessary drivers for accessing the filesystem
- Locates and prepares to load the kernel

## 9. Kernel Loading Preparation
- Boot loader loads the kernel image into memory
- Prepares initial ramdisk (initrd/initramfs) if needed
- Sets up kernel parameters and command line arguments
- Gathers system information to pass to the kernel

## 10. Handoff to Kernel
- Boot loader transfers control to the operating system kernel
- The kernel initializes and begins the process of bringing up the rest of the operating system
- System transitions from firmware control to operating system control

At this point, the pre-boot process is complete, and the operating system kernel takes over system initialization.
