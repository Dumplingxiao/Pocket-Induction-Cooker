# Pocket Induction Cooker

**A kitchen you can carry in your pocket.** This compact induction cooker measures **12 × 15 × 3 cm** and accepts either USB-C PD 3.2 EPR power (up to 140 W at 28 V/5 A) or a 12–30 V DC supply through XT30 (up to 450 W at 30 V/15 A). It combines a half-bridge series-resonant inverter with automatic frequency tracking, temperature control, a 45-LED RGB ring, and drink reminders.

> This is an English translation of the author's [original LCSC Open Source Hardware project](https://oshwhub.com/rt_tech/project_enezbrgc). Project and hardware design: **Jiaozi Electronics Studio / 饺子电子工作室**. See the [video demonstration](https://www.bilibili.com/video/BV1YJWd6gEKW/) and the [creator's Bilibili profile](https://space.bilibili.com/99266385).

![English graphic: the pocket-sized induction cooker](assets/en/pocket-en.webp)

English labels are embedded in the images below. The unedited originals and a text-only translation reference are also available in [Image text and diagram translations](IMAGE_TRANSLATIONS.md). The six lifestyle and feature graphics are AI-assisted recreations of the author's source images; product and scene details may differ slightly.

## Highlights

- **Portable:** compact round heating surface on a rectangular body that fits in an outerwear pocket.
- **Two power inputs:** USB-C PD 3.2 EPR up to 140 W and XT30 DC up to 450 W, combined through ideal-diode ORing.
- **Wide power range:** half-bridge series-resonant conversion and hardware current-phase sensing for automatic frequency tracking, from low-power warming to a 450 W peak.
- **Controls and feedback:** TTP224 four-channel touch controller, 1.3-inch TFT LCD, and a 45-pixel WS2812B-2020 RGB ring.
- **Modes:** boil then keep warm, temperature-controlled keep-warm, and drink reminders.
- **Protection described by the original project:** overtemperature, overcurrent, undervoltage, dry-run/no-vessel protection, and an IPX2 splash-resistance design.

![English overview graphic showing the cooker's features](assets/en/features-en.webp)

## Use cases

![English graphic comparing camping, dorm power limits, and bulky cookers](assets/en/use-cases-en.webp)

### Camping and outdoor cooking

Use a compatible USB-C power bank or a suitable DC supply for tea, hot water, and small meals. The original project describes 300 W continuous outdoor heating using an XT30 supply and up to 450 W peak under the stated 30 V/15 A input condition. Check your power source, cables, cookware, and venue rules before use.

![English camping graphic](assets/en/camping-en.webp)

### Small rooms and desks

The compact footprint suits a limited work area. The project describes approximately 1 W granularity for power adjustment, useful for warming drinks and gently heating small portions. Always follow local electrical and fire rules, including any dormitory restrictions.

![English power-control graphic](assets/en/power-control-en.webp)

![English desktop warming graphic](assets/en/desktop-en.webp)

## Hardware architecture

The design uses three PCBs:

| PCB | Main functions |
| --- | --- |
| Main board | Power input and ORing, half-bridge inverter, GD32F103C8T6 controller, sensing, and auxiliary supplies. |
| Key and display board | Touch keys, LCD, and key indicator LEDs. |
| RGB ring board | 45 individually addressable LEDs, approximately 11 cm ring diameter, under the glass top. |

![English hardware block diagram](assets/en/hardware-block-en.webp)

The labels and signal flow are also described in [IMAGE_TRANSLATIONS.md](IMAGE_TRANSLATIONS.md#hardware-block-diagram).

### Power distribution

The USB-C PD sink controller negotiates the adapter's available supply. The XT30 input accepts 12–30 V DC. Two ideal-diode ORing paths feed the input bus; the auxiliary converters generate 12 V for the fan and gate driver, 5 V for the LCD backlight and LED board, and 3.3 V for control and sensing. The original description names **CH224A**, while the diagram labels the USB-C block **CH224K**; check the actual design before ordering parts.

![English power distribution diagram](assets/en/power-architecture-en.webp)

### Half-bridge resonant inverter

The half-bridge series-resonant topology covers the stated 0–450 W heating range. Compared with a single-switch approach, each MOSFET sees a maximum voltage around the input bus voltage (approximately 30 V); near resonance, zero-voltage switching can improve efficiency. The original design uses four MOSFETs and one EG2104 gate driver, with two MOSFETs paralleled in each half-bridge position.

The external gate-bias capacitor and Zener arrangement produces approximately **−3 V off** and **+9 V on** gate drive, helping prevent unwanted turn-on through MOSFET gate-drain capacitance.

![English half-bridge schematic excerpt](assets/en/half-bridge-en.webp)

### Resonant voltage and current phase

C57 and R29 form a differentiator of the resonant-capacitor voltage; the voltage across R29 is proportional to resonant current. After diode limiting, comparator U9 detects current zero crossings. The MCU captures their phase relative to the excitation signal and adjusts the operating frequency toward resonance for varying cookware loads.

An RCD detector also measures resonant output voltage. The described firmware limits resonant voltage as a backstop against excessive voltage when no suitable cookware is present.

![English resonant-voltage and phase-sensing schematic](assets/en/phase-sense-en.webp)

### Input-current sensing

A low-side shunt and differential-amplifier circuit measures input current for power measurement, control, and adapter overload avoidance. The original schematic shows two 5 mΩ shunts in parallel and a GS8551 amplifier. Verify the circuit and calibration in the authoritative EDA design before building.

![English input-current sensing schematic](assets/en/current-sense-en.webp)

## Technical specifications

| Item | Specification from the original project |
| --- | --- |
| Dimensions | **12 × 15 × 3 cm** (author-confirmed for this translation) |
| Power inputs | USB-C PD 3.2 up to 140 W; XT30 DC up to 450 W |
| Controller | GD32F103C8T6 |
| Display | 1.3-inch TFT LCD over SPI, per the main specification table |
| LED ring | 45 × WS2812B-2020 RGB LEDs |
| Touch input | Four-channel TTP224C |
| Splash-resistance design | IPX2, as described by the project |
| Operating modes | Boil and keep warm; keep warm; drink reminder |

The original sourcing section links to a **0.96-inch** display, while its specification table says **1.3-inch**. Confirm the display footprint and cable against the EDA design before buying. Product photos are illustrative; use the published electrical design as the technical reference.

### Modes

| Mode | Behavior | Examples |
| --- | --- | --- |
| Boil and keep warm | When the measured vessel temperature at startup is below 80 °C, heats at full power until it exceeds 95 °C, then switches to the selected keep-warm temperature. | Water, tea, noodles. |
| Keep warm | Adjusts heating power to hold the selected temperature. | Milk, coffee, gentle cooking; a setting over 100 °C for normal cooking as described by the author. |
| Drink reminder | Extends keep-warm with a configurable countdown. If the cup has not been lifted for the set interval, gives a gentle light and sound reminder; lifting resets the countdown. | Desk or dormitory hydration reminder. |

### LED indications

| State | Animation | Color |
| --- | --- | --- |
| Sleep / standby | Off | None |
| Heating / warming | Rotating, smoothly changing solid color | Below 30 °C: blue; 30–80 °C: blue → magenta → red; above 80 °C: red |
| Drink reminder | Bright rainbow animation | Rainbow gradient |
| No-vessel protection | Breathing light | Green |

## Reproducing the hardware

The project was designed with **LCSC EasyEDA Pro**. The original project suggests a 1.6 mm PCB thickness, except for the LED board. The source page's design viewer is the authoritative place to inspect the circuit and PCB; as of this translation, its public page does **not** list downloadable BOM, 3D model, or attachment files. Consequently, this repository's translated documentation and images are **not** a substitute for manufacturing files.

1. **Critical capacitor warning:** use resonant capacitors rated **at least 250 V**, with **C0G/NP0** dielectric. **Do not use the resonant-capacitor parts shown in the engineering BOM without checking them:** the original author explicitly warns that those parts have excessive loss and the circuit will not work correctly.
2. Populate and test the power-supply section before assembling the remaining circuitry.
3. Fit heatsinks on the half-bridge MOSFETs. Suggested options: 20 × 14 × 6 mm with a 1 mm thermal pad, or 12 × 12 × 8 mm; a custom CNC heatsink is another option.
4. Power and test the assembled electronics before installing the enclosure, because later access, especially to the LED ring board, is difficult.

The original author estimated approximately **CNY 200** in parts excluding the power adapter. This is a historical estimate, not a current quotation.

### Parts and fabrication references

These links point to the original author's examples. Check specifications, stock, and compatibility yourself. Seller listings can change.

| Part | Selection details from the source | Reference |
| --- | --- | --- |
| Resonant capacitor | ≥250 V, C0G/NP0; original selection screenshot shows a 1206 100 nF 250 V option | [Example listing](https://detail.tmall.com/item.htm?id=875847445902) |
| Glass-ceramic top, custom | 115 mm diameter, 3–5 mm thick (4 mm preferred), transparent pale yellow, no pattern; about CNY 30 in the original | [Example customization](https://item.taobao.com/item.htm?id=701946046246) |
| Glass-ceramic top, stock | 115 mm diameter; black coating may reduce the LED effect; about CNY 18 in the original | [Example listing](https://item.taobao.com/item.htm?id=977873006941) |
| Heating coil | Original reference lists 0.20 × 80/20 × K | [Example listing](https://item.taobao.com/item.htm?id=732525748725) |
| Ferrite bars | 3 × 8 × 40 mm | [Example listing](https://item.taobao.com/item.htm?id=757660504359) |
| Heat-set nuts | Base: M3 × 3 × 4; lid: M3 × 6 × 4; source suggests 50 of each | [Example listing](https://detail.tmall.com/item.htm?id=899448134936) |
| Silicone feet | 10 × 2 mm, option E in the original listing | [Example listing](https://item.taobao.com/item.htm?id=643257331493) |
| FFC cable | 14 pins, same-side contacts, 0.5 mm pitch, 10 cm | [Example listing](https://item.taobao.com/item.htm?id=549569305308) |
| Blower fan | 5010, 4-wire B3 option | [Example listing](https://detail.tmall.com/item.htm?id=735413099248) |
| Film NTC | 10 kΩ, 1%, B=3950, 50 mm | [Example listing](https://item.taobao.com/item.htm?id=785027478509) |
| LCD | Original sourcing link says 0.96-inch, 13-pin soldered BOE variant; **verify against actual design** | [Example listing](https://item.taobao.com/item.htm?id=1072241926409) |

## Image translations and source material

The `assets/` folder retains the original page's project photographs and engineering diagrams, converted only to their actual **WebP** file extension. The `assets/en/` folder contains six AI-assisted recreations of the lifestyle and feature graphics with English typography, plus five caption-localized engineering diagrams. The recreated photographs may differ from the actual product and scene; use the original photographs for appearance details and the published EDA design for circuit details. [IMAGE_TRANSLATIONS.md](IMAGE_TRANSLATIONS.md) provides text equivalents and technical legends. The reference-store screenshots are omitted; the supplier links and selections are documented above.

For full design files, visit the [original EasyEDA project](https://oshwhub.com/rt_tech/project_enezbrgc). No firmware or manufacturing source files have been inferred or recreated here.

## License and attribution

The author has chosen **Creative Commons Attribution–NonCommercial–ShareAlike 4.0 International (CC BY-NC-SA 4.0)** for this GitHub translation. Credit Jiaozi Electronics Studio and link the original project when sharing or adapting the work; commercial use requires separate permission from the author. See [LICENSE.md](LICENSE.md).

Questions and build discussion: [original project comments](https://oshwhub.com/rt_tech/project_enezbrgc#5), [Bilibili](https://space.bilibili.com/99266385), or the author's QQ discussion group **157407006**.
