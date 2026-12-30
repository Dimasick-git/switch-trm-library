# Boardview и PCB References

Файлы в этом каталоге — внешние boardview/PCB-слои для ремонта плат и сопоставления компонентов. Это не официальные схемы Nintendo, service manual или выполняемый код.

## Файлы

| Модель | Файл |
|---|---|
| HAC-CPU-10 | [`HAC-CPU-10_PCB_Layer.pcb`](HAC-CPU-10_PCB_Layer.pcb) |
| HAC-CPU-20 | [`HAC-CPU-20_PCB_Layer.pcb`](HAC-CPU-20_PCB_Layer.pcb) |
| HAC-CPU-20, diode values | [`HAC-CPU-20_YiDianTong_Diode_Value.pcb`](HAC-CPU-20_YiDianTong_Diode_Value.pcb) |
| HAC-EMMC01 SUB | [`HAC-EMMC01_SUB_PCB_Layer.pcb`](HAC-EMMC01_SUB_PCB_Layer.pcb) |
| HAD-CPU-10 endurance | [`SWITCH_Endurance-HAD-CPU-10_PCB_Layer.pcb`](SWITCH_Endurance-HAD-CPU-10_PCB_Layer.pcb) |
| HDH-CPU-02 Lite | [`SWITCH_Lite-HDH-CPU-02_PCB_Layer.pcb`](SWITCH_Lite-HDH-CPU-02_PCB_Layer.pcb) |
| HEG-CPU-01 OLED | [`SWITCH_OLED-HEG-CPU-01_PCB_Layer.pcb`](SWITCH_OLED-HEG-CPU-01_PCB_Layer.pcb) |
| HDH-CPU-02 Lite, YiDianTong diode values | [`IronMod_SWITCH_Lite_HDH-CPU-02_YiDianTong_Diode_Value.pcb`](IronMod_SWITCH_Lite_HDH-CPU-02_YiDianTong_Diode_Value.pcb) |
| Game-card slot PCB layer | [`IronMod_SWITCH_GameCard_Slot_PCB_Layer.pcb`](IronMod_SWITCH_GameCard_Slot_PCB_Layer.pcb) |
| Game-card slot YiDianTong values | [`IronMod_SWITCH_GameCard_Slot_YiDianTong.pcb`](IronMod_SWITCH_GameCard_Slot_YiDianTong.pcb) |
| Joy-Con left main board HAC-JCL-MAIN-01 | [`HAC-JCL-MAIN-01_PCB_Layer.pcb`](HAC-JCL-MAIN-01_PCB_Layer.pcb) |
| Joy-Con right main board HAC-JCR-MAIN-01 | [`HAC-JCR-MAIN-01_PCB_Layer.pcb`](HAC-JCR-MAIN-01_PCB_Layer.pcb) |
| Joy-Con left model JCL-M-11 | [`JCL-M-11_PCB_Layer.pcb`](JCL-M-11_PCB_Layer.pcb) |
| Joy-Con battery board PWB-BAT-01 | [`PWB-BAT-01_PCB_Layer.pcb`](PWB-BAT-01_PCB_Layer.pcb) |
| Joy-Con/main gamepad board PWB-MAIN-01 | [`PWB-MAIN-01_PCB_Layer.pcb`](PWB-MAIN-01_PCB_Layer.pcb) |

## Ограничения

Boardview полезен для сверки расположения, net names и component markings, но не заменяет official schematic, BOM или datasheet. Перед выводами сверяйте фактическую ревизию платы и маркировку установленной детали.

IronModGaming HDH/card-slot files are public repair references from the [HDH-CPU-02 board-view guide](https://ironmodgaming.com/guides/switch-lite-hdh-cpu-02-board-view/). The existing HDH-CPU-02 PCB layer was compared and not duplicated; only the distinct diode/card-slot files were retained.

The five Joy-Con/gamepad boardviews were obtained from the public [Levirepair mirror thread](https://forum.levirepair.eu/Thread-Nintendo-Switch-Joycons-Pro-Controller-Boardview), which publishes the matching MD5 values and board names. The same filenames are listed in the linked [Badcaps source thread](https://www.badcaps.net/forum/document-software-archive/schematics-and-boardviews/3803244-nintendo-switch-gamepad-boardwiew-and-photos). They are XZZPCB/FlexBV/OpenBoardView repair files, not official Nintendo schematics.
