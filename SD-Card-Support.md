## SD Card Support in U-Boot

U-Boot provides functionality for reading from and writing to SD cards. The configuration for SD card support may require setting specific GPIO pins, which typically vary by device. 

To configure the GPIOs for SD card support, use the `gpio` command within U-Boot's command line interface.

### Disabling SD Card Operations

If your device does not feature an SD card slot, or if you wish to speed up the boot process, it may be beneficial to disable SD card operations during boot. This includes automatic updates and automatic SD kernel loading which U-Boot will attempt by default.

To **disable** SD card operations, execute the following command in U-Boot:

```plaintext
setenv sd_present false
```

Conversely, to **re-enable** SD card operations, use:

```plaintext
setenv sd_present true
```

Setting `sd_present` to `false` prevents U-Boot from executing SD card related operations, potentially reducing the overall boot time for devices without SD card support or where such support is unnecessary.