# **⚠️ IMPORTANT WARNINGS — READ BEFORE PROCEEDING**

**⚠️ THERE IS NO GUARANTEE THAT THE FIRMWARE WILL WORK CORRECTLY ON YOUR PARTICULAR RADIO, EVEN IF THE MODEL AND FIRMWARE VERSION APPEAR TO MATCH.**

**⚠️ YOU PROCEED ENTIRELY AT YOUR OWN RISK. YOU ARE RESPONSIBLE FOR VERIFYING YOUR RADIO VERSION, SELECTING THE CORRECT FIRMWARE, MAKING BACKUPS, AND FOLLOWING THE INSTALLATION PROCEDURE.**

**⚠️ I ACCEPT NO LIABILITY OR RESPONSIBILITY FOR ANY DAMAGE, MALFUNCTION, DATA LOSS, BRICKED RADIO, OR OTHER CONSEQUENCES ARISING FROM THE USE OF THIS FIRMWARE, THIS GUIDE, OR THE FLASHING PROCEDURE. DO NOT HOLD ME RESPONSIBLE FOR ANY RESULT.**

**⚠️ RADTEL, BAJETON, RADIODDITY ARE NOT RESPONSIBLE FOR UNOFFICIAL THIRD-PARTY FIRMWARE OR ANY CONSEQUENCES RESULTING FROM ITS INSTALLATION OR USE. THIS IS NOT AN OFFICIAL RADTEL OR BAJETON FIRMWARE RELEASE OR SUPPORT DOCUMENT.**

**⚠️ NO WARRANTY IS PROVIDED. USE OF THIS FIRMWARE IS ENTIRELY VOLUNTARY. BY DOWNLOADING, INSTALLING, OR USING IT, YOU ACCEPT ALL ASSOCIATED RISKS.**

**DO NOT PROCEED UNLESS YOU UNDERSTAND THESE RISKS AND ARE PREPARED TO ACCEPT THE POSSIBILITY OF PERMANENTLY LOSING THE USE OF YOUR RADIO.**


---

## Changelog

### v006 · SV1TSD006

- Added a battery percentage to the top bar, with bold digits and a standard-weight percent sign.
- Added a shaded bar that marks the recent receive signal peak for three seconds. Its colour matches the selected theme.
- Added a bold squelch readout in the clock area when GPS time is unavailable.
- Added a bold up or down arrow on the row being scanned. APRS and SCR indicators take priority when shown on that row.

### v005 · SV1TSD005

- Added AGC2 as a test option for improving weak airband AM reception.

### v004 · SV1TSD004

- Added RedOctober Stealth. It uses the red display theme and turns off the keypad lights and the status LED on top of the radio.

### v003 · SV1TSD003

- Combined Original and DayWalker in a single firmware and added the black-and-red RedOctober theme.
- Added a theme menu and made the radio remember the selected theme after a restart.

### v001–v002 · Early builds

- Introduced faster scanning for saved channels and VFO frequencies. Saved channels use an early signal check, including at squelch level 0.
- Offered separate Original dark and DayWalker green display builds, and brought Ultra 02 to official V0.30.

---

# SV1TSD Firmware for the Radtel RT-950 Pro / Bajeton BJ9000 / Radioddity Trivox

Ultra 02 by SV1TSD builds on official Radtel V0.30 and adds faster memory and VFO scanning. DayWalker RedOctober offers three selectable display themes. The Stealth builds add a fourth theme for keeping the keypad lights and top status LED off. The latest release, **SV1TSD006**, adds a battery percentage, a receive signal peak indicator, a squelch readout, and a scan direction arrow.

🟢 **Want to contribute to the channel?** You can support my work directly at https://www.white-tree.net/donate (100% goes to me), or buy me a coffee at https://www.buymeacoffee.com/SY1EBE ☕

Every bit helps me keep experimenting, building, and sharing! 🙏

## Download

| Build | On-radio signature | Firmware file |
| --- | --- | --- |
| **Ultra 02 DayWalker RedOctober Stealth AGC2 (v006)** | `SV1TSD006` | [`RT_950Pro_V0.30_261112-SV1TSD006-U-DW-RO-S-AGC2-B-P-SS.BTF`](RT_950Pro_V0.30_261112-SV1TSD006-U-DW-RO-S-AGC2-B-P-SS.BTF) |
| **Ultra 02 DayWalker RedOctober Stealth AGC2 (test)** | `SV1TSD005` | [`RT_950Pro_V0.30_261112-SV1TSD005-U-DW-RO-S-AGC2.BTF`](RT_950Pro_V0.30_261112-SV1TSD005-U-DW-RO-S-AGC2.BTF) |
| **Ultra 02 DayWalker RedOctober Stealth** | `SV1TSD004` | [`RT_950Pro_V0.30_261112-SV1TSD004-U-DW-RO-S.BTF`](RT_950Pro_V0.30_261112-SV1TSD004-U-DW-RO-S.BTF) |
| **Ultra 02 DayWalker RedOctober** | `SV1TSD003` | [`RT_950Pro_V0.30_261112-SV1TSD003-U-DW-RO.BTF`](RT_950Pro_V0.30_261112-SV1TSD003-U-DW-RO.BTF) |

All four builds are based on **RT_950Pro_V0.30_261112.BTF**. Verify the exact model and hardware revision of your radio before installing. Compatibility with other RT-950 variants, Radioddity Trivox, and other rebrands has not been verified.

## What changed

- Faster scanning through saved memories, with an early signal-strength check to reduce time spent on quiet channels.
- Faster VFO scanning, with approximately 30 ms of programmed waiting per frequency step.
- Memory scanning at SQL 0 also uses the early signal-strength check.
- All four builds use the same Ultra 02 scan procedure and timings across all themes.

### AGC2 airband AM test

v005 introduced AGC2 as an optional test aimed at improving weak airband AM reception. v006 includes the same airband changes.

### v006 display additions

- **Battery percentage** appears in the top bar. The digits are bold and the percent sign uses the original weight.
- **Receive signal peak** leaves one shaded rectangle at the strongest recent point on the RSSI meter for about **3 seconds** as the signal drops. The live bars continue to show the current signal.
- **Squelch level** appears as **SQL 3**, **SQL 0**, or the selected level in the top-left clock area. GPS time takes over when available.
- **Scan direction** appears as a bold up or down arrow at the right of the active scan row in memory and VFO scanning. When APRS or SCR is shown on that row, its indicator takes priority.

### Scan speed comparison

A millisecond is one thousandth of a second. The times below describe the programmed wait at each channel or frequency after the receiver is ready. Tuning, processing, and pauses on signals add to the time you observe.

| Scan situation | Original V0.30 scan timing | Ultra 02, all themes |
| --- | --- | --- |
| Saved memory, clearly low signal strength | Coarse two-count timer, approximately 100–200 ms | About **10 ms** before the next scan decision |
| Saved memory, borderline or strong signal | Same coarse timer | **10 ms** initial check plus **10 ms** more, about **20 ms total** |
| Saved memory with SQL 0 | Same coarse timer, with squelch open | Same **10 / 20 ms** signal-strength method |
| VFO, any SQL setting | Same coarse timer | About **30 ms** per frequency step |

During continuous scanning, about 200 ms per step is the stock timing estimate used in the analysis. This corresponds to roughly five steps per second before other overhead.

| Quiet-scan comparison | Stock timing estimate | Ultra 02 timing ceiling |
| --- | --- | --- |
| Memory scan using the 10 ms path | Roughly **5 channels/second** | Up to **100 channels/second** from the wait alone |
| VFO scan | Roughly **5 steps/second** | Up to **33 steps/second** from the wait alone |

**These figures are theoretical timing comparisons. They are not measured scan rates.** Actual scanning will be slower because the radio must tune and process each step.

### How your squelch setting affects scanning

With **SQL 1–9**, including SQL 3, the early signal-strength check chooses between the shorter and longer wait. The normal squelch check then decides whether the scanner should advance or begin holding on activity.

With **SQL 0**, a memory with clearly low signal strength is skipped after the early check. A memory that passes the check gets the full 20 ms wait and can enter the normal open-squelch hold behavior.

Strong interference can pass the signal-strength check. Weak or short transmissions can be missed with faster scanning. If the receiver-ready check times out, the scanner uses the full delay for that mode after the timeout.

### Display themes

On the radio, open **Setting → 11 Select theme**. Choose a theme and press **OK**. The radio remembers your selection when you restart it.

| Theme | Display |
| --- | --- |
| **Original** | Factory dark palette and selection colours |
| **DayWalker** | Classic green LCD-style palette with black lettering, lighter active A/B/C and menu selections, darker spectrum RSSI indicators, a black spectrum trace, and black FM broadcast signal bars and antenna icon |
| **RedOctober** | Black background with bright red for the active VFO and selected menu items, darker red for inactive text and icons, and a red boot splash |
| **RedOctober Stealth** (v004, v005 and v006) | Same colours and LCD backlight timing as RedOctober, with the keypad lights and both colours of the top status LED off |

### RedOctober Stealth

On v004, v005 or v006, choose **Setting → 11 Select theme → 4 RedOctober Stealth**. This option uses the RedOctober colours and normal LCD backlight timing. It keeps the keypad backlight and both colours of the top status LED off while the firmware is running. The radio remembers the theme after a restart.

Choose **Original**, **DayWalker**, or **RedOctober** to restore normal lighting. The keypad lights and status LED resume on their next normal trigger.

## Installation

**BEFORE INSTALLING: Back up your channels and settings. Make sure the battery is sufficiently charged. Verify the firmware version and hardware version shown by the radio. Keep a known-good official firmware file and the recovery instructions for your unit available.**

1. Download your chosen build for your compatible RT-950 Pro / BJ9000.
2. Connect the radio to your Windows PC using its programming cable. Close other programs using the cable.
3. Open the RT-950 updater, select the cable's COM port, and load your chosen BTF file.
4. Follow the updater and radio manufacturer's procedure for entering update mode and starting the transfer.
5. Keep the radio powered and connected until the updater finishes. Restart the radio and check its build signature.
6. Check reception and scanning using your usual memory list and squelch setting.

**DO NOT DISCONNECT THE CABLE, SWITCH OFF THE RADIO, OR INTERRUPT THE PROCESS WHILE THE FIRMWARE IS BEING WRITTEN.**

If the radio fails to boot, use its documented recovery flash procedure with the known-good official firmware.

**IMPORTANT: Recovery is not a guarantee that every failed flash can be repaired. A radio may become unresponsive or unrecoverable. Do not rely on the Recovery function as protection against every possible failure.**

## Verification and test status

The RedOctober and RedOctober Stealth releases passed offline verification and emulated checks for theme selection, theme retention, and startup drawing. The Stealth build also passed emulated checks for keypad and status LED control. All four builds retain the original V0.30 file size and the existing Ultra 02 scan code. v006 passed offline byte checks and emulated tests for the battery percentage, three-second signal peak hold, squelch readout, scan arrow, and update handshake. Compared with v005, the changes are limited to these display features and the About signature. The physical updater and programming cable were outside the scope of these checks. Earlier V0.29 test results do not establish V0.30 hardware compatibility.

| Build | Size | SHA-256 |
| --- | --- | --- |
| Ultra 02 DayWalker RedOctober Stealth AGC2 (v006) | 394,216 bytes | `8f55a8564bf77619ff3f3d75b630922e3af7c97dd6987262f429e8a3b5ae54ea` |
| Ultra 02 DayWalker RedOctober Stealth AGC2 (test) | 394,216 bytes | `fc7ac9db1f4f2f9916b904553ca74fa2d2ff41979e91d5fa93d2b895898501de` |
| Ultra 02 DayWalker RedOctober Stealth | 394,216 bytes | `bd0b75ec29bd323caf7f35ecc8d98b8259fc5ca6c8080c48423f6710777d9751` |
| Ultra 02 DayWalker RedOctober | 394,216 bytes | `61d27f5cc11a01e99e257b74718474b0b1221cd7ab5d58d1b4ff81e0fd854d96` |

## Copyright and Licensing

Copyright © 2026 Nikos Kantarakias.

Unless explicitly stated otherwise, all original contributions, modifications, documentation, and other materials created by me in this repository are reserved by their respective copyright holder(s).

No permission is granted to redistribute, modify, commercially exploit, or create derivative works from my original materials without prior written permission.

This repository may contain original firmware components, manufacturer-provided firmware, or other third-party materials. Such materials remain the property of their respective copyright holders and are not relicensed by this project.

This is an unofficial, independent project. It is not affiliated with, endorsed by, or supported by any manufacturer or other third-party rights holder whose products or materials may be referenced here.
