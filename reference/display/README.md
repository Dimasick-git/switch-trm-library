# Display, touch and video-path source index

Этот раздел собирает именно внешние материалы по дисплеям и не копирует связанные внешние проекты. В частности, публичные `switch-oled-panel-lvl3` и `switch-oled-refresh-rate` принадлежат автору репозитория и не входят в этот каталог.

## Добавленные внешние документы

- [AUO A062EAN01.0 customer approval sheet](../../datasheets/display/AUO_A062EAN01.0_Customer_Approval_Sheet_Candidate.pdf) — 24 страницы, 6.2-inch, 1280×720, 4-lane MIPI DSI, connector/mechanical data. Это reseller-hosted candidate, связанный с [dekuNukem LCD Pinout issue #71](https://github.com/dekuNukem/Nintendo_Switch_Reverse_Engineering/issues/71); не доказано, что он соответствует каждой серийной панели HAC-001. SHA-256: `216c7b1c30c3539d38d4c5ba7b0ca25fb90c4216b19a86bf9f3e03eb94e0ba24`.
- [FocalTech FT5x06 context datasheet](../../datasheets/touch/FocalTech_FT5x06_Touch_Controller_Context_Datasheet.pdf) — 21 страница, generic FT5206/FT5306/FT5406 family. Это не FT9CJ datasheet и не доказательство, что Switch FT9CJ совместим с FT5x06; добавлен только для I²C/touch-controller сравнения. SHA-256: `729cbb55abbe13faf4456ea5a73c6200b9bd1b35807cd29ba8c887b99af829ad`.

## Сильные внешние источники

- [TechInsights Switch teardown](https://www.techinsights.com/blog/nintendo-switch-teardown) — FT9CJ на отдельной display/touch board; ST FingerTip family, custom/Nintendo-specific status.
- [dekuNukem reverse-engineering notes](https://github.com/dekuNukem/Nintendo_Switch_Reverse_Engineering) — FT9CJ I²C address `0x49`, power-on capture и touchscreen protocol notes. Это внешний проект; raw logic capture не добавлялся автоматически.
- [Repair Wiki: Nintendo Switch No Backlight](https://repair.wiki/w/Nintendo_Switch_No_Backlight) — LCD/backlight test points, diode-mode procedure, connector-side diagnostics.
- [Repair Wiki: Switch Lite No Backlight](https://repair.wiki/w/Nintendo_Switch_Lite_No_Backlight) — TPS61163-specific checks: approximately 3.6 V VIN, 1.8 V enable, ~17 V boost with display connected.
- [Repair Wiki: Switch OLED](https://repair.wiki/w/Nintendo_Switch_OLED) — OLED display/game-card connector diode-reading images and an external FlexBV lead; linked Sendspace files remain unverified.
- [TronicsFix OLED FPC connector](https://www.tronicsfixforum.com/t/oled-switch-fpc-display-connector/9180) — community lead for the 43-position Molex 503300-4310 family; manufacturer drawing verification still required.
- [GBAtemp OLED touch measurements](https://gbatemp.net/threads/oled-touchscreen-broken-need-pinout-of-43-pin-lvds-connector.673953/) — touch test pads and voltage/diode observations; terminology alternates 41/43 pins, so not a canonical pinout.
- [TronicsFix Switch/Lite diode maps](https://www.tronicsfixforum.com/t/nintendo-switch-and-nintendo-switch-lite-diode-measurements/1951) — external FPC/board measurement image set by Steve Ybarra and Jeremy Miller; image orientation and revision must be checked before diagnostic use.

## OLED-specific additions from the external-only pass

- [FCC HEG001 internal photos, exhibit 5337295](FCC_BKEHEG001_Internal_Photos_5337295.pdf) — public four-page FCC exhibit for Nintendo `HEG001`, filed 2021-07-13 and released 2022-01-10. SHA-256: `d09803ff083b25ed82da33ac8427b5af483ecdee35f3156e1ee6b3dda93b1936`. [FCC exhibit record](https://fccid.io/ViewExhibitReport.cfm?id=5337295). This is internal photography, not a schematic or Samsung panel datasheet.
- [TI TPS65632 AMOLED power-supply reference](../../datasheets/display/TI_TPS65632_AMOLED_Power_Supply_Reference.pdf) — official generic triple-output AMOLED PMIC reference for VPOS/VNEG/AVDD architecture; not a confirmed S2DOS04 equivalent. SHA-256: `2a82269c5cdc369547d8e2f9d6bb99376c3eaeddaf56b7f87c49bb795b32603b`.
- [TI TPS65137A AMOLED EVM reference](../../datasheets/display/TI_TPS65137A_AMOLED_EVM_Reference.pdf) — official generic positive/negative AMOLED rail measurement and ripple reference; values must not be treated as Switch OLED targets. SHA-256: `4f80d75764b0e3a3789e47a86ace2a0e3234bf5a150d5eb743fb283a2ccab5cc`.
- [TI TPS65633 family current application report](../../datasheets/display/TI_SLVA774_TPS65633_AMOLED_Current_Application_Report.pdf) — official 2-page family note covering VELVDD/VELVSS and increased-current conditions. It is not the restricted `TPS65633B/BK` datasheet and does not prove S2DOS04 equivalence. SHA-256: `57430978ae069310ca51b347f10a869a45a9c93d19c5c0752e940b57957b4f36`.
- [Toshiba TCR2EE48 family datasheet](../../datasheets/power/Toshiba_TCR2EE48_4N8_OLED_JoyCon_Rail_LDO_Datasheet.pdf) — official-family PDF mirrored by Farnell; `TCR2EE48` is fixed 4.8 V/200 mA, ESV/SOT-553, top marking `4N8`. The public repair identification is on the OLED left-Joy-Con rail area, not proven panel power. SHA-256: `892091217fce5cfee6480875181ff9d5fd6c53cac6aa2430092249bf8e843436`.
- Official [Molex 5033004310 page and drawing link](https://www.molex.com/en-us/products/part-detail/5033004310) — 43 circuits, 0.25 mm pitch, top-contact FPC socket, 50 V/0.3 A product limits. The drawing host returned a transient download failure in this session, so the connector is indexed by official URL rather than mirrored locally.
- Chinese repair-market [Taobao listing for Switch OLED markings `SOD04`, `PF3I` and `ZBL`](https://guangtao.taobao.com/product-de3b606a498ae2f245ee250b988a6b155dc6584b0b5975f9e95be46d7020d4cc.html) — public listing text treats these as Switch OLED replacement IC markings, corroborating repair-channel vocabulary. It provides no manufacturer, datasheet, pinout, package, or proof that `SOD04` equals Samsung `S2DOS04`; classify as low-confidence market evidence only.
- Chinese-language [Partob Switch OLED repair-parts index](https://partob.com/zh-cn/model/nintendo-switch-oled) — public repair inventory lists a `PF3I Light Control IC` and separately lists `MAX77812`/`M92T36` parts. It is a parts-market catalog, not a technical document; useful only for search aliases and marking source reference.
- Japanese public [AMS699VC01-0 used OLED assembly listing](https://paypayfleamarket.yahoo.co.jp/item/q1244659315) — the seller transcribes `AMS699VC01-0`, says the flex has Samsung markings, and explicitly disclaims Nintendo-original status and functional testing. This is physical-marking evidence, not a panel datasheet.

## Similar-panel analysis

- The strongest external identifier is the [CTCaer/hekate panel table](https://github.com/CTCaer/hekate/pull/1071/files): `[50] 9B [20]` maps to Samsung `AMS699VC01-0 (Rev 2.5)`, decoded as `0x2050`. No second Samsung 7-inch OLED model is listed in the same Switch panel table.
- The same external table lists two 7-inch OLED replacement-class panels in the same `Aula` size bucket: `[E0] 01 [20]` = Retro Remake `SUPER7 OLED` and `[E1] 01 [20]` = `SUPER7 OLED HD`. This is the closest public similarity by size/class, but the vendor bytes differ from Samsung `[50] 9B [20]`; no drop-in electrical, DSI-init, touch, or connector compatibility should be inferred.
- A public Samsung OLED model-number compilation lists `AMS699VC01` only as Nintendo Switch, with no public size/resolution data, while nearby Samsung models are materially different: `AMS692YT01` is a 6.92-inch 2460×1080 Lenovo Legion 2 Pro panel, `AMS667XX01` is a 6.67-inch 2400×1080 family, and `AMSA26ZP01` is a tablet-class 2560×1600 panel. The shared `AMS` prefix is a Samsung Display model-family convention, not evidence of a common DDIC, timing table, pinout, or mechanical fit.
- The external [GBAtemp panel-list discussion](https://gbatemp.net/threads/found-1080p-switch-internal-lcd-upgrade-on-amazon/613982/) reproduces the same conclusion: the 7-inch OLED entry is only `AMS699VC01-0 (Rev 2.5)`, while the many 6.2/5.5-inch LCD entries are unrelated size/vendor groups. The alleged 1080p replacement in that thread was treated as an unverified reseller claim, not a comparable panel.

The practical similarity map is therefore: **same 7-inch OLED class** → Retro Remake `SUPER7 OLED` IDs `[E0] 01 20` / `[E1] 01 20`; **same Samsung naming family only** → `AMS692YT01`, `AMS667XX01`, `AMSA26ZP01` and other mobile/tablet panels; **same confirmed original panel** → only Samsung `AMS699VC01-0 Rev 2.5`, ID `50 9B 20`. None of the first two groups supplies a unverified `AMS699VC01` datasheet or a verified substitute.

## Additional display references

Public repair and service references for Samsung OLED power blocks show labels such as `LX1`, `VO1`, `FBS`, `EN_VO3`, `AVIN`, `PVIN`, `VO2` and `VO3`. They are useful for terminology and signal cross-checking, but they are not Switch-specific component datasheets.

## Current negative results

No exact public datasheet was verified for Innolux `P062CCA-AZ1/AZ2`, Samsung `AMS699VC01`, `FT9CJ`, the complete OLED 43-pin assembly, the final original-Switch LCD pinout or `RTD2172N`. Similar `AMS` model numbers and replacement panel IDs do not establish a shared DDIC, DSI initialization sequence, connector pinout or electrical substitute relationship with `AMS699VC01`. Generic AMOLED PMIC references remain useful context, but they do not replace the missing panel/DDIC documentation.
