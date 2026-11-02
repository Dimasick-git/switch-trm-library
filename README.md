# Nintendo Switch hardware documentation library

Коллекция технической документации для исследования аппаратной части Nintendo Switch. В ней собраны PDF-копии публично доступных TRM, datasheet и справочных материалов, сопоставленные с конкретными микросхемами и ревизиями консолей.

## Что входит в библиотеку

- **Tegra X1 TRM** — два варианта Technical Reference Manual с идентификатором NVIDIA `DP07225001`, включая большой публичный reference manual для Tegra X1/Erista.
- **Datasheet компонентов** — документы для SoC, беспроводного модуля, eMMC, PMIC, зарядного контроллера, fuel gauge, USB/DisplayPort switch и датчиков.
- **Справочные материалы** — фотографии платы из FCC, repair-презентации и reverse-engineered boardview/PCB-файлы, по которым проверяются маркировки и назначение компонентов.
- **Каталог источников** — для каждого узла указано, является ли документ точным совпадением, семейным datasheet, вероятным кандидатом или неподтверждённым.

## Охват моделей

Каталог ориентирован на основные аппаратные варианты Nintendo Switch:

- оригинальные платы HAC-CPU-01, HAC-CPU-10 и HAC-CPU-20;
- обновлённую версию Switch Mariko на плате HAD-CPU-10;
- Switch Lite на плате HDH-CPU-02;
- Switch OLED на плате HEG-CPU-01.

Состав компонентов зависит от ревизии платы. Поэтому datasheet семейства или документ для близкого part number не считается точной спецификацией конкретной консоли без подтверждения маркировки.

## Структура

- [`trm/tegra-x1/`](trm/tegra-x1/) — сохранённые Tegra X1 TRM (`DP-07225-001_v1.3p` и ранний черновик 2015 года) и их описание.
- [`trm/nvidia-orin/`](trm/nvidia-orin/) — отдельный NVIDIA Orin Series TRM `DP-10508-002_v1.2` как cross-reference по SMMU/BPMP/CCPLEX/Host/Display blocks; не спецификация Tegra X1 или Switch.
- [`trm/arm/`](trm/arm/) — открытые (public technical document) TRM Arm на Cortex-A57, Cortex-A53 и GIC-400 из состава Tegra X1, спецификация GICv2, errata Cortex-A57 и документы CoreSight, на которые ссылается глава 42 TRM (SoC-400, TMC, STM, PFT).
- [`datasheets/tegra/`](datasheets/tegra/) — общий datasheet семейства NVIDIA Tegra X1 и официальный whitepaper Tegra X1.
- [`datasheets/wireless/`](datasheets/wireless/) — Broadcom/Cypress BCM4356/CYW4356, Bluetooth CYW20734 и NFC ST21NFCB/ST21NFCD; добавлен generic CYW4356/CG8674 datasheet.
- [`datasheets/storage/`](datasheets/storage/) — eMMC и e-NAND документы.
- [`datasheets/flash/`](datasheets/flash/) — SPI-NOR family references, including Winbond `W25Q128JW`; exact Switch mapping is stated separately for each file.
- [`datasheets/memory/`](datasheets/memory/) — LPDDR4/LPDDR4X документы и семейные datasheet, включая Samsung `K4U6E3S4AA-MGCR` для LPDDR4X-чипов Mariko, Lite и OLED.
- [`datasheets/power/`](datasheets/power/) — PMIC, DC/DC, зарядка и контроль заряда батареи.
- [`datasheets/protection/`](datasheets/protection/) — USB/ESD protection and discrete protection parts, including the Switch-relevant `TPD2E1B06` and `NSR05F40` references.
- [`datasheets/interfaces/`](datasheets/interfaces/) — USB 3.0/DisplayPort matrix switch и USB-PD controller Switch Lite.
- [`datasheets/dock/`](datasheets/dock/) — external TI buck-converter datasheets tied to public HAC/HEG dock teardown BOMs, with TPS/TLV marking distinctions.
- [`datasheets/connectors/`](datasheets/connectors/) — разъём eMMC платы (Molex 500913-0302).
- [`datasheets/audio/`](datasheets/audio/) — усилитель динамика Joy-Con.
- [`datasheets/mcu/`](datasheets/mcu/) — микроконтроллеры (MCU док-станции OLED).
- [`datasheets/display/`](datasheets/display/) — кандидаты на драйвер подсветки, питание LCD-панели и ROHM BD8316GWL.
- [`datasheets/sensors/`](datasheets/sensors/) — температурный, световой и IMU-документы.
- [`reference/`](reference/) — вспомогательные материалы для идентификации платы: фото FCC, Synacktiv repair presentation и [`reference/boardviews/`](reference/boardviews/) с PCB/boardview-файлами для HAC-CPU-10/20 и eMMC sub-board.
- [`reference/nvidia/`](reference/nvidia/) — NVIDIA development-board schematics retained as cross-references; the TK1 schematic is not a Switch/Tegra X1 production schematic.
- [`reference/display/`](reference/display/) — отдельный индекс внешних материалов по LCD/OLED, touch, backlight, FPC, diode maps и HDMI/DP; собственные OLED-дампы автора репозитория сюда не копируются.
- [`reference/firmware/dock/`](reference/firmware/dock/) — публичные оригинальные dock firmware dumps Switchbrew, с привязкой к HAC-CDH-MN-01 и ограничениями по ревизии.
- [`SOURCES.md`](SOURCES.md) — основной каталог компонентов, статусы подтверждения и внешние ссылки.
- [`ADDITIONAL_PARTS.md`](ADDITIONAL_PARTS.md) — дополнительные узлы дисплейной сборки и платы, а также Joy-Con, Pro Controller, Switch Lite и док-станция.
- [`DOCUMENT_DISCOVERY.md`](DOCUMENT_DISCOVERY.md) — расширенный отчёт поиска по десяти аппаратным категориям и список оставшихся пробелов.
- [`POWER_CHARGING_DISCOVERY.md`](POWER_CHARGING_DISCOVERY.md) — отдельная проверка цепей питания, зарядки, USB-C protection и dock power controllers.
- [`AMOLED_DRIVER_SEARCH.md`](AMOLED_DRIVER_SEARCH.md) — exact-поиск `E2 5A 5A 5A 5A 5A 5A` и отдельный разбор близких AMOLED/MIPI DSI drivers.
- [`AMOLED_LEVEL4_LEVEL5_SEARCH.md`](AMOLED_LEVEL4_LEVEL5_SEARCH.md) — проверка возможных ключей для 4-й и 5-й групп `E2` и сравнение с Samsung `F0/FC` test keys.

## Важные ограничения

Публичного официального полного Nintendo Switch TRM или полного BOM для всех ревизий нет. В каталог входят проверенные PDF и reference-материалы с указанием модели, ревизии и статуса сопоставления. Неполные загрузки и карточки без технического содержимого не добавляются. Если exact datasheet не найден, это отмечается явно вместо подмены близким документом.

Локальные PDF следует использовать с учётом лицензии и условий правообладателя. Перед распространением копий проверьте права на каждый файл; ссылки на официальные страницы производителей приведены в каталогах.

## Основные внешние ориентиры

- [Nintendo Switch technical specifications](https://www.nintendo.com/us/gaming-systems/switch/tech-specs/) — официальные характеристики моделей.
- [Nintendo Switch Brew: Hardware](https://switchbrew.org/wiki/Hardware) — открытая сверка ревизий плат и маркировок компонентов.
- [NVIDIA Developer Forums: Tegra X1 TRM](https://forums.developer.nvidia.com/t/tegra-x1-trm-dp07225001-v1-0-pdf/40610) — публичное обсуждение TRM `DP07225001`.
