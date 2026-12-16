# Питание и зарядка — дополнительная проверка

Проверка выполнена по аппаратному inventory Switch, ремонтным part lists, диагностическим материалам и teardown док-станций. Exact-компоненты и family/reference-документы разделены: близкий номер не засчитывается за datasheet установленной детали.

## Новые позиции

### TPD2E1B06DRLR — USB/ESD-защита

[Официальный datasheet TI](datasheets/protection/TI_TPD2E1B06_USB_ESD_Protection_Datasheet.pdf) подтверждает двухканальную ESD-защиту для USB 2.0, LVDS и I²C. Диапазон reverse standoff составляет 5.5 В, заявлена защита ±10 kV IEC contact ESD, корпус SOT-5X3/DRL.

Repair Wiki включает `TPD2E1B06DRLR` в Switch parts list. Это реальный элемент USB-C/signaling-защиты, но не PMIC и не зарядный контроллер.

### MCZ1210DH900L2TA0G и MCZ0605AH900SDT000 — EMI-фильтры

Официальные карточки TDK подтверждают common-mode EMI-фильтры 90 Ом при 100 МГц. Размеры составляют 1.25×1.00×0.50 мм и 0.65×0.50×0.30 мм соответственно.

Это пассивные детали, а не power IC. Прямые catalog PDF в локальном окружении недоступны, поэтому они остаются без локальной копии.

### NSR05F40 — Schottky-диод для LCD-bias

[Официальный datasheet onsemi](datasheets/protection/Onsemi_NSR05F40_Schottky_Diode_Datasheet.pdf) описывает 40 В/500 мА Schottky-диод DSN2/0402 с типовым прямым падением около 420 мВ при 500 мА.

Сопоставление с цепью вокруг `BD8316GWL` основано на repair identification, а не на подтверждённом заводском BOM.

## Exact datasheet ещё не найден

- `M92T36/BM92T36` — USB-C PD/power controller ранних плат. Exact PDF отсутствует. [BM92Txx family outline](datasheets/interfaces/ROHM_BM92Txx_USB-PD_Controller_Family_Outline.pdf) не является exact-документом.
- Forum evidence: GBAtemp [missing components around M92](https://gbatemp.net/threads/missing-components-around-the-m92.681205/post-10847753) уточняет различие M92T17 original и M92T36 OLED-era; это repair identification, не vendor datasheet.
- `BM92T17` и `BM92T55` — USB-PD контроллеры original и обновлённого дока. Exact PDF отсутствует.
- `BD92B17` — USB-C controller OLED Dock. Маркировка подтверждена только repair/evidence sources.
- `MAX77620AEWJ/HEWJ` и `MAX77621AEWI` — primary/sub-PMIC. Hardware inventory подтверждает маркировки, но публичный exact datasheet не найден.
- GBAtemp search evidence подтверждает board-level роли и voltage rails для [`MAX77620`](https://gbatemp.net/search/1/?q=MAX77620&o=date) и [`MAX77621`](https://gbatemp.net/search/1/?q=MAX77621&o=date), но forum measurements не заменяют manufacturer datasheet.
- `ENxx` — 3.3 В regulator рядом с audio IC. [Nisshinbo part-marking](datasheets/power/Nisshinbo_RP602Z_Part_Marking.pdf) связывает top-mark `EN` с `RP602Z330C`, но не доказывает отдельную exact-модель для всех вариантов.

## Уже покрытые узлы

В библиотеке есть локальные справочники для `BQ24193`, `MAX17050`, `MAX77812`, `MAX8969`, `RP602Z330C`, `BQ24072`, `ERBRD2R00X`, `TCR2EE48`, `LD39020`, `UT6J3TCR`, `TPS62150`, `TLV62130A`, `TLV62568P`, `BD2242G`, `BM92T10MWV` и `BM92T30MWV`.

Для `MAX77620/21`, `M92T36`, `BM92T17`, `BM92T55`, `BD92B17` и `ENxx` сохраняются только идентификация и статус отсутствия exact-datasheet.

## S2DOS04

В [datasheets/display/](datasheets/display/) находятся два независимых Samsung service-schematic PDF для SM-A520F и SM-A530F. Они подтверждают позиции `U7015` и `U7094` и состав OLED/display rail, но не являются exact Samsung electrical datasheet. Поиск официального документа продолжается.
