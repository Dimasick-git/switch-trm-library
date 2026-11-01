# Display, touch and video-path source index

Этот раздел собирает именно внешние материалы по дисплеям и не копирует собственные репозитории автора `Dimasick-git`. В частности, публичные `switch-oled-panel-lvl3` и `switch-oled-refresh-rate` принадлежат автору репозитория и сознательно исключены из библиотеки; их можно считать источниками для личной работы, но не дублировать здесь.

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

## Current negative results

No public Innolux P062CCA-AZ1/AZ2 datasheet, Samsung AMS699VC01 official datasheet, exact FT9CJ datasheet, complete OLED 43-pin schematic, final original-Switch LCD pinout, or RTD2172N datasheet was verified in this pass. The community AMS699VC01 register/timing repositories were intentionally not copied because they are the author's own `Dimasick-git` work.
