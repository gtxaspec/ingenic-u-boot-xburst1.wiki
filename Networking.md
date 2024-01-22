## USB Ethernet

### Setting Up Your ASIX-Based Ethernet Adapter

To configure your ASIX-based Ethernet adapter for network operations in U-Boot, follow these steps:

#### 1. Initialize the Ethernet Adapter:
   - Connect the Ethernet adapter to your device.
   - Issue the following command in the console to start the USB subsystem:
     ```
     usb start
     ```

#### 2. Configure Network Settings:
   - Once the adapter is initialized, set up your network configuration with the following commands:
     - Set your device's IP address:
       ```
       setenv ipaddr 192.168.1.169
       ```
     - Set the gateway IP address (usually your router's IP):
       ```
       setenv gatewayip 192.168.1.1
       ```
     - Set the server IP address (if required):
       ```
       setenv serverip 192.168.1.1
       ```
   - You may also use the `dhcp` command as an alternative to manual address configuration.  See the [DHCP](https://github.com/gtxaspec/u-boot-ingenic/wiki/Networking#dhcp-configuration-for-network-boot) section of the wiki for further information.

#### 3. Test the Network Connection:
   - Use the `ping` command to verify connectivity to the gateway:
     ```
     ping ${gatewayip}
     ```
   - If the ping command returns a response, your network configuration is successful, and network operations should now be available.

#### Troubleshooting:
If you encounter any issues during setup, ensure that all connections are secure and that the IP addresses used are correct for your network. 

---

## Wired Ethernet

Wired Ethernet support is available on devices equipped with a wired PHY (Physical Layer) and a transceiver to facilitate Ethernet connectivity. Upon installation, a random MAC (Media Access Control) address is generated and assigned to the `ethaddr` environment variable. This variable can be modified if necessary.

To change the MAC address, use the following U-Boot command:

```plaintext
setenv ethaddr <NewMACAddress>
```

Replace `<NewMACAddress>` with your desired MAC address value. After setting the new MAC address, ensure to save the changes to the environment variables by executing:

```plaintext
saveenv
```

This action commits the new `ethaddr` value to persistent storage, ensuring it is retained across system reboots.

---

## PHY Detection

If an invalid PHY, either via registers OR PHY speed, is detected, as on some SoC + board combinations, we should detect this and not initialize the network.

Invalid:
```
Net:   ====>phy 0:0x0-0x0 found
SPEED:0, DUPLEX:0
Jz4775-9161
```

ref https://github.com/gtxaspec/u-boot-ingenic/commit/3ad39e7d6276849908aa460391d0d0e36e9fd3eb

---

## DHCP Configuration for Network Boot

This section explains how to configure and use DHCP for network booting in environments where the wired Ethernet adapter is utilized. Before proceeding, ensure that your wired Ethernet adapter has been correctly initialized.

#### Using DHCP Command

The DHCP command facilitates the automatic acquisition of an IP address and boot parameters from a DHCP server. This is particularly useful for network boot scenarios.

**Syntax:**
```
dhcp [loadAddress] [[hostIPaddr:]bootfilename]
```

- `loadAddress`: The memory address where the boot file will be loaded.
- `hostIPaddr`: Optional. The IP address of the DHCP server. If omitted, the DHCP server discovery is performed.
- `bootfilename`: The name of the boot file to be loaded.

**Example:**
```
dhcp 0x80600000 192.168.1.1:test.bin
```
In this example, `dhcp` requests the file `test.bin` from the DHCP server at `192.168.1.1` to be loaded into memory at address `0x80600000`.

#### Steps to Use DHCP:
1. **Initialize Ethernet Adapter**: Before issuing the DHCP command, ensure your device's Ethernet adapter is initialized and operational.
2. **Issue DHCP Command**: Use the `dhcp` command with the desired parameters to initiate the DHCP request and load the specified boot file.
   
#### Note:
- Ensure that the DHCP server is configured to serve the file specified in the command.
- The success of this operation depends on proper network configuration and the availability of a DHCP server configured to assign IP addresses and serve boot files.

---

### Disabling Wired Ethernet

If your device does not feature onboard wired ethernet, or if you wish to speed up the boot process, you may find it beneficial to disable wired ethernet detection and intialization during boot.

To **disable** wired ethernet support, execute the following command in U-Boot:

```plaintext
setenv eth_disable true
```

Conversely, to **re-enable** wired ethernet support, use:

```plaintext
setenv eth_disable false
```

### Saving Environment Variables

After setting the `eth_disable` environment variable, do not forget to save your changes to ensure they persist across reboots. Use the `saveenv` command to save the U-Boot environment variables to non-volatile storage:

```plaintext
saveenv
```

This step is crucial for maintaining your desired boot configuration between device restarts.

Setting `eth_disable` to `true` prevents U-Boot from executing wired ethernet related operations, potentially reducing the overall boot time for devices without wired ethernet support or where such support is unnecessary.