# RTL8382M 16GB switch

OpenWrt for a gigabit switch built on a Realtek **RTL8382M** (RTL838x family).
It has the same bootloader and flash layout as the
[RTL8332M 8FE switch](README_RTL8332M-8FE-switch.md).

| Item | Value |
|---|---|
| SoC | RTL8382M (RTL838x family) |
| RAM | 128 MiB |
| Flash | 16 MiB SPI-NOR |
| Ports | switch ports 0..7 on QSGMII (SerDes 0 and 1), 8..15 on the internal PHYs, 24..27 on an RTL8214FC (SerDes 4); lan1..lan20 in that order |
| CPU port | 28 |
| DIP switches | PCA9535 at 0x27 on a bit-banged I2C bus (SCL = GPIO 2, SDA = GPIO 3), pins 0..5 = DIP 1..6, active low |
| Port LEDs | serial LED interface, three LEDs per port, from the switch's LED controller |
| MAC address | U-Boot `ethaddr` (see [Known limitations](#known-limitations)) |

* OpenWrt device: `albrecht_rtl8382m-16gb-switch`
* DTS: `target/linux/realtek/dts/rtl8382_albrecht_rtl8382m-16gb-switch.dts`

Until 2026-12-17 the board was the "Albrecht RTL8382MI Test Switch"
(`albrecht,rtl8382mi-test`, branch `origin/rtl8382mi-test`). The image recipe
keeps that name in `SUPPORTED_DEVICES`, so a board installed under it takes a
sysupgrade.

## Port LEDs

U-Boot sets up the port LEDs too late, and Linux used to leave them as they
were. The old branch worked around this with an init script
(`/etc/init.d/rtl838x_leds`) that wrote the registers through
`/sys/kernel/debug/rtl838x/led`. That debugfs module no longer exists.

The switch driver now sets them up from the device tree, with the values U-Boot
uses:

```dts
port-leds {
	compatible = "realtek,rtl8380-leds";
	realtek,led-mode = <0>;              /* serial */
	realtek,led-modes = <0x0 0x8 0x7>;   /* LED0, LED1, LED2 of each port */
};
```

| Register | U-Boot (old init script) | Driver with this node |
|---|---|---|
| `LED_MODE_SEL` (`0x1004`) | `0x0` | interface bits 1:0 = 0 (serial) |
| `LED_GLB_CTRL` (`0xa000`) | `0x2f396a3f` | bits 5:0 = `0x3f` (3 LEDs per port, both port groups), the rest kept |
| `LED_MODE_CTRL` (`0xa004`) | `0x00001d00` | `0x0e801d00` |
| `LED_P_EN_CTRL` (`0xa008`) | `0x0500ffff` | `0x0f00ffff` |

The SYS LED stays off (`LED_GLB_CTRL` bit 15 = 0, as U-Boot leaves it), set by
the `pinmux_disable_sys_led` state hogged on `&pinmux_led`.

The driver logs its setup:

```
port LEDs: 3 per port, mode control 0xe801d00, ports 0xf00ffff
```

Two differences from U-Boot, for ports 24..27 (RTL8214FC):

* the driver enables the LEDs of all four ports; U-Boot enables 24 and 26 only;
* they get the same functions as ports 0..23 (`0/8/7`); U-Boot sets `0/0/0`.

Whether that changes what the combo port LEDs show is not yet checked on the
board.

### LED blinking during reboot and sysupgrade (gone)

The old branch also made the port LEDs blink during a reboot (`rtl838x_leds`
`stop()`) and during a sysupgrade (`platform_pre_upgrade()`). It did this by
switching them to software control through the same debugfs files
(`led0/1_sw_p_en_ctrl` = `0x0500ffff`, `led_sw_p_ctrl.NN` = `0x09` or
`0x24`).

**TODO:** this needs software LED control in the DSA driver (`LED_SWx_P_EN_CTRL`,
`LED_SW_P_CTRL`), for example as LED class devices with a trigger, so the
reboot and sysupgrade scripts can use it again.

## DIP switches

| DIP | PCA9535 pin | Event | Function |
|---|---|---|---|
| 1..5 | 0..4 | `BTN_0`..`BTN_4`, `TYPE=switch` | none yet; `/etc/rc.button/BTN_N` logs them |
| 6 | 5 | `reset` (`KEY_RESTART`) | the reset button, handled by `/etc/rc.button/reset` |

DIP switches 1 to 5 are switches (`linux,input-type = <EV_SW>`). The state of
each one at boot is reported as a `TYPE=switch` event, which
`/etc/rc.button/failsafe` ignores, so a switch that is on at boot does not
start failsafe mode. The old branch had them as buttons and disabled failsafe
mode for every realtek board instead.

DIP switch 6 is a key, like a reset button:

* on and off again within 1 s: reboot;
* on for 5 s or more, then off: factory reset and reboot;
* on during the failsafe window at boot: failsafe mode. It starts failsafe mode
  also when it is simply left on at boot.

Watch the events:

```sh
logread -f | grep BTN_
```

## Flash layout

Shown by the stock U-Boot (`flshow`):

| Partition | Offset | Size | Stock name |
|---|---|---|---|
| u-boot (ro) | 0x000000 | 0x0e0000 | LOADER |
| u-boot-env | 0x0e0000 | 0x010000 | BDINFO |
| sysinfo (ro) | 0x0f0000 | 0x010000 | SYSINFO |
| jffs2_cfg | 0x100000 | 0x100000 | JFFS2_CFG |
| jffs2_log | 0x200000 | 0x100000 | JFFS2_LOG |
| firmware | 0x300000 | 0xd00000 | RUNTIME1 + RUNTIME2 |

The firmware partition covers both stock image slots; installing OpenWrt
overwrites the second stock image. The image is a plain rt-loader uImage
(magic `0x83800000`), as on the 8FE switch. The old branch used the Zyxel
GS1900 initramfs recipe (`zyxel-vers`, `check-size 6976k`) instead; that recipe
is not needed here.

## Building

```sh
cp diffconfig.rtl8382m-16gb-switch .config
make defconfig
make -j$(nproc)
```

`diffconfig.rtl8382m-16gb-switch` (formerly `diffconfig.default`) builds the
default feature set:

* LuCI (admin, network, status, system, firewall, package manager, bootstrap
  theme) with rpcd and uhttpd;
* OpenVPN (mbed TLS) and WireGuard, with their LuCI protocols;
* from the switch feed: port mirroring, RSTP (`mstpd-ubus`), the PROFINET
  scanner (`pn-scanner`), `rtl838x-switch-utils`, each with its LuCI app;
* fastfetch.

Some of these packages come from the switch feed. Add it before
`make defconfig`:

1. Copy `feeds.conf.default` to `feeds.conf`.
2. Add the feed:

   ```text
   src-git switch https://github.com/AlbrechtL/openwrt-switch-feed.git
   ```

3. Update and install it:

   ```sh
   ./scripts/feeds update switch
   ./scripts/feeds install -a -p switch
   ```

Images in `bin/targets/realtek/rtl838x/`:

* `openwrt-realtek-rtl838x-albrecht_rtl8382m-16gb-switch-initramfs-kernel.bin`
* `openwrt-realtek-rtl838x-albrecht_rtl8382m-16gb-switch-squashfs-sysupgrade.bin`

## Installing

You need serial access. The prompt of the stock U-Boot is `RTL838x#`.

1. As delivered, the U-Boot environment fails its CRC check. Save it once:

   ```
   RTL838x# saveenv
   ```

2. Boot the initramfs from TFTP:

   ```
   RTL838x# tftpboot 0x8f000000 192.168.1.12:openwrt-realtek-rtl838x-albrecht_rtl8382m-16gb-switch-initramfs-kernel.bin
   RTL838x# bootm
   ```

3. Copy the sysupgrade image to the running OpenWrt and flash it:

   ```sh
   scp -O openwrt-realtek-rtl838x-albrecht_rtl8382m-16gb-switch-squashfs-sysupgrade.bin root@192.168.1.1:/tmp
   sysupgrade -v /tmp/openwrt-realtek-rtl838x-albrecht_rtl8382m-16gb-switch-squashfs-sysupgrade.bin
   ```

   The board reboots into the installed OpenWrt.

To get an address by DHCP instead of the static 192.168.1.1:

```sh
uci set network.lan.proto="dhcp"
uci commit network
service network restart
```

## Open hardware checks

* [ ] Port LEDs show link/activity right after boot, with no init script, and
  the dmesg line above.
* [ ] The LEDs of the combo ports 24..27 (see [Port LEDs](#port-leds)).
* [ ] DIP switches 1..5 on at boot: no failsafe mode; their events show up in
  `logread`.
* [ ] DIP switch 6: on/off reboots; on for 5 s or more resets.
* [ ] Sysupgrade from an installed `albrecht,rtl8382mi-test` image.

## Known limitations

* The MAC address is not set correctly. The board is in the generic U-Boot
  `ethaddr` group of `02_network`, and the environment is the one fixed by
  `saveenv`. The `sysinfo` partition may hold the real one, as on the 8FE
  switch (`mac=`); not yet checked.
* No port LED blinking during reboot and sysupgrade (see above).
* Ports 24..27 are on an RTL8214FC but described as plain `PHY_C22`; they
  should be `PHY_C22_SFP()` (TODO in the DTS).
