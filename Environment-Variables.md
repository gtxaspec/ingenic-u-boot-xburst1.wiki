## Default Environment Settings

```
OpenIPC # printenv
baseaddr=0x80600000
baudrate=115200
bootargs=mem=${osmem} rmem=${rmem} console=${serialport},${baudrate}n8 panic=${panic_timeout} root=/dev/mtdblock3 rootfstype=squashfs init=/init mtdparts=jz_sfc:256k(boot),64k(env),${kern_size}(kernel),${rootfs_size}(rootfs),-(rootfs_data)
bootcmd=sf probe;setenv setargs setenv bootargs ${bootargs};run setargs;sf read ${baseaddr} 0x50000 ${kern_len};bootm ${baseaddr};
bootdelay=1
ethaddr=00:00:23:34:45:66
gatewayip=192.168.1.1
gpio_default=62O
gpio_default_ircut=25o 26o 52o 53o 49o 50o
gpio_default_net=61o 48o
ipaddr=192.168.1.10
loads_echo=1
netmask=255.255.255.0
osmem=64M
panic_timeout=10
restore=n
rmem=64M@0x4000000
serialport=ttyS1
serverip=192.168.1.254
soc=t31
totalmem=128M
```
---

## Saving Environment Variables

After setting or changing any environment variables, do not forget to save your changes to ensure they persist across reboots. Use the `saveenv` command to save the U-Boot environment variables to non-volatile storage:

```plaintext
saveenv
```

This step is crucial for maintaining your desired boot configuration between device restarts.