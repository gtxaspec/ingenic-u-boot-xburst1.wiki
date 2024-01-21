#### USB Ethernet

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

#### 3. Test the Network Connection:
   - Use the `ping` command to verify connectivity to the gateway:
     ```
     ping ${gatewayip}
     ```
   - If the ping command returns a response, your network configuration is successful, and network operations should now be available.

#### Troubleshooting:
If you encounter any issues during setup, ensure that all connections are secure and that the IP addresses used are correct for your network. 

