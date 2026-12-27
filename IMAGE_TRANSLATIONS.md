# English text for the original project images

These translations document the **unaltered original images** in `assets/`. Their [English image counterparts](assets/en/) include six AI-assisted recreations of the lifestyle and feature graphics and five caption-localized engineering diagrams. The recreated photos can differ slightly from the actual product and setting; the original photos remain the appearance reference. This page provides a searchable bilingual reference and describes the diagrams for readers who cannot read the original labels.

## Feature overview

![Original feature overview](assets/features.webp)

| Chinese text / position | English translation |
| --- | --- |
| 口袋电磁炉 | Pocket Induction Cooker |
| 小巧随行 · 温暖随时在线 | Take compact warmth wherever you go |
| 极致便携 / 迷你轻巧，轻松装进口袋/背包 | Highly portable / Small and light enough for a pocket or backpack |
| 恒温加热 / 精准控温，保持水温稳定 | Constant-temperature heating / Precise control keeps the water temperature stable |
| 喝水提醒 / 智能提醒，养成健康喝水习惯 | Drink reminder / Gentle prompts to help build a hydration habit |
| 450W大功率 / 快速加热，高效节能 | Up to 450 W / Quick heating and efficient operation |
| Type-C + XT30 / 双模供电，适配多种场景 | USB-C + XT30 / Two supply options for different settings |
| 超小体积 / 一手掌握 | Compact body / Fits in one hand |
| 轻量便携 / 约280g | Lightweight / Approximately 280 g (claim printed on the source image) |
| 多重保护 / 安心使用 | Multiple protections / Designed for safer operation |
| 差旅/户外 / 随时热饮 | Travel and outdoors / A hot drink when you need it |

## Use-case collage

![Original use-case collage](assets/use-cases.webp)

| Image copy | English translation |
| --- | --- |
| 想喝口热水，怎么这么难？ | Why is getting a hot drink so difficult? |
| 禁止明火 | Open flames prohibited |
| 宿舍限电 | Dormitory power limits |
| 营地禁明火，只能喝凉的 | No open flames at the campsite—only cold drinks |
| 宿舍限功率，一插就跳闸 | The dormitory power limit trips the breaker |
| 传统电磁炉，根本带不走 | A conventional induction cooker is too bulky to carry |
| 直到，它出现了 → | Until this came along → |

## Pocket demonstration

![Pocket demonstration](assets/pocket.webp)

- **极致小巧 / 随身携带** → Exceptionally compact / Carry it with you.
- **轻松放入口袋，美味随时享** → Slip it into a pocket and enjoy warm food or drinks on the go.

## Camping

![Camping graphic](assets/camping.webp)

- **充电宝供电 / 户外用电不设限** → Powered by a power bank / Portable power for outdoor use.
- **随时随地享受热饮热食，户外也有家的温暖** → Enjoy a hot drink or meal away from home.
- **充电宝供电 / 支持PD 60W及以上输出** → Power bank input / PD output of at least 60 W is recommended in the image.
- **摆脱电源束缚 / 户外/露营/旅行安心使用** → More flexible power options / For outdoor, camping, and travel settings.
- **轻量便携 / 轻巧机身，随行无负担** → Lightweight and portable / An easy-to-carry body.
- **建议使用输出功率60W及以上的充电宝** → A power bank rated for at least 60 W output is recommended.
- **本产品不包含充电宝，请您另行购买** → A power bank is not included.

## Fine power control

![Power-control graphic](assets/power-control.webp)

- **1W级 / 精准功率控制 / 限电环境也能随心煮** → Approximately 1 W power adjustment / Precise power control / Cook within the limits of the available supply.
- **功率精细调节，低至1W稳定输出，不跳闸更安心** → Fine power adjustment down to a claimed stable 1 W output, intended to avoid tripping a power limit.
- **煮鸡蛋 / 热牛奶 / 烧水 / 单人火锅** → Cook eggs / Warm milk / Boil water / A meal for one.
- **1W级精度 / 精细调节不跳闸** → Approximately 1 W steps / Fine adjustment.
- **低功率运行 / 宿舍限电也放心用** → Low-power operation / Intended for power-limited spaces. Follow your venue's rules.
- **低噪静音 / 低至25dB安静不扰人** → Quiet operation / The graphic claims as low as 25 dB.
- **恒功率加热 / 温度稳定不溢锅** → Constant-power heating / The graphic claims stable heating with less boil-over.

## Desktop warming

![Desktop warming graphic](assets/desktop.webp)

- **恒温加热 / 每一口，温度都刚刚好** → Constant-temperature heating / Every sip at a comfortable temperature.
- **水温持续稳定在适宜温度** → Keeps the drink at a suitable temperature.

## Hardware block diagram

![Original hardware block diagram](assets/hardware-block.webp)

| Original block | English label / meaning |
| --- | --- |
| 主板 | Main board |
| 全彩LED灯板（45×WS2812） | Full-color LED ring board (45 × WS2812) |
| 显示触控板 | Display and touch board |
| Oring电路 | Ideal-diode ORing circuit |
| 功率半桥逆变电路 | Half-bridge power inverter |
| LC谐振网络 | LC resonant tank (capacitor and work coil) |
| 电压电流检测 | Input voltage and current sensing |
| 辅助电源 | Auxiliary 12 V, 5 V, and 3.3 V supplies |
| 栅极驱动电路 | Gate-driver circuit, EG2104 |
| 电流相位检测 | Resonant-current phase detection, LMV331 |
| 温度检测 | Temperature sensing, NTC |
| 散热风扇 | Cooling fan |
| 蜂鸣器 | Buzzer |
| 主控制器 | Main controller, GD32F103C8T6 |
| 全彩LED灯板 (connector) | RGB LED board connection, XH2.54 |
| 显示触控板 (connector) | Display and touch board connection, 14-pin FPC |
| 触控IC | Touch controller, TTP224 |
| IPS LCD显示屏 | IPS LCD display |

The block diagram labels the PD controller **CH224K**, while the source article's power section names **CH224A**. Confirm the fitted part in the source design.

```mermaid
flowchart TD
  USB["USB-C PD"] --> OR["Ideal-diode ORing"]
  XT["XT30 DC"] --> OR
  OR --> HB["Half-bridge inverter"]
  HB --> LC["LC tank and work coil"]
  OR --> AUX["Auxiliary 12 V / 5 V / 3.3 V"]
  LC --> SENSE["Phase and temperature sensing"]
  SENSE --> MCU["GD32F103C8T6"]
  MCU --> HB
  MCU --> LED["45-LED RGB ring"]
  MCU --> UI["Touch and LCD board"]
```

## Power architecture

![Original power architecture](assets/power-architecture.webp)

| Label | English translation |
| --- | --- |
| XT30 DC输入 | XT30 DC input, 30 V/15 A, up to 450 W |
| Oring电路 | Ideal-diode ORing path (one per input) |
| VIN电源总线 | VIN power bus, up to 30 V/15 A |
| 半桥驱动 | Half-bridge gate driver |
| 散热风扇 | Cooling fan |
| LCD背光 | LCD backlight |
| LED灯板 | LED ring board |
| 测控系统 | Measurement and control subsystem |
| 触控IC | Touch-controller IC |
| LCD屏 | LCD screen |

```mermaid
flowchart TD
  PD["USB-C PD 28 V / 5 A"] --> A["ORing"]
  DC["XT30 30 V / 15 A"] --> B["ORing"]
  A --> VIN["VIN bus"]
  B --> VIN
  VIN --> V12["12 V buck: driver and fan"]
  VIN --> V5["5 V buck: backlight and LEDs"]
  V5 --> V33["3.3 V LDO: control and sensing"]
```

## Half-bridge schematic

![Original half-bridge schematic](assets/half-bridge.webp)

- **半桥驱动电路** → Half-bridge gate-driver circuit.
- **+9V，−3V 负压半桥MOS驱动** → Half-bridge MOSFET drive with +9 V on and −3 V off gate bias.
- **半桥功率电路** → Half-bridge power circuit. The pictured MOSFETs are paired in parallel at each switch position.
- Component designators, values, and net names are already written in Latin characters; the image preserves them verbatim.

## Resonant-voltage and phase-sensing schematic

![Original voltage and phase-sensing schematic](assets/phase-sense.webp)

- **谐振电压检测 / 防止谐振电容超耐压** → Resonant-voltage sensing / Limits voltage across the resonant capacitors.
- **电流相位检测 / 微分电容+比较器过零点检测** → Current-phase sensing / Capacitor differentiator plus comparator zero-crossing detection.
- The pictured capacitor array is labeled **100 nF, 250 V**. The C57/R29 path and LMV331 comparator U9 produce the **PHASE_FB** signal.

## Input-current-sensing schematic

![Original current-sensing schematic](assets/current-sense.webp)

- **输入电流检测 / 0.208 V/A 15 A Max** → Input-current sensing / 0.208 V per ampere, 15 A maximum (figure annotation).
- The shunt pair (R25 and R26, each 5 mΩ) feeds the GS8551 differential amplifier. The filtered output is **CURRENT_ADC**.

Supplier screenshots of the resonant-capacitor and coil listings were on the original page. Their relevant specifications and supplier links are translated in [README.md](README.md#parts-and-fabrication-references); seller UI, price and stock were not copied because they may change.
