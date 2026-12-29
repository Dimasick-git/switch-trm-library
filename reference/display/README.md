# Дисплеи, touchscreen и video-path — справочник

Этот раздел содержит только внешние справочные материалы и не копирует сторонние проекты с дампами панели, прошивками DDIC или служебными таблицами.

## Локальные документы

- [Спецификация AUO A062EAN01.0](../../reference/candidates/AUO_A062EAN01.0_Customer_Approval_Sheet_Candidate.pdf) — 24 страницы, LCD 6.2 дюйма, 1280×720, 4-lane MIPI DSI. Розничная копия candidate-соглашения; не подтверждено, что она покрывает все серийные панели HAC-001. SHA-256: `216c7b1c30c3539d38d4c5ba7b0ca25fb90c4216b19a86bf9f3e03eb94e0ba24`.
- [Контекст FocalTech FT5x06](../../datasheets/touch/FocalTech_FT5x06_Touch_Controller_Context_Datasheet.pdf) — 21 страница, generic FT5206/FT5306/FT5406. Это не datasheet FT9CJ и не доказательство совместимости конкретной панели Switch.
- [FCC HEG001, внутренние фото](FCC_BKEHEG001_Internal_Photos_5337295.pdf) — четыре страницы, публичный exhibit с компонентным расположением OLED-модели. SHA-256: `d09803ff083b25ed82da33ac8427b5af483ecdee35f3156e1ee6b3dda93b1936`. Документ не является схемой или datasheet панели.

## Поддерживающие OLED-ссылки

- [TI TPS65632](../../datasheets/display/TI_TPS65632_AMOLED_Power_Supply_Reference.pdf) — generic triple-output AMOLED reference с VPOS/VNEG/AVDD. Не подтверждён как эквивалент S2DOS04.
- [TI TPS65137A](../../datasheets/display/TI_TPS65137A_AMOLED_EVM_Reference.pdf) — generic positive/negative rail и ripple reference. Значения не следует считать целевыми параметрами OLED-панели Switch.
- [TI TPS65633, SLVA774](../../datasheets/display/TI_SLVA774_TPS65633_AMOLED_Current_Application_Report.pdf) — 2-страничная семейная application note. Не заменяет restricted datasheet TPS65633B/BK и не доказывает эквивалентность S2DOS04.
- [Toshiba TCR2EE48](../../datasheets/power/Toshiba_TCR2EE48_4N8_OLED_JoyCon_Rail_LDO_Datasheet.pdf) — fixed 4.8 В/200 мА, корпус ESV/SOT-553, marking `4N8`. Сопоставление с OLED left-Joy-Con rail основано на repair-источниках.
- [ST FingerTip family brief](../../reference/candidates/ST_FingerTip_Family_Data_Brief_Candidate_for_FT9CJ.pdf) — общий family reference, но не datasheet маркировки FT9CJ или FTM3BD56.
- [Raydium RM67295 AMOLED driver](../../datasheets/display/Raydium_RM67295_AMOLED_Driver_Datasheet.pdf) — 119-страничный generic DDIC datasheet с MIPI/OLED command set, manufacture command pages и `FE00h` page switch. Он относится к сторонней 5-дюймовой Startek-панели `KD050HDOIN116-C000-a` (`RM67295`), а не к штатному 7-дюймовому Switch OLED; для `AMS699VC01` это только сравнительный reference.

## Экстернал-сервисы и community-ссылки

- [TechInsights Switch teardown](https://www.techinsights.com/blog/nintendo-switch-teardown) — FT9CJ на отдельной display/touch board.
- [dekuNukem reverse-engineering notes](https://github.com/dekuNukem/Nintendo_Switch_Reverse_Engineering) — I²C-адрес FT9CJ `0x49`, тестовые захваты и touch notes.
- [Repair Wiki, OLED](https://repair.wiki/w/Nintendo_Switch_OLED) — test points, FPC и diode maps.
- [TronicsFix OLED FPC connector](https://www.tronicsfixforum.com/t/oled-switch-fpc-display-connector/9180) — lead по connector family Molex 503300-4310.
- [Официальная карточка Molex 5033004310](https://www.molex.com/en-us/products/part-detail/5033004310) — 43 contacts, pitch 0.25 мм. Официальный drawing endpoint временно недоступен, поэтому drawing не включён в репозиторий.
- [GBAtemp: напряжения OLED display connector](https://gbatemp.net/threads/switch-oled-heg-cpu-01-voltages-on-the-display-connector.687538/) — repair evidence по S2DOS04 и pin mapping. Не является datasheet или official Samsung document.
- [GBAtemp: FT9CJ component mapping](https://gbatemp.net/search/1/?q=FT9CJ&o=date) — public repair evidence для touch-chip placement и firmware context. Не является vendor datasheet.

## Сопоставление OLED-панелей

Сильнейший открытый идентификатор — таблица panel table проекта hekate: `[50] 9B [20]` сопоставляется с Samsung `AMS699VC01-0 Rev. 2.5`, decoded value `0x2050`. Другой Samsung 7-дюймовый OLED-модель в той таблице не указан.

Таблица также содержит идентификаторы replacement-класса `[E0] 01 [20]` и `[E1] 01 [20]` для Retro Remake `SUPER7 OLED` и `SUPER7 OLED HD`. Они находятся в том же 7-дюймовом классе, но не являются доказательством DSI/connector/электрической совместимости.

Модели `AMS692YT01`, `AMS667XX01` и `AMSA26ZP01` принадлежат другому размеру или классу. Общий prefix `AMS` не доказывает общий DDIC, pinout или timing table.

## Текущий статус

Exact public datasheet не подтверждён для:

- Samsung `AMS699VC01`;
- Innolux `P062CCA-AZ1/AZ2`;
- FT9CJ и FTM3BD56;
- полной 43-pin OLED assembly;
- окончательного LCD pinout Switch;
- RTD2172N;
- S2DOS04 как exact manufacturer datasheet.

Найденные phone-board service schematics S2DOS04 полезны как pin/function context, но не заменяют оригинальный datasheet производителя.
