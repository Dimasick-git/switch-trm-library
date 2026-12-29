# MAX77620 / MAX77621 в Nintendo Switch: I²C, адреса, rail-роли и распиновка

**Статус:** `reference / reverse-engineering evidence`, не производительский datasheet.

**Дата фиксации:** 2026-12-29

## Краткий вывод

Для платы Erista HAC-001 наиболее надёжно подтверждается следующая карта управления:

| Устройство | Switch-функция | Шина | 7-bit I²C-адрес | Статус |
|---|---|---:|---:|---|
| MAX77620AEWJ | основной PMIC: buck/LDO/GPIO/FPS/RTC | I2C5 | `0x3C` | подтверждено Switch-specific кодом |
| MAX77621AEWI, CPU | single-phase CPU rail regulator | I2C5 | `0x1B` | подтверждено Switch-specific кодом |
| MAX77621AEWI, GPU | single-phase GPU rail regulator | I2C5 | `0x1C` | подтверждено Switch-specific кодом |

Эти адреса являются 7-битными. Не следует путать их с 8-битными адресными байтами на физическом I²C-транзакционном уровне.

Для Mariko HAC-001(-01), Switch Lite и Switch OLED используется другой набор: `MAX77620HEWJ` вместе с `MAX77812EWB`; адреса `0x1B/0x1C` относятся к двум MAX77621 на Erista и не должны автоматически переноситься на поздние платы.

## Switch-specific источники

### HWTest-RCM: power documentation

[Creased/HWTest-RCM `docs/power.md`](https://github.com/Creased/HWTest-RCM/blob/master/docs/power.md) — наиболее прямой публичный источник по Switch mapping. В нём указано, что MAX77620 находится на `I2C5` по адресу `0x3C`, а два MAX77621 на Erista находятся на той же шине: CPU — `0x1B`, GPU — `0x1C`. Документ также описывает чтение `CID3`, `CID4`, `CID5` у MAX77620; `CID4=0x35` связывается с Erista, а `CID4=0x53` — с Mariko.

Та же документация фиксирует роли GPIO MAX77620: GPIO5/GPIO6 используются для управления enable CPU/GPU buck rails; GPIO3 связан с 3.3-V rail, GPIO7 — с LDO0/DSI 1.2-V rail. Это board-level mapping из reverse-engineering проекта, а не обещание производителя для любого MAX77620-применения.

### HWTest-RCM: probe code

[Реализация `probe_power.c`](https://github.com/Creased/HWTest-RCM/blob/master/probe_power.c) подтверждает практические транзакции, а не только таблицу:

- заголовок probe выделяет MAX77620 на `I2C5 @ 0x3C`;
- два MAX77621 опрашиваются как CPU/GPU на `I2C5 @ 0x1B/0x1C`;
- у MAX77621 читается `CHIPID1`;
- `VOUT` находится в регистре `0x00`, `VOUT_DVS` — в `0x01`;
- бит 7 используется как enable;
- кодировка напряжения в probe: `606250 µV + N × 6250 µV`, допустимый программируемый диапазон указывается как `0.60625–1.4 V`.

### Linux kernel / MAX77621

[LKML patch от 2015-06-09](https://lkml.iu.edu/hypermail/linux/kernel/1506.1/01264.html) независимо указывает I²C slave address MAX77621 `0x1B`, чтение `CHIPID1` при probe и активный низкий вход `SHUTDOWN`: для работы выхода требуются снятый shutdown и установленный enable-бит VOUT. Патч описывает MAX77621 как высокоэффективный DC-DC regulator и отмечает совместимость определения регистров с MAX8973.

Этот Linux-источник подтверждает адрес одного экземпляра MAX77621, а Switch-specific код — как этот адрес используется для CPU и как второй экземпляр доступен на `0x1C` для GPU.

## MAX77620: регистры и rail-роли

Публичные Switch-проекты и Linux driver согласуются по базовой структуре MAX77620: четыре step-down converter (`SD0–SD3`), девять LDO (`LDO0–LDO8`), восемь GPIO, RTC и flexible power sequencing. В HWTest-RCM перечислены регистры выбора напряжения:

| Регулятор | Регистр |
|---|---:|
| SD0 | `0x16` |
| SD1 | `0x17` |
| SD2 | `0x18` |
| SD3 | `0x19` |
| LDO0 | `0x23` |
| LDO1 | `0x25` |
| LDO2 | `0x27` |
| LDO3 | `0x29` |
| LDO4 | `0x2B` |
| LDO5 | `0x2D` |
| LDO6 | `0x2F` |
| LDO7 | `0x31` |
| LDO8 | `0x33` |

[Linux `drivers/mfd/max77620.c`](https://github.com/torvalds/linux/blob/master/drivers/mfd/max77620.c) подтверждает 8-bit register addressing и 8-bit register values через regmap/I²C, а также MFD children для pinctrl, clock, PMIC, watchdog, GPIO, RTC, power и thermal. Это полезно для программной модели, но не заменяет exact package drawing.

## Реальные Switch I²C-транзакции

В статье [Quendi: Debugging Nintendo Switch Linux power management](https://blog.quendi.moe/2018/07/03/en-debugging-nintendo-switch-linux-power-management-battery-desync-edition/) отмечено, что подробная документация MAX77620 исторически была NDA-restricted. Автор инструментировал Linux I²C transfers для устройств `max77620` и `max77621` и записал реальные обращения MAX77620 к регистрам, включая `0x00`, `0x0D`, `0x0E`, `0x1D–0x20`, `0x25`, `0x27`, `0x29`, `0x2B`, `0x2D`, `0x2F`, `0x31`, `0x33`, `0x3C`. Эксперимент с записью `0xFF` в register `0x00` вызвал проблему battery/power в Switch Linux; восстановление значения Horizon `0x92` вернуло наблюдаемое состояние.

Это ценная reverse-engineering запись реального поведения платы, но не следует цитировать её как electrical specification производителя.

## Распиновка и линии SDA/SCL

### Что подтверждено

I²C-связь для перечисленных PMIC в Switch подтверждена software/board-level источниками. Для ремонтной работы разумно искать пару линий SDA/SCL в соответствующем power-management I²C домене платы и проверять их осциллографом/логическим анализатором относительно локального I/O питания. В доступных repair-анализах для Switch фигурирует уровень около 1.8 V для I²C, но точный rail и подтяжки должны подтверждаться конкретной ревизией платы.

### Что пока нельзя выдавать за exact pinout

Вторичный документ [Nintendo Switch Lite Power Circuit Analysis на Scribd](https://www.scribd.com/document/812286734/Nintendo-Switch-Lite-Analysis-v2) в извлечённом материале связывает MAX77620 с Vcore и приводит claim `PIN C1 = SDA`, `PIN A2 = SCL`. На текущем этапе это **не подтверждённая производителем координатная распиновка**: в документе нет проверенного публичного package drawing MAX77620, а для exact claim необходимо сопоставить ориентацию корпуса, маркировку pin 1, package variant и трассировку на boardview/schematic.

Поэтому `C1=SDA / A2=SCL` хранится здесь как вторичный repair lead и не переносится в `datasheets/`, не помечается как установленная распиновка и не используется для уверенного ремонта без cross-check.

[CircuitScope MAX77620AEWJ](https://circuitscope.co.uk/board/nintendo-switch-v1/component/10) подтверждает board-level применение MAX77620AEWJ и перечисляет функциональные блоки, но прямо не предоставляет pinout/reference readings. Это reference-only запись.

## Component / platform mapping

[Switchbrew Hardware](https://switchbrew.org/wiki/Hardware) связывает Erista HAC-001 с `MAX77620AEWJ` и двумя `MAX77621AEWI`, а Mariko HAC-001(-01), Lite и OLED — с `MAX77620HEWJ` и `MAX77812EWB`. [Synacktiv, *Fixing Nintendo Switch for Fun and Profit*](https://github.com/Dimasick-git/switch-trm-library/blob/main/reference/repair/Synacktiv_Fixing_Nintendo_Switch_for_Fun_and_Profit.pdf) также перечисляет `MAX77621AEWI+T` (x2) и `MAX77620AEWJ+T` в component list Erista.

## Статус manufacturer datasheet

В эту заметку не добавлен vendor datasheet. Кандидат `MAX77620AEWJ-T.pdf` с Ariat-Tech был проверен и отклонён: HTTP 200 отдавал HTML, первые байты не начинались с `%PDF-`, `pdfinfo` не находил страниц. До появления проверенного оригинального PDF с package drawing, pin configuration, electrical characteristics и валидным SHA-256 MAX77620/MAX77621 остаются в `reference/`, а не в `datasheets/`.

## Практическая итоговая карта

```text
Erista HAC-001 / I2C5
  0x3C  MAX77620AEWJ  main PMIC
        GPIO5/GPIO6 -> CPU/GPU buck enables
  0x1B  MAX77621AEWI  CPU regulator
  0x1C  MAX77621AEWI  GPU regulator

Mariko HAC-001(-01), Lite, OLED
  MAX77620HEWJ + MAX77812EWB
  Не переносить Erista MAX77621 0x1B/0x1C без board-specific evidence.
```

**Классификация:** подтверждённые адреса и bus mapping — Switch-specific software/RE evidence; rail-роли — board-level reverse engineering; `C1=SDA / A2=SCL` — неподтверждённый secondary lead; manufacturer datasheet — не найден и не добавлен.
