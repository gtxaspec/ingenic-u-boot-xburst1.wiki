```
OpenIPC U-Boot SPL 2013.07-g218031e-dirty (Jan 22 2024 - 06:38:48)
Timer init
CLK stop
PLL init
pll_init:366
pll_cfg.pdiv = 10, pll_cfg.h2div = 5, pll_cfg.h0div = 5, pll_cfg.cdiv = 1, pll_cfg.l2div = 2
nf=116 nr = 1 od0 = 1 od1 = 2
cppcr is 07405100
CPM_CPAPCR 0740510d
nf=100 nr = 1 od0 = 1 od1 = 2
cppcr is 06405100
CPM_CPMPCR 0640510d
nf=100 nr = 1 od0 = 1 od1 = 2
cppcr is 06405100
CPM_CPVPCR 0640510d
cppcr 0x9a7b5510
apll_freq 1392000000 
mpll_freq 1200000000 
vpll_freq = 1200000000
ddr sel mpll, cpu sel apll
ddrfreq 600000000
cclk  1392000000
l2clk 696000000
h0clk 240000000
h2clk 240000000
pclk  120000000
CLK init
SDRAM init
sdram init start
DDR clk rate 600000000
SDRAM init ok
board_init_r
image entry point: 0x80100000


OpenIPC U-Boot 2013.07-g218031e-dirty (Jan 22 2024 - 06:38:48)

Platform: ISVP (Ingenic XBurst)
Built profile: T31X
DRAM:  128 MiB
Top of RAM usable for U-Boot at: 84000000
Reserving 686k for U-Boot at: 83f54000
Reserving 32832k for malloc() at: 81f44000
Reserving 32 Bytes for Board Info at: 81f43fe0
Reserving 124 Bytes for Global Data at: 81f43f64
Reserving 256k for boot params() at: 81f03f64
Stack Pointer at: 81f03f48
Now running in RAM - U-Boot at: 83f54000
MMC:   msc: 0
SF:    Vendor: 1c
SF:    Detected EN25QH128A
Net:   HW Ethernet address exists
In:    serial
Out:   serial
Err:   serial
GPIO:  Setting gpio_default
GPIO:  62 set to output high
GPIO:  Setting gpio_default_ircut
GPIO:  25 set to input
GPIO:  26 set to input
GPIO:  52 set to input
GPIO:  53 set to input
GPIO:  49 set to input
GPIO:  50 set to input
Net:   Network disabled
GPIO:  Setting gpio_default_net
GPIO:  61 set to output low
GPIO:  48 set to output low
GPIO:  gpio_user: No GPIO env settings provided
GPIO:  Setting gpio_motor_v
GPIO:  59 set to input
GPIO:  61 set to input
GPIO:  62 set to input
GPIO:  63 set to input
GPIO:  Setting gpio_motor_h
GPIO:  52 set to input
GPIO:  53 set to input
GPIO:  57 set to input
GPIO:  51 set to input
MMC:   SD card disabled
Press Ctrl-c to abort autoboot... 1 1
SF:    Vendor: 1c
SF:    Detected EN25QH128A
SF:    probe command completed in 4 ms
SQ:    SquashFS found at 0x220000
SF:    1900544 bytes @ 0x50000 Read: OK
SF:    read command completed in 612 ms
## Booting kernel from Legacy Image at 80600000 ...
```