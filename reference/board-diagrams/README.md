# Board diagrams and pinout references

Эти материалы относятся к `reference/`, а не к `datasheets/`: они показывают board-level pinout, точки измерения, ремонтные зоны и wiring context. Их нельзя цитировать как official Nintendo service manual или manufacturer datasheet.

## OLED-DIAGRAM / sthetix references

Источник: [wizard-gg/OLED-DIAGRAM](https://github.com/wizard-gg/OLED-DIAGRAM), commit `8cf4d1ba680c36f24582b42eb25ccc05b86b14e8`.

В upstream-каталоге есть полезные изображения для сравнения USB-C и ремонтных точек разных ревизий Switch:

- [Erista USB Type-C pinout](https://github.com/wizard-gg/OLED-DIAGRAM/blob/main/ERISTA-USB-TYPE-C-PINOUT.jpg)
- [Erista HAC-CPU-10 USB pinout](https://github.com/wizard-gg/OLED-DIAGRAM/blob/main/USB-Erista-HAC-CPU-10-Pinout.jpg)
- [Patched Erista USB pinout](https://github.com/wizard-gg/OLED-DIAGRAM/blob/main/USB-Patched-Erista-Pinout.jpg)
- [Mariko V2 / HAD-CPU-01 USB pinout](https://github.com/wizard-gg/OLED-DIAGRAM/blob/main/USB-V2-Mariko-Pinout.jpg)
- [OLED USB pinout](https://github.com/wizard-gg/OLED-DIAGRAM/blob/main/USB-OLED-PINOUT.jpg)
- [Switch Lite USB pinout](https://github.com/wizard-gg/OLED-DIAGRAM/blob/main/USB-LITE-PINOUT.jpg)
- [OLED top soldering points](https://github.com/wizard-gg/OLED-DIAGRAM/blob/main/OLED_TOP_SOLDERING_POINTS.jpg)
- [Switch Lite diode values](https://github.com/wizard-gg/OLED-DIAGRAM/blob/main/Lite%20Diode%20Value.jpg)
- [Joy-Con handshake error reference](https://github.com/wizard-gg/OLED-DIAGRAM/blob/main/OLED-JOYCON-ERROR.jpg)

Upstream содержит также modchip installation, SWD flashing и USB wiring guides. Они намеренно не копируются и не каталогизируются как datasheet или Switch factory documentation. В upstream-репозитории отдельная LICENSE не обнаружена; поэтому здесь сохраняются ссылки и provenance, а не бинарные копии изображений.

## Picofly technical diagrams — CC BY 4.0

Источник: [ledokter/switch-hack-wiki-fr](https://github.com/ledokter/switch-hack-wiki-fr), commit `af4e2d2bebaa4680c9103f3bd22f50ceff565f14`. Авторская лицензия для каталога `schemas/`: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.fr). Атрибуция: `Schéma : switch.zap-info.com`.

Сохранены SVG-версии, потому что они лучше подходят для технического увеличения и дальнейшего анализа:

- [`schema-connexions.svg`](./schema-connexions.svg) — Picofly connections: eMMC, MOSFET и PMIC context;
- [`schema-led.svg`](./schema-led.svg) — Picofly LED code;
- [`schema-cm.svg`](./schema-cm.svg) — motherboard inspection zones;
- [`schema-analyseur.svg`](./schema-analyseur.svg) — RP2040 logic analyzer context for eMMC.

Это repair/modchip board-level material, а не Nintendo schematic и не manufacturer datasheet. PNG-рендеры из upstream не дублируются.

## IronModGaming HDH/card-slot references

Источник: [IronModGaming HDH-CPU-02 board-view guide](https://ironmodgaming.com/guides/switch-lite-hdh-cpu-02-board-view/) и связанные public downloads из [IronMod-Downloads](https://github.com/ironmodgaming/IronMod-Downloads). Эти документы являются repair/board-image references, не официальными Nintendo schematics или manufacturer datasheets.

- [`IronMod_SWITCH_Lite_HDH-CPU-02_Board_Image.pdf`](./IronMod_SWITCH_Lite_HDH-CPU-02_Board_Image.pdf) — одноcтраничное изображение платы HDH-CPU-02;
- [`IronMod_SWITCH_GameCard_HAC-TPGC-SUB_Image.pdf`](./IronMod_SWITCH_GameCard_HAC-TPGC-SUB_Image.pdf) — одноcтраничное изображение HAC-TPGC-SUB game-card board;
- [`IronMod_SWITCH_Lite_USB-C_Pinout.pdf`](./IronMod_SWITCH_Lite_USB-C_Pinout.pdf) — одноcтраничный USB-C pinout для Lite; в самом PDF указано, что исходная схема сделана sthetix.

HDH-CPU-02 PCB layer из IronMod сравнен с существующим `SWITCH_Lite-HDH-CPU-02_PCB_Layer.pcb` и не скопирован повторно. Уникальные HDH diode-value и game-card `.pcb` files находятся в [`reference/boardviews/`](../boardviews/).
