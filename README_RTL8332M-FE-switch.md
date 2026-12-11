# RTL8332M FE switch

OpenWrt for an 8-port 10/100 switch built on a Realtek **RTL8332M**, the Fast
Ethernet member of the RTL838x family.

| Item | Value |
|---|---|
| SoC | RTL8332M (RTL838x family, MIPS 4KEc 500 MHz) |
| RAM | 128 MiB DDR3 |
| Flash | 16 MiB SPI-NOR |
| Ports | 8 x 10/100 copper: switch ports 15..8 (lan1..lan8, reversed on the front panel), internal FE PHYs at SMI addresses 8..15 |
| CPU port | 28 |
| GPIO expander | RTL8231 at address 0 on the auxiliary MDIO bus (MDC = GPIO 2, MDIO = GPIO 3), hardware controller |
| Reset button | GPIO 14, active low |
| Watchdog | external, toggled on GPIO 1 |
| LEDs | RTL8231 pin 22 = ring, 23 = fault (also the alarm relay), 25 = rm, active low; RJ45 LEDs on RTL8231 pins 0..21 in LED mode |
| Power inputs | RTL8231 pin 27 = pwr1, 28 = pwr2 (switch events BTN_0 / BTN_1, `TYPE=switch`) |
| MAC address | `mac=` in the `sysinfo` partition |

* OpenWrt device: `albrecht_rtl8332m-fe-switch`
* DTS: `target/linux/realtek/dts/rtl8332_albrecht_rtl8332m-fe-switch.dts`

## Kernel support for the RTL833x

The RTL8330/RTL8332 share the RTL8380 family ID. The kernel tells them apart
by the chip ID in `MODEL_NAME_INFO` (`soc_is_rtl833x()` in `mach-rtl-otto.h`).
Their ports 0..23 are Fast Ethernet only, so the internal PHY driver
(`realtek_multiport.c`) and the DSA driver (`otto_mac.c`) offer only 10/100
on those ports, and the cable test is refused there. The board setup also
accepts the `realtek,rtl8330-soc` and `realtek,rtl8332-soc` compatibles.

## External watchdog

The board has an external hardware watchdog on SoC GPIO 1 (GPIO A1). It is
armed from power-on and cannot be switched off. Something must toggle the pin
at least every ~1.3 s, or the board resets. The exact timeout is unknown; that
figure comes from the boot test below. U-Boot toggles the pin all the time
(through its `hw_watchdog_reset()` hook, including while it waits at the
prompt), so U-Boot itself never resets. Once `bootm` starts the image, U-Boot
stops toggling it.

### Symptom

The board resets back into U-Boot with no error message:

1. While rt-loader decompresses the kernel. The last line before the U-Boot
   banner is:

   ```
   Extract image with 5312205 bytes from 0x87a94184 to 0x80100000 ...
   ```

2. After the fix in rt-loader below, about 1.25 s into the Linux boot, after
   the MTD partitions are created:

   ```
   [    1.248016] rtl8231-leds: Failed to locate of_node [id: -2]

   U-Boot 2011.12.(3.6.9.55156) (Jul 29 2024 - 11:38:54)
   ```

### Cause

From `bootm` until Linux's `gpio-wdt` driver starts, nothing toggled GPIO 1:

* rt-loader takes several seconds to unpack the ~17 MB kernel.
* The `gpio-wdt` driver normally starts at `device_initcall` level, after
  the SPI flash, MTD and network drivers. That is well over a second into
  the boot.
* Linux's `CONFIG_GPIO_WATCHDOG_ARCH_INITCALL` alone does not help. The
  Realtek GPIO controller driver also starts at `device_initcall`. An early
  `gpio-wdt` would find no GPIO yet and be deferred, and deferred probes are
  retried only at `late_initcall`, which is even later.

### Fix

Every stage now toggles the pin, so the watchdog is never left without one:
U-Boot → rt-loader → `gpio-wdt` → `procd`.

| Stage | Change |
|---|---|
| rt-loader | New optional device variable `RT_LOADER_WDT_GPIO`, set to `1` for this board in `image/rtl838x.mk`. rt-loader then toggles that SoC GPIO at startup, around the relocation, every 32768 iterations of the LZMA loop (a few ms apart), and right before jumping into the kernel (`board_watchdog_kick()` in `rt-loader/src/board.c`). Unset, it is `-1` and nothing is toggled, so other devices are unaffected. |
| Linux GPIO | `patches-6.18/805-gpio-realtek-otto-register-at-arch_initcall.patch` registers the Realtek GPIO controller driver at `arch_initcall`. The controller is then bound when the device tree's devices are created at `arch_initcall_sync`. |
| Linux watchdog | `CONFIG_GPIO_WATCHDOG_ARCH_INITCALL=y` in `rtl838x/config-6.18`, so `gpio-wdt` probes as soon as its device exists. The watchdog core starts toggling at `subsys_initcall_sync`, about 0.3–0.4 s into the boot. |
| Device tree | `watchdog` node: `linux,wdt-gpio` on `<&gpio0 1>`, `hw_algo = "toggle"`, `always-running`, `hw_margin_ms = <1000>` (toggled every 500 ms). |
| User space | `procd` opens `/dev/watchdog` and keeps it fed once the system is up. |

The other rtl838x boards that use `gpio-wdt` (TP-Link SG2xxx, FESTA FS308G)
also have it on `gpio0`. For them, the change only means it starts earlier.

Status: the rt-loader part is verified on the board, which now reaches Linux.
The kernel part is verified as well: the board stays up past the watchdog
timeout.

## Power inputs and failsafe

`gpio-button-hotplug` reports the state of every key when it starts. The
power monitors are declared as switches (`linux,input-type = <EV_SW>`): a
supply that is connected at boot then raises a `TYPE=switch` event, which
`/etc/rc.button/failsafe` ignores. Declared as buttons, they started failsafe
mode on every boot (`- failsafe button BTN_1 was pressed -`). The reset button
still starts failsafe mode when it is pressed during the failsafe window.

## JTAG pin mux

GPIO 12 (`reset-mac`) and GPIO 14 (reset button) share their pins with JTAG.
U-Boot leaves `GMII_INTF_SEL` (`0xbb001000`) at 0, so the pins keep their
JTAG function: the reset button reads as pressed on every boot, which starts
failsafe mode (`- failsafe button reset was pressed -`), and the `reset-mac`
hog reads back low. The stock firmware sets `JTAG_SEL` (bits 3:2) to 2 before
it sets up these GPIOs (read-modify-write `(val & ~0xc) | 0x8` at
`0x800805fc`).

`rtl838x.dtsi` has a `disable_jtag` state for `pinmux@1b001000` that does the
same. The board DTS applies it as a hog on the pin controller, not from
`&gpio0`: pinctrl-single probes at device_initcall, and the GPIO controller
must not wait for it, or the watchdog would start too late. By then the
`reset-mac` hog has already driven GPIO 12 high, so the pin goes straight to
high when the mux switches over.

Status: verified on the board. `reset-mac` reads `out hi`, the released
reset button reads `in hi`, and the board boots without failsafe mode.

The GPIO control register (`PABCD_CNR`, `0xb8003500`) is not the cause.
U-Boot leaves it at `0xfdffff00`, and the lines in port A work under Linux
with their bits set.

## RJ45 LEDs

The RJ45 LEDs come from the switch's LED controller over its **serial** LED
interface, with two LEDs per port (LED0 = link/activity, LED1 = speed). The
stock firmware sets this up from its hardware profile. U-Boot runs a Realtek
demo profile instead and leaves a scan-mode, 3-LED, all-port setup behind,
with which every RJ45 LED stays on.

The switch driver now has an RTL838x `led_init`, configured by a
`realtek,rtl8380-leds` node:

* `realtek,led-mode`: LED interface (`LED_MODE_SEL` at `0x1004`): 0 = serial,
  1 = single color scan, 2 = bi-color scan;
* `realtek,led-modes`: the function of LED0..LED2 (`LED_MODE_CTRL` at
  `0xa004`, for ports 0-23 and 24-27). Their number sets the LEDs per port
  (`LED_MASK_SEL` in `LED_GLB_CTRL` at `0xa000`, again for both port groups,
  which in serial mode sets the length of the bit stream);
* the LEDs of the ports with a PHY or PCS are enabled (`LED_P_EN_CTRL` at
  `0xa008`).

Without the node the bootloader's setup is kept. This board uses
`realtek,led-mode = <0>` and `realtek,led-modes = <0x0 0x8>`, the stock
firmware's values: serial, `LED_MODE_CTRL = 0x7d00`, `LED_P_EN_CTRL = 0xff00`
and 2 LEDs per port. Found on the board with `devmem`: those four registers
gave per-port LEDs.

The RTL8231 is on `&mdio_aux`, and its pins 0..21 are kept in LED mode
(`port_led_pins`, requested from the `leds` node). Whether that is needed
for the RJ45 LEDs is not yet tested.

Status: verified on the board, the RJ45 LEDs show link/activity and speed.

## Flash layout

| Partition | Offset | Size | Stock name |
|---|---|---|---|
| u-boot (ro) | 0x000000 | 0x0e0000 | LOADER |
| u-boot-env | 0x0e0000 | 0x010000 | BDINFO |
| sysinfo (ro) | 0x0f0000 | 0x010000 | SYSINFO |
| jffs2_cfg | 0x100000 | 0x100000 | JFFS2_CFG |
| jffs2_log | 0x200000 | 0x100000 | JFFS2_LOG |
| firmware | 0x300000 | 0xd00000 | RUNTIME1 + RUNTIME2 |

The stock bootloader (`bootcmd=boota`) boots the uImage with magic
`0x83800000` at 0x300000. OpenWrt's firmware partition covers both stock
image slots, so installing OpenWrt overwrites the second stock image.

## Building

Run every build command with a clean `PATH` under WSL:

```sh
env PATH="/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/local/games:/usr/lib/wsl/lib" bash
cp diffconfig.rtl8332m-fe-switch .config
make defconfig
make -j$(nproc)
```

Images in `bin/targets/realtek/rtl838x/`:

* `openwrt-realtek-rtl838x-albrecht_rtl8332m-fe-switch-initramfs-kernel.bin`
* `openwrt-realtek-rtl838x-albrecht_rtl8332m-fe-switch-squashfs-sysupgrade.bin`

## Installing

1. Stop autoboot with Esc and boot the initramfs from TFTP. Set a valid
   `ethaddr` first, but do not `saveenv`: Realtek's U-Boot does not program
   the CPU port MAC filter correctly when `ethaddr` ends in `00:00:00`.

   ```
   RTL838x# setenv ethaddr 00:1E:94:11:22:33
   RTL838x# tftpboot 0x8f000000 192.168.1.10:openwrt-realtek-rtl838x-albrecht_rtl8332m-fe-switch-initramfs-kernel.bin
   RTL838x# bootm
   ```

2. Copy the sysupgrade image to the running OpenWrt and flash it:

   ```sh
   scp -O openwrt-realtek-rtl838x-albrecht_rtl8332m-fe-switch-squashfs-sysupgrade.bin root@192.168.1.1:/tmp
   sysupgrade -v /tmp/openwrt-realtek-rtl838x-albrecht_rtl8332m-fe-switch-squashfs-sysupgrade.bin
   ```

## Testing in the emulator

[rtl838x-qemu](https://github.com/AlbrechtL/rtl838x-qemu) identifies as an
RTL8380M with gigabit PHYs when a kernel is given with `-kernel`. These
`-global` options turn it into an RTL8332M with 10/100 PHYs and an RTL8231:

```sh
qemu-system-mips -M rtl838x -m 128 -nographic -no-reboot \
    -kernel openwrt-realtek-rtl838x-albrecht_rtl8332m-fe-switch-initramfs-kernel.bin \
    -drive if=mtd,format=raw,snapshot=on,file=flash.bin \
    -global rtl838x-switch.model-name-info=0x83326800 \
    -global rtl838x-switch.chip-info=0x00026275 \
    -global rtl838x-switch.fe-phys=on \
    -global rtl838x-gpio.rtl8231=on \
    -global rtl838x-gpio.rtl8231-straps=0x1fffffffff \
    -global rtl838x-gpio.pull-ups=0x400000
```

`flash.bin` is a dump of the switch's flash. It provides the real partitions,
U-Boot environment and sysinfo MAC address. `snapshot=on` leaves the file
unchanged.

## Known limitations

* Not yet verified on hardware:
  * the internal FE PHY's ID (if it differs from 0x001cca40, genphy binds to
    it, which is also limited to 10/100);
  * the power input polarity.
* The external watchdog's exact timeout is unknown (see
  [External watchdog](#external-watchdog)). The last stretch nothing toggles
  is now the first ~0.35 s of the kernel.
* The ATECC608 on the RTL8231 I2C pins (24/26) is not described.
