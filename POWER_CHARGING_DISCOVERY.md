# Power и charging: дополнительная проверка

Проверка выполнена по аппаратному инвентарю Switch, ремонтному parts list, диагностическим материалам и teardown док-станций. Exact component и family/reference document разделены: близкий номер не засчитывается как datasheet точной установленной микросхемы.

## Новые позиции, которых не было отдельными файлами

### TPD2E1B06DRLR — USB/ESD protection

Repair Wiki включает `TPD2E1B06DRLR` в parts list Nintendo Switch как diode pack. На официальной странице TI это двухканальная ESD-защита для USB 2.0, LVDS и I²C: 5.5 V reverse standoff, ±10 kV IEC contact ESD, корпус SOT-5X3/DRL. PDF добавлен в [`datasheets/protection/`](datasheets/protection/TI_TPD2E1B06_USB_ESD_Protection_Datasheet.pdf).

Это не зарядный контроллер и не PMIC, но это реальный элемент входной USB-C/сигнальной защиты, поэтому его нужно учитывать при анализе цепи зарядки. Источники: [Repair Wiki parts list](https://repair.wiki/w/Nintendo_Switch) и [TI TPD2E1B06](https://www.ti.com/product/TPD2E1B06).

### MCZ1210DH900L2TA0G и MCZ0605AH900SDT000 — common-mode filters

Repair Wiki перечисляет эти две TDK-позиции как large и small EMI filters. Официальная карточка TDK для `MCZ1210DH900L2TA0G` указывает 90 Ω при 100 MHz, 100 mA, 5 VDC, максимум 3 Ω DC resistance и корпус 1.25 × 1.00 × 0.50 mm. В той же карточке `MCZ0605AH900SDT000` указан как 90 Ω, 100 mA, корпус 0.65 × 0.50 × 0.30 mm.

Это пассивные фильтры, а не power IC. Их стоит добавить в отдельный каталог protection/EMI, но не смешивать с PMIC и зарядными контроллерами. Официальные источники: [MCZ1210DH900L2TA0G](https://product.tdk.com/en/search/emc/emc/cmf_cmc/info?part_no=MCZ1210DH900L2TA0G) и [MCZ0605AH900SDT000](https://product.tdk.com/en/search/emc/emc/cmf_cmc/info?part_no=MCZ0605AH900SDT000). TDK product pages доступны, но прямой catalog PDF в текущем окружении отдаёт 403, поэтому HTML не был переименован в PDF.

### NSR05F40 — Schottky diode для LCD-bias цепи

В обсуждении board diagram компонент вокруг `BD8316GWL` сопоставлен с `NSR05F40`. Официальный onsemi datasheet описывает 40 V Schottky diode в DSN2/0402, 500 mA continuous current и типовое прямое падение 420 mV при 500 mA. Связь с конкретной платой Switch остаётся repair identification, а не подтверждением заводского BOM. Источник: [onsemi NSR05F40](https://www.onsemi.com/pdf/datasheet/nsr05f40-d.pdf) и [TronicsFix board diagram discussion](https://www.tronicsfixforum.com/t/info-board-diagram-and-part-numbers/91).

## Компоненты, для которых exact datasheet всё ещё не найден

- `M92T36/BM92T36` — USB-C Power Delivery/power-management controller ранних плат и ряда ремонтных идентификаций. Exact datasheet не найден; добавлен официальный общий [BM92Txx family outline](datasheets/interfaces/ROHM_BM92Txx_USB-PD_Controller_Family_Outline.pdf), который не заменяет exact `M92T36`. `BM92T10MWV-Z` для Lite и `BM92T30MWV` остаются отдельными документами.
- `BM92T17` и `BM92T55` — USB-PDC-H и USB-PDC-A в оригинальном и обновлённом доке. Exact PDF не найден; общий BM92Txx outline добавлен для `BM92T17`, а related `BM92T50MWV` datasheet — для `BM92T55`. Ни один из них не выдан за exact part.
- `BD92B17` — USB-C controller OLED dock. Switchbrew и ChargerLAB подтверждают маркировку и роль, но exact vendor datasheet не найден.
- `MAX77620AEWJ/HEWJ` и `MAX77621AEWI` — primary/sub-PMIC ранней и обновлённых платформ. Hardware inventory подтверждает part numbers, но свободный публичный exact datasheet не найден.
- `ENxx` — 3.3 V regulator над audio IC на ранней плате. Официальный Nisshinbo [RP602Z marking document](datasheets/power/Nisshinbo_RP602Z_Part_Marking.pdf) связывает `RP602Z330C` с top-mark `EN`; основной RP602x electrical datasheet уже был в каталоге. Это закрывает part-marking mapping, но не превращает ENxx в отдельную exact model.
- `P13USB/PI3USB30532` — USB-C audio/video switch рядом с charging path. Exact PI3USB30532 datasheet уже есть в каталоге; это не PMIC и не Switch-specific Nintendo document.

## Уже покрытые силовые и зарядные узлы

В каталоге уже есть документы для `BQ24193`, `MAX17050`, `MAX77812`, `MAX8969`, `RP602Z330C` и его официального part-marking reference `EN`, `BQ24072`, `ERBRD2R00X/P15123CT`, `TCR2EE48`, `LD39020`, `UT6J3TCR`, `TPS62150`, `TLV62130A`, `TLV62568P`, `BD2242G`, `BM92T10MWV` и `BM92T30MWV`. Для `MAX77620`, `MAX77621`, `M92T36`, `BM92T17`, `BM92T55`, `BD92B17` и `ENxx` в каталоге сохранены идентификация и статус отсутствующего exact документа, но близкие family PDF не выдаются за точные.

## Вывод

Да, ненайденные позиции ещё есть. Самые полезные новые additions для библиотеки — `TPD2E1B06DRLR`, два `MCZ`-фильтра и `NSR05F40`; из них только `TPD2E1B06` является активной защитной микросхемой, а `MCZ` и `NSR05F40` относятся к пассивной/дискретной части силовых и сигнальных цепей. Главные нерешённые IC-пробелы остаются прежними: `M92T36`, `BM92T17`, `BM92T55`, `BD92B17`, `MAX77620/21` и точный `ENxx` 3.3 V regulator.

### S2DOS04 service-schematic evidence


`S2DOS04` получил два related service schematic PDF в `datasheets/display/`: Samsung SM-A520F (`U7015`) и SM-A530F (`U7094`). Оба документа показывают микросхему в OLED/display power rail и подтверждают pin/function context. Это не exact vendor datasheet; поиск полноценного S2DOS04 electrical datasheet продолжается.
