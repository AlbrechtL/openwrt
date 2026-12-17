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

The RTL8330/RTL8332 share the RTL8380 family ID, and the internal Fast
Ethernet PHYs of their ports 0..23 (RTL8208L) report the id of the RTL8380's
internal gigabit PHY (RTL8218B, `0x001cca40`). The PHY driver
(`realtek_multiport.c`) tells the two apart by the PHY's own registers: the
RTL8208L has no extended status in BMSR (bit 8), or none that offers
1000BASE-T (ESTATUS bits 13/12). It binds as **Realtek RTL8208L (internal)**:
10/100 only (`PHY_BASIC_FEATURES`), link setup and status by genphy (PHYSR
and the MDI-X control in PHYCR1 are of the gigabit PHY), and no cable test
(RTCT forces 1000/Full).

Nothing else knows about the RTL833x: phylink limits each port to what both
MAC and PHY support, so the DSA driver is unchanged, and the kernel has no
SoC detection or `realtek,rtl8330-soc`/`realtek,rtl8332-soc`
compatibles. The board uses
`realtek,rtl838x-soc`.

This is the reworked version after the review of the upstream PR, see the
next section. The PR itself still has the first version.

**The hardware disproves this detection** (2026-12-17, see
[Hardware results](#hardware-results-2026-12-17)): the board's FE PHYs report
ESTATEN and 1000BASE-T Full, so all 8 bind as "Realtek RTL8218B (internal)"
and advertise 1000baseT/Full. Only QEMU's FE PHY model passes the check.

## Upstream PR #27567: review feedback

PR: https://github.com/openwrt/openwrt/pull/27567, "realtek: Add RTL8332 SoC
Support", from the branch `rtl8332m-upstream` on top of `627e6a5607`:

| Commit | Subject |
|---|---|
| `57734a1cf3` | realtek: add RTL8330/RTL8332 SoC detection |
| `10701fd56f` | realtek: dsa: limit RTL833x ports 0..23 to 10/100 |
| `abf7c25b01` | realtek: phy: support the 10/100 internal PHYs of RTL833x |
| `3006f7577a` | realtek: dsa: set up RTL838x port LEDs from DT |

`rtl8332m-device` (this branch, local) is stacked on it.

### Open review threads

1. **greptile (P1)**, `realtek_multiport.c:1653` (`rtl8218b_int_is_fe()`):
   "PHY module no longer builds". With `CONFIG_REALTEK_PHY_MULTIPORT=m`,
   `soc_is_rtl833x()` refers to `soc_info`, which the board code does not
   export, so the module fails to link. rtl838x builds the driver in (`=y`),
   so our builds did not catch it.
2. **plappermaul**, `realtek_multiport.c:1654`: "This mixes MAC and PHY. I
   assume your issue is, that RTL8208L (internal fast ethernet) has the same
   id as the internal RTL8218B (gigabit ethernet). Please stay on the PHY side
   expand the detection and try something into this direction."

   ```c
   if ((phydev->phy_id & 0xfffffff0) == PHY_ID_RTL8218B_I) {
       int val;

       val = phy_read(phydev, MII_BMSR);
       if (val < 0)
           return PHY_IS_NOT_RTL821X;

       if (!(val & BMSR_ESTATEN))
           return PHY_IS_RTL8208L_I;

       val = phy_read(phydev, MII_ESTATUS);
       if (val < 0)
           return PHY_IS_NOT_RTL821X;

       if (!(val & (ESTATUS_1000_TFULL | ESTATUS_1000_THALF)))
           return PHY_IS_RTL8208L_I;

       return PHY_IS_RTL8218B_I;
   }
   ```
3. **plappermaul**, `otto_mac.c:357` (the `priv->family_id ==
   RTL8380_FAMILY_ID && soc_is_rtl833x()` check in
   `otto_mac_phylink_get_caps()`): "family_id is deprecated. Please find
   another implementation. May this is solved as soon as the PHY detection
   works."

The bot's warning about the commit email is done: the address is now
linked to the GitHub account.

### The rework (new commits on `rtl8332m-device`)

No rebase yet, so nothing is lost while the hardware is not at hand. The
rework went in as new commits on top:

| Commit | What | Threads |
|---|---|---|
| `f1cb0d105c` | realtek: phy: detect the RTL8208L internal FE PHY by its registers: the reviewer's detection (`rtl8218b_int_match_type()`), a `match_phy_device` for each of the two drivers, a new entry "Realtek RTL8208L (internal)", and the RTL8218B (internal) entry back to its original ops. No `mach-rtl-otto.h` include any more. | 1, 2 |
| `c655cff423` | Revert "realtek: dsa: limit RTL833x ports 0..23 to 10/100" | 3 |
| `693231e0e9` | Revert "realtek: add RTL8330/RTL8332 SoC detection": no users left | 1 |
| `d9f81c7610` | realtek: rtl8332m-fe-switch: use the rtl838x-soc compatible | - |

### Next steps

**Blocked:** the plan below assumed that the register detection works. It does
not on the board (see [Hardware results](#hardware-results-2026-12-17)), so
thread 2 cannot be answered with "done as suggested". Options:

* **`max-speed = <100>` on the board's PHY nodes**: phylib's standard DT
  property, no driver change, nothing on the MAC side. The PHY keeps the
  RTL8218B (internal) driver, which works for 10/100 on the board (link tests
  below). The PR would then only add the board-independent LED commit, and
  the 10/100 limit goes into the device commit.
* **Tell the PHYs apart some other way.** The stock firmware does not do it
  by register either: the Realtek SDK picks the PHY driver from its hardware
  profile, that is from the chip (see
  [Stock firmware](#stock-firmware-realtek-sdk)). A PHY-side difference would
  need an RTL8380 board to compare against. Pages 0x40/0x41, which the SDK
  writes on RTL833x, read 0 here; nothing is known for the RTL8218B.
* **Reply to plappermaul** with the register values below and ask how they
  want it solved: the PHY cannot identify itself, and the SDK uses the chip.

Whichever it is: first find out whether the PHY really links at 1000 Mb/s
with a gigabit partner (open check below). If it does, and traffic then
fails because the MAC is Fast Ethernet only, the limit belongs on the MAC
side after all.

The original plan, for reference:

1. Make the clean series on a fresh branch from `627e6a5607`:
   1. `realtek: phy: add the RTL8208L internal Fast Ethernet PHY`:
      `abf7c25b01` and `f1cb0d105c` squashed, so only the new code is left;
      the commit message says how the PHYs are told apart and why genphy;
   2. `3006f7577a` (LEDs), unchanged.
2. `git diff <new> rtl8332m-device -- target/linux/realtek/files-6.18
   target/linux/realtek/patches-6.18` must show only the device commits'
   changes (the gpio arch_initcall patch).
3. `git push --force-with-lease origin <new>:rtl8332m-upstream`.
4. Update the PR text: drop the SoC detection and DSA commits, and describe
   the RTL8208L commit.
5. Reply to the threads: thread 2, done as suggested, with the register
   values read on the board; thread 3, the MAC change is dropped because
   phylink limits through the PHY; thread 1, obsolete because `soc_info` is
   no longer used.
6. Rebase the device commits on the new `rtl8332m-upstream` and drop the
   revert commits.

### What is verified without hardware

As of 2026-12-16, with the image of `d9f81c7610`:

* The kernel builds for rtl838x. checkpatch is clean on `f1cb0d105c`.
* Built as a module (`CONFIG_REALTEK_PHY_MULTIPORT=m`, out of tree against
  the built kernel), the PHY driver links. The PR's version fails there
  with `modpost: "soc_info" [realtek_multiport.ko] undefined!`, as greptile
  said.
* rtl838x-qemu, `./rtl838x.sh test` with `-M rtl838x,rtl8332m=on`: all 51
  checks pass. lan8's PHY binds as "Realtek RTL8208L (internal)" (new
  check; dmesg shows it for all 8 ports), lan8 offers only 10/100, the ports run at 100 Mb/s, plus
  sysupgrade, reboot, watchdog and LEDs as before.
* The same image on the plain `-M rtl838x` machine (an RTL8380M with
  gigabit internal PHYs): all 8 PHYs bind as "Realtek RTL8218B (internal)"
  and lan8 offers 1000baseT/Full, so the gigabit path is unchanged.
* The model is the limit: QEMU's FE PHY (`rtl838x_switch.c`, `fe_phys`:
  BMSR `0x786d`, ESTATUS `0`) reports what a Fast Ethernet PHY should,
  not values read from the board. The detection
  stands or falls with the first two hardware checks.
* Not committed in rtl838x-qemu: the new check in
  `tests/test_openwrt_rtl8332m.py` (it reads
  `/sys/bus/mdio_bus/devices/realtek-mdio-0:08/driver`, as DSA ports have no
  `phydev` link) and the ad hoc `out/gbit_regression.py <image> [machine]`
  used for the gigabit boot. The repo had uncommitted RTL8332M model work
  before, too.

### Hardware results (2026-12-17)

Image `r39445-7161197924` (this branch plus the debug tools below), booted
as initramfs. The chip reads `MODEL_NAME_INFO` (`0x1b0000d4`) `0x83326800`,
`CHIP_INFO` (`0x1b0000d8`) `0xa0036275`.

**PHY registers.** All 8 FE PHYs (SMI 8..15) read the same, before any
link:

| Reg | Value | Meaning |
|---|---|---|
| 0 BMCR | `0x1140` | autoneg, full duplex, speed bit 6 (1000) set |
| 1 BMSR | `0x79c9` | **ESTATEN (bit 8) set** |
| 2 / 3 PHYID | `0x001c` / `0xca40` | as expected |
| 4 ANAR | `0x0de1` | 10/100 half/full, pause |
| 6 ANER | `0x0064` | |
| 9 GBCR | `0x0e00` | **advertises 1000BASE-T Full**, multi-port device |
| 10 GBSR | `0x0000` | |
| 15 ESTATUS | `0x2000` | **1000BASE-T Full** |
| 16..23 | `0x0000` | page 0 |
| 24..30 | `0x008c 0x0043 0x5000 0x8020 0x0001 0x0200 0x0000` | page 0, PHY 8 |
| 31 | `0x0000` | page |
| page 0x40 reg 0x10, page 0x41 regs 0x13..0x15 | `0x0000` | the registers the SDK writes on RTL833x (`mdio ... mscc <phy> raw <page>:<reg>`) |

So `rtl8218b_int_match_type()` returns RTL8218B: every port binds as
"Realtek RTL8218B (internal)", `ethtool` shows 1000baseT/Full as
supported and advertised, and EEE lists 1000baseT/Full. The "Realtek RTL8208L
(internal)" driver is registered but never matches.

**Link tests** on lan3 (PHY 13), against a 10/100 NIC that advertises
`0xcde1`, with the RTL8218B (internal) driver. Traffic: 100 to 300 pings of
1400 bytes per mode (`ping -A`):

| Mode | Result |
|---|---|
| autoneg, advertise 10/100/1000 + pause (boot) | 100/Full, 0% loss |
| autoneg, advertise 10/100 | 100/Full |
| autoneg, advertise 10 only | 10/Full, 0% loss |
| forced 10 full / half | link, 0% loss |
| forced 100 full / half, MDI, MDI-X or auto | link, 0% loss, **but only after a 10 Mb/s link or a port down/up** |
| forced 100, set straight from an autoneg 100 link | **no link** (BMCR `0x2100`, BMSR `0x79c9`), 3 of 3 times, also with MDI-X forced afterwards; `ip link set lan3 down`/`up` brings it up |
| EEE | `enabled - active` at 100/Full, link stable for 18 min |

The forced 100 failure looks like the PHY needs a real link break before it
links in forced mode. Not tested with another link partner, nor with
genphy.

**MAC side** (`devmem`, physical addresses `0x1b00xxxx`): with lan3 up,
`MAC_LINK_STS` (`0xa188`) = `0x2000` (port 13), `MAC_LINK_SPD_STS`
(`0xa190`) = `0x04000000` (port 13 = 100M, `0` at 10M), `MAC_LINK_DUP_STS`
(`0xa19c`) = `0x2000`. `MAC_FORCE_MODE_CTRL` of port 13 (`0xa138`) =
`0x00d71ede`: `FORCE_EN` is 0, so the PHY polling unit sets the MAC. The
LED registers: `LED_MODE_SEL` (`0x1004`) `0x4`, `LED_GLB_CTRL` (`0xa000`)
`0x2f39eb1b`, `LED_MODE_CTRL` (`0xa004`) `0x3e807d00`, `LED_P_EN_CTRL`
(`0xa008`) `0xff00`.

**Other:** boot and watchdog fine (up 18 min), `reset-mac` `out hi`,
released reset button `in hi`, no failsafe. pwr1 reads `in lo`, pwr2
`in hi`. The only kernel error is `eth0: Failed to create a device link to
DSA switch`, also seen on the previous boot.

### Stock firmware (Realtek SDK)

From the static analysis in `../smartline_oring_analysis` (the stock
firmware is a bare-metal application with the Realtek RTK SDK; disassembled
with `tools/mips/xref.py`, addresses in `extracted/runtime1_image.bin`):

* The SDK does not identify the PHY by its registers. It takes the PHY
  type from the compiled-in hardware profile (`phy_identify_driver_find_by_phyType`;
  this board: `RTL8208L_INT`, PHY type 4, ports 8..15). The profile is per
  board, so in effect per chip.
* Its 8208 driver handles 10/100 only: speed and duplex in reg 0 (the force
  function at `0x8021f778` clears bit 6 and sets bit 13), abilities in
  reg 4 (`phy_8208_autoNegoAbility_set`, mask `~0x1e1`), restart through
  BMCR bit 9. It never writes reg 9 (GBCR) or reads reg 15, so the PHY
  probably advertises 1000 Full under the stock firmware as well.
* `phy_8208_init` (around `0x802211d8`) on an RTL833x (chip id `0x8330`),
  per port: page 0x40 reg 0x10 = `0x8403` (first port of each group of 8
  only), page 0x41 reg 0x13 = `0x0001`, reg 0x15 = `0x00ff`, reg 0x14 =
  `0x00ff`, then (`0x8021f6ec`) bit 4 of page 0 reg 0x1f on the group's base
  port. What these do is unknown.

### Debug image

The image used for the results above adds `mdio-tools` (+
`kmod-mdio-netlink`), `phytool`, `ethtool-full` (instead of `ethtool`),
`iperf3`, `CONFIG_KERNEL_DEVMEM` and BusyBox `devmem`. They are in the local
`.config` only, not in `diffconfig.rtl8332m-fe-switch`. Notes:

* `mdio realtek-mdio-0 phy 13 raw 1` reads a register;
  `mdio realtek-mdio-0 mscc 13 raw 0x40:16` reads page 0x40 reg 16 (select,
  access and restore in one locked sequence; pages up to 0xff only, so not
  the RTL8218B's pages 0xa4x).
* `devmem` needs physical addresses: `0x1b00a188`, not `0xbb00a188`.
* BusyBox `ping` has no fractional `-i`; use `-A`.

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

The diffconfig is the minimum for the board. The `.config` in use adds
about 100 packages on top (LuCI, rpcd/uhttpd, clixon with
`clixon-uci-netconf-ssh`, openssh-server, and the debug tools, see
[Debug image](#debug-image)). `cp diffconfig... .config` throws them away:
to add something, append to `.config` and run `make defconfig`.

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

## Open hardware checks

On the board with the debug image (see [Debug image](#debug-image)). The FE
PHYs are at SMI addresses 8..15 (lan8..lan1). Results in
[Hardware results](#hardware-results-2026-12-17).

Done on 2026-12-17:

* [x] PHY ID of an FE PHY, registers 2 and 3: `0x001c` / `0xca40`.
* [x] ~~BMSR bit 8 (ESTATEN) is 0, or ESTATUS bits 13/12 are 0.~~ **Fails:**
  BMSR `0x79c9`, ESTATUS `0x2000`. The RTL8208L detection does not work.
* [x] ~~All 8 ports bind as "Realtek RTL8208L (internal)".~~ **Fails:**
  "Realtek RTL8218B (internal)" on all 8. No PHY errors in `dmesg`.
* [x] ~~`ethtool lanX` shows no 1000baseT.~~ **Fails:** 1000baseT/Full
  supported and advertised. Links at 10 and 100 Mb/s with autoneg and
  forced, with traffic, on lan3; forced 100 needs a link break first (see
  the link tests).
* [x] `rtl821x_config_init()` (EEE bit in PHYCR2): EEE active at 100/Full,
  link stable. Tested with the RTL8218B driver, which runs the same
  `config_init`.
* [x] Boot, watchdog, `reset-mac`, released reset button: as before.

Still open, they need someone at the board:

* [ ] **A gigabit partner on a spare port**: does the PHY link at 1000 Mb/s
  (it advertises 1000 Full), and does traffic then pass? This decides where
  the 10/100 limit goes (see [Next steps](#next-steps)).
* [ ] The RJ45 LEDs still show link/activity and speed.
* [ ] The reset button starts failsafe mode when pressed in the failsafe
  window.
* [ ] The power input polarity: pwr1 reads `lo`, pwr2 `hi`. Which supplies
  were connected?
* [ ] Optional: forced 100 straight from an autoneg 100 link, with another
  link partner.
* [ ] Optional, if an RTL8380 board is at hand: its internal PHYs still bind
  as "Realtek RTL8218B (internal)" with 1000baseT, and a register dump to
  compare with the RTL8208L's.

## Known limitations

* The RTL8208L detection of the rework does not work on the board: the FE
  ports run with the RTL8218B (internal) driver and advertise 1000baseT/Full.
  See [Next steps](#next-steps) and [Open hardware checks](#open-hardware-checks).
* Forced 100 Mb/s gets no link when set straight from an autoneg 100 link,
  until the port goes down and up.
* The external watchdog's exact timeout is unknown (see
  [External watchdog](#external-watchdog)). The last stretch nothing toggles
  is now the first ~0.35 s of the kernel.
* The ATECC608 on the RTL8231 I2C pins (24/26) is not described.
