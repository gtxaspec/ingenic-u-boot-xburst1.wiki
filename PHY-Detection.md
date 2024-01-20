If an invalid PHY, either via registers OR PHY speed, is detected, as on some SoC + board combinations, we should detect this and not initialize the network.

Invalid:
```
Net:   ====>phy 0:0x0-0x0 found
SPEED:0, DUPLEX:0
Jz4775-9161
```