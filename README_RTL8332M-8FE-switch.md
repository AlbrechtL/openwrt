# RTL8332M 8FE switch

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
| Power inputs | RTL8231 pin 27 = pwr1, 28 = pwr2, low while a supply is connected (switch events BTN_0 / BTN_1, `TYPE=switch`) |
| MAC address | `mac=` in the `sysinfo` partition |

* OpenWrt device: `albrecht_rtl8332m-8fe-switch`
* DTS: `target/linux/realtek/dts/rtl8332_albrecht_rtl8332m-8fe-switch.dts`

Until 2026-12-17 the board was called "RTL8332M FE switch"
(`albrecht,rtl8332m-fe-switch`, device `albrecht_rtl8332m-fe-switch`). The
image recipe keeps that name in `SUPPORTED_DEVICES`, so a board installed under
it takes a sysupgrade. The other board on this branch is the
[RTL8382M 16GB switch](README_RTL8382M-16GB-switch.md).

## Kernel support for the RTL833x

The RTL8330/RTL8332 need no kernel change of their own:

* **SoC.** They report the RTL8380 family ID and run as an RTL838x. The
  kernel already names the chip from `MODEL_NAME_INFO` ("RTL8332M" in the
  boot log), and the board uses `realtek,rtl838x-soc`.
* **FE PHYs.** The internal Fast Ethernet PHYs of ports 0..23 (RTL8208L)
  report the id of the RTL8380's internal gigabit PHY (RTL8218B,
  `0x001cca40`), and their registers claim 1000BASE-T Full as well: BMSR
  `0x79c9` (ESTATEN), ESTATUS `0x2000`, GBCR `0x0e00` (see
  [Hardware results](#hardware-results-2026-12-17)). Nothing in them tells
  the two PHYs apart, so they bind to the **Realtek RTL8218B (internal)**
  driver. That driver works for 10/100 (link tests below).
* **The 10/100 limit** comes from the device tree: `max-speed = <100>` on
  each PHY node. `phy_probe()` applies it through `of_set_phy_supported()`,
  so 1000baseT is not in `supported`; `rtl821x_config_aneg()` ends in
  `__genphy_config_aneg()`, which writes GBCR from `advertising`, so the
  PHY stops advertising 1000BASE-T Full.

  ```dts
  &phy8 { max-speed = <100>; };
  ```

What is not handled, as the driver cannot know it is a FE PHY:

* The cable test (`ethtool --cable-test`) runs the RTL8218B's RTCT
  sequence, which forces 1000/Full. Not tried on the board.
* The MACs of ports 0..23 still offer gigabit to phylink; the PHY limits
  the link. Whether these MACs could run at 1000 is unknown.
* EEE: `max-speed` does not limit the EEE modes, so `ethtool --show-eee`
  still lists 1000baseT/Full as supported and advertised. Harmless, as the
  link cannot come up at 1000; `eee-broken-1000t` on the PHY nodes would
  hide it.

The stock firmware does it the same way in effect: the Realtek SDK takes
the PHY type from its per-board hardware profile, not from the PHY (see
[Stock firmware](#stock-firmware-realtek-sdk)).

## Upstream PR #27567

PR: https://github.com/openwrt/openwrt/pull/27567

### Branches

| Branch | Content |
|---|---|
| `rtl8332m-upstream` | the PR: `627e6a5607` + the LED commit (`realtek: dsa: set up RTL838x port LEDs from DT`) |
| `albrecht-devices` | this branch, local: on top of it the rt-loader watchdog, gpio arch_initcall, JTAG pinmux, the two boards (this one with `max-speed`, and the [RTL8382M 16GB switch](README_RTL8382M-16GB-switch.md)), and their READMEs and diffconfigs |
| `rtl8332m-device-v2` | backup: the device branch before the merge with the 16GB switch and the rename (`128c7a3804`, FE switch only) |
| `rtl8332m-upstream-v1` | backup: the PR as first sent (4 commits, below) |
| `rtl8332m-device-v1` | backup: the device branch with the rework (RTL8208L detection `f1cb0d105c`, the reverts, the README up to the hardware results) |
| `rtl8332mi-test` | backup: the first two-commit version |
| `rtl8382mi-test`, `origin/rtl8382mi-test` | backup: the 16GB switch as "RTL8382MI test switch", with the LEDs set up through debugfs |

### History

1. **v1, 2026-12-16**, four commits:

   | Commit | Subject |
   |---|---|
   | `57734a1cf3` | realtek: add RTL8330/RTL8332 SoC detection |
   | `10701fd56f` | realtek: dsa: limit RTL833x ports 0..23 to 10/100 |
   | `abf7c25b01` | realtek: phy: support the 10/100 internal PHYs of RTL833x |
   | `3006f7577a` | realtek: dsa: set up RTL838x port LEDs from DT |

2. **Review, 2026-12-16:**
   * greptile (P1), `realtek_multiport.c`: with
     `CONFIG_REALTEK_PHY_MULTIPORT=m` the module does not link, as
     `soc_is_rtl833x()` refers to the unexported `soc_info`. Confirmed out
     of tree: `modpost: "soc_info" [realtek_multiport.ko] undefined!`.
   * plappermaul, `realtek_multiport.c`: "This mixes MAC and PHY. [...]
     Please stay on the PHY side expand the detection", with a proposal:
     the PHY is an RTL8208L if BMSR has no ESTATEN, or ESTATUS offers no
     1000BASE-T.
   * plappermaul, `otto_mac.c`: "family_id is deprecated. Please find
     another implementation. May this is solved as soon as the PHY
     detection works."
3. **Rework, 2026-12-16** (local, on `rtl8332m-device-v1`): the proposed
   register detection, a new "Realtek RTL8208L (internal)" driver entry,
   and the SoC detection and DSA commits reverted. It passed in QEMU, but
   only because QEMU's FE PHY model had no gigabit registers.
4. **Hardware, 2026-12-17:** the board's FE PHYs claim gigabit (registers
   above); the detection never matches.
5. **v2, 2026-12-17:** only the LED commit is left for upstream. Why the
   others went:
   * SoC detection: no user is left, and the kernel names the chip already.
   * DSA 10/100 limit: needed `family_id` and is not needed, the PHY limits
     the link.
   * PHY driver: the PHY cannot be detected; `max-speed` in the board DTS
     does the job without a driver change.

The board itself is still not part of the PR (its hardware is not public
yet); the PR text links its commit on the fork.

### What is verified (v2, 2026-12-17)

* The image builds (`r39430+7-627e6a5607`). Its DTB has
  `max-speed = <100>` on all 8 PHY nodes (`ethernet-phy@8`..`@15`).
* rtl838x-qemu (`dfcc7a5`, FE PHYs with the board's register values),
  `./rtl838x.sh test` with `-M rtl838x,rtl8332m=on`: all checks pass. lan8's
  PHY binds as "Realtek RTL8218B (internal)", lan8 and lan1 offer no
  gigabit, the ports run at 100/Full, plus switching, LEDs, watchdog,
  sysupgrade and reboot as before. The FE PHY model now claims gigabit as
  the board does, so the "no gigabit" checks pass only through `max-speed`.
* On the board on 2026-12-18, see
  [Hardware results](#hardware-results-2026-12-18-max-speed-image).

The v1 PR's module build failure (`CONFIG_REALTEK_PHY_MULTIPORT=m`) is gone
with the SoC detection; the PHY driver is upstream's again.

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

So the rework's `rtl8218b_int_match_type()` returned RTL8218B: every port
bound as "Realtek RTL8218B (internal)", `ethtool` showed 1000baseT/Full as
supported and advertised, and EEE listed 1000baseT/Full. The "Realtek
RTL8208L (internal)" driver was registered but never matched. This image
had no `max-speed` yet.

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

### Hardware results (2026-12-18, `max-speed` image)

Image `r39439-54a4d75c9a` (`albrecht-devices`, built from the diffconfig only,
so without the debug tools), sysupgraded. The live device tree has
`max-speed = 100` on `ethernet-phy@8`..`@15`.

* All 8 ports bind as "Realtek RTL8218B (internal)". `ethtool lanX`:
  supported and advertised are 10baseT and 100baseT Half/Full only, no
  1000baseT.
* lan3 against the 10/100 NIC: 100/Full with autoneg; advertise 10 only
  gives 10/Full; back to 100/Full afterwards, 0% loss in 20 pings of
  1400 bytes.
* lan8 against a gigabit partner (it advertises 10/100/1000baseT/Full):
  **100/Full**, `flow control rx/tx`, EEE active; it answers pings over
  the bridge.
* EEE: 1000baseT/Full is still listed as supported and advertised (see
  [Kernel support](#kernel-support-for-the-rtl833x)).
* RJ45 LEDs show link/activity and speed.
* Power inputs: with a supply on pwr1 only, pwr1 reads `lo` and pwr2 `hi`,
  so the inputs are active low. The DTS declared them active high; fixed to
  `GPIO_ACTIVE_LOW`.
* Reset button: a short press while running reboots the board; pressed in
  the failsafe window, it starts failsafe mode (`- failsafe button reset
  was pressed -`).
* Same day, the image rebuilt with the full `.config` (debug tools) and the
  `GPIO_ACTIVE_LOW` fix, sysupgraded: GBCR (reg 9) reads `0x0c00` on all 8
  FE PHYs, so no 1000BASE-T advertised. BMCR `0x3100`, BMSR `0x79c9`
  (`0x79ed` with link), ANAR `0x0de1`, ESTATUS `0x2000`. pwr1 and pwr2 show
  as `ACTIVE LOW` in `/sys/kernel/debug/gpio`. Booted from pwr2 alone, pwr2
  reads `lo` and pwr1 `hi`. A supply plugged into pwr1 while running gives
  `BUTTON=BTN_0 ACTION=pressed TYPE=switch`, unplugged `ACTION=released`
  (logged by a `logger` script in `/etc/rc.button/BTN_0`).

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
`.config` only, not in `diffconfig.rtl8332m-8fe-switch`. Notes:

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
cp diffconfig.rtl8332m-8fe-switch .config
make defconfig
make -j$(nproc)
```

The diffconfig is the minimum for the board. The `.config` in use adds
about 100 packages on top (LuCI, rpcd/uhttpd, clixon with
`clixon-uci-netconf-ssh`, openssh-server, and the debug tools, see
[Debug image](#debug-image)). `cp diffconfig... .config` throws them away:
to add something, append to `.config` and run `make defconfig`.

Images in `bin/targets/realtek/rtl838x/`:

* `openwrt-realtek-rtl838x-albrecht_rtl8332m-8fe-switch-initramfs-kernel.bin`
* `openwrt-realtek-rtl838x-albrecht_rtl8332m-8fe-switch-squashfs-sysupgrade.bin`

## Installing

1. Stop autoboot with Esc and boot the initramfs from TFTP. Set a valid
   `ethaddr` first, but do not `saveenv`: Realtek's U-Boot does not program
   the CPU port MAC filter correctly when `ethaddr` ends in `00:00:00`.

   ```
   RTL838x# setenv ethaddr 00:1E:94:11:22:33
   RTL838x# tftpboot 0x8f000000 192.168.1.10:openwrt-realtek-rtl838x-albrecht_rtl8332m-8fe-switch-initramfs-kernel.bin
   RTL838x# bootm
   ```

2. Copy the sysupgrade image to the running OpenWrt and flash it:

   ```sh
   scp -O openwrt-realtek-rtl838x-albrecht_rtl8332m-8fe-switch-squashfs-sysupgrade.bin root@192.168.1.1:/tmp
   sysupgrade -v /tmp/openwrt-realtek-rtl838x-albrecht_rtl8332m-8fe-switch-squashfs-sysupgrade.bin
   ```

## Testing in the emulator

[rtl838x-qemu](https://github.com/AlbrechtL/rtl838x-qemu) identifies as an
RTL8380M with gigabit PHYs when a kernel is given with `-kernel`. These
`-global` options turn it into an RTL8332M with 10/100 PHYs and an RTL8231:

```sh
qemu-system-mips -M rtl838x -m 128 -nographic -no-reboot \
    -kernel openwrt-realtek-rtl838x-albrecht_rtl8332m-8fe-switch-initramfs-kernel.bin \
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

`./rtl838x.sh test` runs the OpenWrt checks (`tests/test_openwrt_rtl8332m.py`,
`-M rtl838x,rtl8332m=on`). Since 2026-12-17 the model's FE PHYs read like the
board's (gigabit claimed in BMSR, ESTATUS and GBCR), so QEMU, too, shows
1000baseT on the FE ports unless the DTS has `max-speed`.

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

Done on 2026-12-18, with the `max-speed` image (see
[Hardware results](#hardware-results-2026-12-18-max-speed-image)):

* [x] `ethtool lanX` shows no 1000baseT, supported or advertised; links at
  10 and 100 Mb/s; the PHYs still bind as "Realtek RTL8218B (internal)".
* [x] A gigabit partner on lan8 links at 100/Full, with traffic.
* [x] The RJ45 LEDs show link/activity and speed.
* [x] The power input polarity: a supply on pwr1 reads `lo`, the open pwr2
  `hi`, so active low.
* [x] The reset button starts failsafe mode when pressed in the failsafe
  window, and reboots the running board.
* [x] GBCR (reg 9) reads `0x0c00` (no 1000 Full) on all 8 FE PHYs.
* [x] The pwr events with `GPIO_ACTIVE_LOW`: plugging a supply into pwr1
  gives `ACTION=pressed`, unplugging it `ACTION=released`, both
  `TYPE=switch`; pwr2 reads `lo` with a supply on it.

Still open:

* [ ] Optional: with an image without `max-speed` (`rtl8332m-device-v1`),
  does a gigabit partner get a 1000 Mb/s link, and does traffic pass? Only
  of interest for whether the RTL833x's port 0..23 MACs could do gigabit.
* [ ] Optional: forced 100 straight from an autoneg 100 link, with another
  link partner.
* [ ] Optional, if an RTL8380 board is at hand: a register dump of its
  internal PHYs, to compare with the RTL8208L's.

## Known limitations

* The FE PHYs run with the RTL8218B (internal) driver; only `max-speed`
  keeps them at 10/100. The cable test would run the RTL8218B's RTCT
  sequence. See [Kernel support](#kernel-support-for-the-rtl833x).
* Forced 100 Mb/s gets no link when set straight from an autoneg 100 link,
  until the port goes down and up.
* The external watchdog's exact timeout is unknown (see
  [External watchdog](#external-watchdog)). The last stretch nothing toggles
  is now the first ~0.35 s of the kernel.
* The ATECC608 on the RTL8231 I2C pins (24/26) is not described.
