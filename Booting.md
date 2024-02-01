## Booting from an Alternative Kernel on SD Card

This guide provides step-by-step instructions on how to boot your device from an alternative kernel stored on an SD card, allowing for flexibility in testing, development, and normal use.

### Preparing Your SD Card

1. **Locate the kernel, or `uImage` File**: This is your alternative kernel file, which needs to be named specifically according to the SoC (System on Chip) version of your device.
2. **Naming Convention**: Name your kernel file as follows, replacing "SOC" with your chip's version (e.g., `t31` or `t20`):
   - `factory_SOC_0P3N1PC_kernel`
   - `factory_SOC_ZMC6tiIDQN`

   Examples:
   - For T31 chip: `factory_t31_0P3N1PC_kernel`
   - For T20 chip: `factory_t20_ZMC6tiIDQN_kernel`

### Booting Process

- Insert the SD card into your device. The bootloader will search for the specially named kernel file on the SD card.
- If found, the bootloader will prioritize this kernel over the one in the onboard flash memory, enabling your device to boot from the SD card.

### Interrupting the Boot Process

- During boot, you can interrupt the loading of the kernel image by pressing `Ctrl-C` in the serial shell. This action provides a safety mechanism to cancel the kernel loading process if necessary.  It will then load the standard kernel from the onboard flash memory.

By following these instructions, you can successfully boot your device from an alternative kernel stored on an SD card, offering a versatile approach to device configuration, testing, and use.