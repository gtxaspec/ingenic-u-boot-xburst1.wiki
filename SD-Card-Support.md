## SD Card Support in U-Boot

U-Boot provides functionality for reading from and writing to SD cards. Depending on your device, configuring SD card support may require setting specific GPIO pins, which typically vary by device.

To configure the GPIOs for SD card support, use the `gpio` command within U-Boot's command line interface.

### Disabling SD Card Operations

If your device does not feature an SD card slot, or if you wish to speed up the boot process, you may find it beneficial to disable SD card operations during boot. This includes automatic updates and automatic SD kernel loading, which U-Boot attempts by default.

To **disable** SD card operations, execute the following command in U-Boot:

```plaintext
setenv sd_disable true
```

Upon disabling, you will see a message **"SD card disabled"** indicating that SD card operations will be skipped during boot.

Conversely, to **re-enable** SD card operations, use:

```plaintext
setenv sd_disable false
```

Make sure you save your changes to the environment.  See: [Saving Environment Variables](https://github.com/gtxaspec/u-boot-ingenic/wiki/Environment-Variables#saving-environment-variables)