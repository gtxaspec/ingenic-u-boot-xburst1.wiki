## Sample Default Environment Settings

```
OpenIPC # printenv
baseaddr=0x80600000
baudrate=115200
bootargs=mem=${osmem} rmem=${rmem} console=${serialport},${baudrate}n8 panic=${panic_timeout} root=/dev/mtdblock3 rootfstype=squashfs init=/init mtdparts=jz_sfc:256k(boot),64k(env),${kern_size}(kernel),${rootfs_size}(rootfs),-(rootfs_data)${update}
bootcmd=sf probe;sq probe;setenv setargs setenv bootargs ${bootargs};run setargs;sf read ${baseaddr} 0x50000 ${kern_len};bootm ${baseaddr};
bootdelay=1
disable_eth=false
disable_sd=true
enable_updates=false
ethact=Jz4775-9161
ethaddr=26:79:53:9c:0e:82
gatewayip=192.168.1.1
gpio_default=62O
gpio_default_ircut=25I 26I 52I 53I 49I 50I
gpio_default_net=61o 48o
gpio_motor_h=52 53 57 51
gpio_motor_v=59 61 62 63
ipaddr=192.168.1.10
loads_echo=1
netmask=255.255.255.0
osmem=40M
panic_timeout=10
restore=n
rmem=24M@0x2800000
sensor=gc2083
serialport=ttyS1
serverip=192.168.1.254
soc=t31
stderr=serial
stdin=serial
stdout=serial
totalmem=64M
```
---

## Saving Environment Variables

After setting or changing any environment variables, do not forget to save your changes to ensure they persist across reboots. Use the `saveenv` command to save the U-Boot environment variables to non-volatile storage:

```plaintext
saveenv
```

This step is crucial for maintaining your desired boot configuration between device restarts.

---

## Environment Variable Import from SD Card and Automatic Boot Script Processing

You can import environment variables from an SD card by placing a file named `uEnv.txt` at the root of the SD card. The `uEnv.txt` file should contain variables and their values in the following format:

```
variable=value
```

Additionally, U-Boot can automatically process a boot script named `boot.scr` if it exists on the SD card. This allows you to define custom boot commands and actions in a script that will be executed during the boot process without manual intervention.

Make sure to insert the SD card with the `uEnv.txt` file and, if needed, a `boot.scr` script to apply custom configurations during boot.  

U-Boot automatically process these files during boot.