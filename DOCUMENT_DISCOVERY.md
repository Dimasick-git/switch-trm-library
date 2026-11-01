# Расширенный поиск TRM и datasheet Nintendo Switch

Дата проверки: 1 ноября 2026 года.

Этот файл фиксирует результаты расширенного поиска публичной технической документации. Под «подтверждено» здесь понимается точная маркировка детали, найденная в открытом teardown, hardware inventory или документе производителя. Слово «кандидат» означает семейный datasheet, вторичную идентификацию или документ для близкой детали. Закрытые Nintendo-файлы, FCC exhibits с одной только записью metadata и неподтверждённые утечки не выдаются за открытый официальный TRM.

## 1. Tegra X1 и TRM

Для раннего Switch TechInsights и iFixit указывают Nintendo-маркировку SoC `ODNX02-A2`, которую связывают с Tegra X1/T210. В репозитории сохранены две большие копии TRM `DP07225001`; сверка колонтитулов показала, что первая из них — это `v1.3p` (2019), то есть та самая редакция, которую NVIDIA публикует как Tegra X1 SoC TRM, а вторая — ранний черновик 2015 года с пометками `ALPHA`/`BETA`/`CONFIDENTIAL`. Редакция `v1.0` 2015 года из форума NVIDIA больше не скачивается: вложение отдаёт 404. Эти документы полезны как reference по Tegra X1, но не являются отдельным открытым Nintendo TRM для конкретного кристалла Switch.

Вместе с TRM в библиотеку добавлены четыре документа Arm, которые глава 42 `Design for Debugging` перечисляет как обязательные для работы с отладочной подсистемой: CoreSight SoC-400 TRM r2p1 (`DDI 0480D`), Trace Memory Controller r0p1 (`DDI 0461B`), System Trace Macrocell r0p1 (`DDI 0444B`) и спецификация PFT v1.0/v1.1 (`IHI 0035B`). Все они с официального сервера Arm и помечены `Non-Confidential`; см. [`trm/arm/`](trm/arm/). Пятый документ из того же списка, ARMv8 ARM `DDI 0487`, в библиотеке не хранится и оставлен ссылкой: это общая архитектурная спецификация, а не документ по блоку Tegra. Ранее добавленные Cortex-A57 r1p3 и GIC-400, errata Cortex-A57 и whitepaper Tegra X1 остаются на месте; см. [`datasheets/tegra/`](datasheets/tegra/).

Для Mariko, Lite и OLED встречается связь с 16-нм Tegra X1/T214, однако открытого первичного документа NVIDIA или Nintendo с однозначной таблицей `board code → SoC marking` не найдено. Для OLED Nintendo официально пишет только «customised Tegra processor», а FCC публикует внутренние фото HEG001 без открытой расшифровки маркировки.

Источники: [NVIDIA downloads](https://developer.nvidia.com/embedded/downloads), [NVIDIA TRM discussion](https://forums.developer.nvidia.com/t/tegra-x1-trm-dp07225001-v1-0-pdf/40610), [TechInsights teardown](https://www.techinsights.com/blog/nintendo-switch-teardown), [iFixit teardown](https://www.ifixit.com/Teardown/Nintendo+Switch+Teardown/78263), [FCC HDH001](https://fccid.io/BKEHDH001), [FCC HEG001](https://fccid.io/BKEHEG001).

## 2. LPDDR4 и LPDDR4X

Для ранней Switch подтверждена Samsung `K4F6E304HB-MGCH`: плотность одной микросхемы — 16 Gbit (2 GB), две микросхемы дают 4 GB RAM всего. Для Switch Lite iFixit указывает Samsung `K4U6E3S4AM-MGCJ` с той же плотностью 16 Gbit (2 GB) на микросхему; две микросхемы также дают 4 GB RAM. В библиотеку добавлен скачанный product-list SK hynix; он содержит ближайшие H9HCNNN/H54G-позиции, но в проверенной копии exact `H9HCNNNBPUMLHR-NLE` отсутствует.

Для обычного Switch в hardware inventory также перечислены SK hynix `H9HCNNNBPUMLHR-NLE` и Micron `MT53B512M32D2NP-062-WTC`, но открытой привязки каждого варианта к HAC-CPU-10 или HAC-CPU-20 не найдено. Для OLED есть конфликт: Switchbrew указывает Samsung `K4U6E3S4AA-MGCL`, а iFixit сообщает о Micron LPDDR4 без точного part number. Поэтому для OLED обе точные маркировки остаются кандидатами. По таблице `DramId` на [Switchbrew SMC](https://switchbrew.org/wiki/SMC) для OLED (Aula) предусмотрена память Samsung, SK hynix и Micron, так что оба наблюдения могут быть верны для разных партий; сводка по платформам — в [README памяти](datasheets/memory/README.md).

Для LPDDR4X-поколения (Mariko, Lite, OLED) найден и локально проверен 107-страничный target datasheet Samsung на `K4U6E3S4AA-MGCR` (`Rev. 0.0, Oct. 2019`, `SAMSUNG CONFIDENTIAL`). Это тот же базовый номер, что и у `K4U6E3S4AA-MGCL`, но другой speed code: декодер в самом документе разбирает `CR` как 0.468 нс, то есть 4266 Mbps. Документ добавлен как family/near и не выдаётся за exact `MGCL` или `MGCJ`; разбор суффикса — в [README памяти](datasheets/memory/README.md).

Источники: [Switchbrew Hardware](https://switchbrew.org/wiki/Hardware), [iFixit Switch](https://www.ifixit.com/Teardown/Nintendo+Switch+Teardown/78263), [iFixit Lite](https://www.ifixit.com/Teardown/Nintendo+Switch+Lite+Teardown/126223), [Samsung LPDDR4](https://semiconductor.samsung.com/dram/lpddr/lpddr4/), [Samsung LPDDR4X](https://semiconductor.samsung.com/dram/lpddr/lpddr4x/), [SK hynix product-list PDF](https://suntsu.com/wp-content/uploads/2026/09/H9HCNNNCPMMLXR-NEE_Datasheet.pdf), [Micron LPDDR4](https://www.micron.com/products/memory/lpddr-components/lpddr4).

## 3. eMMC/e-NAND

Для раннего Switch iFixit идентифицирует Toshiba `THGBMHG8C2LBAIL`, 32 GB eMMC. В библиотеку добавлен Toshiba e-MMC product-list PDF, где exact part присутствует в таблице: 15 nm, JEDEC 5.1, 153-FBGA 11.5×13 mm. Switchbrew также перечисляет Samsung `KLMBG2JENB-B041`, 32 GB, как другой вариант ранней платформы. Это не позволяет назначить один part number каждой из HAC-CPU-01/10/20.

Для Mariko hardware inventory указывает SK hynix `H26M62002JPR`, 32 GB. Для Lite iFixit указывает Samsung `KLMBG2JETD-B041`, 32 GB. Для OLED Switchbrew и CircuitScope указывают Samsung `KLMCG4JETD-B041`, 64 GB. Для этих вариантов существуют семейные eMMC документы, но часть открытых копий помечена как confidential или размещена на зеркалах.

Источники: [Switchbrew Hardware](https://switchbrew.org/wiki/Hardware), [iFixit Switch](https://www.ifixit.com/Teardown/Nintendo+Switch+Teardown/78263), [iFixit Lite PDF](https://documents.cdn.ifixit.com/pdf/ifixit/guide_126223_en.pdf), [Toshiba FAB eMMC PDF](https://www.mouser.lt/datasheet/2/408/Toshiba_FAB_eMMC_Web-963994.pdf), [H26M62002JPR](https://suntsu.com/product/integrated-circuits/memory/emmc-memory/h26m62002jpr/), [OLED board inventory](https://circuitscope.co.uk/board/nintendo-switch-oled), [Samsung JETD family PDF](https://www.uugear.com/doc/datasheet/KLMAG1JETD-B041.pdf).

## 4. PMIC и питание

Для ранней HAC-платформы repair inventory указывает основной PMIC `MAX77620AEWJ+T` и дополнительный регулятор `MAX77621AEWI+T`. Для более поздних плат и семейств Mariko/Lite/OLED ремонтные источники связывают силовую часть с `MAX77812`, но открытой Nintendo BOM для каждой платы не найдено.

Для `MAX77812` есть полноценный официальный datasheet Analog Devices: 20 A quad-phase buck, вход 2.5–5.5 V, программируемые фазы и последовательности запуска. Для ранних и поздних плат есть также repair evidence по `BQ24193`, однако Nintendo-specific reference design не опубликован.

Источники: [Repair Wiki](https://repair.wiki/w/Nintendo_Switch), [MAX77812](https://www.analog.com/en/products/max77812.html), [MAX77812 PDF](https://www.analog.com/media/en/technical-documentation/data-sheets/max77812.pdf), [BQ24193](https://www.ti.com/product/BQ24193), [Switch repair discussion](https://gbatemp.net/threads/nintendo-switch-repair.550083/).

## 5. USB-C, зарядка и M92T36

Маркировка `M92T36` подтверждена repair evidence для ранней HAC-CPU-01, Switch Lite HDH-CPU-02 и OLED HEG-CPU-01. [iFixit](https://www.ifixit.com/Teardown/Nintendo+Switch+Teardown/78263) идентифицирует USB-C controller ранней платы как ROHM `BM92T36`, но на официальном CDN ROHM datasheet для BM92T36 нет. Для Switch Lite [iFixit](https://www.ifixit.com/Teardown/Nintendo+Switch+Lite+Teardown/126223) указывает ROHM `BM92T10MWV-Z`; его открытый datasheet добавлен в `datasheets/interfaces/` (см. [ADDITIONAL_PARTS.md](ADDITIONAL_PARTS.md)). В ремонтных материалах она описывается как USB-C/PD control IC. Публичный datasheet производителя именно для M92T36 не найден, поэтому нельзя надёжно приписывать эту маркировку конкретному vendor silicon или заявлять полную совместимость замен.

`BQ24193` — документированная TI микросхема зарядки одной Li-ion ячейки с NVDC power path, BATFET и USB OTG. Её функция подтверждена официальным datasheet, но точная установка на каждой ревизии Switch требует board-specific evidence. В Switch Lite также отмечается отсутствие P13USB, поэтому USB/display topology нельзя автоматически переносить с HAC на Lite.

Источники: [Mendmyi charging guide](https://mendmyi.com/blog/nintendo-switch-not-charging), [M92T36 HAC repair](https://www.tronicsfixforum.com/t/switch-wont-charge-or-turn-on-strange-issue-happened/1938), [M92T36 Lite repair](https://www.tronicsfixforum.com/t/m92t36-keeps-getting-shorted/6085), [OLED boardview discussion](https://www.badcaps.net/forum/document-software-archive/schematics-and-boardviews/3802690-nintendo-switch-oled-heg-cpu-01-boardwiew-and-photos), [BQ24193 datasheet](https://www.ti.com/lit/ds/symlink/bq24193.pdf).

## 6. Wi-Fi, Bluetooth и NFC

Для раннего Switch, Mariko, Lite и OLED hardware inventory указывает Broadcom `BCM4356XKUBG`. Публичный datasheet Cypress/Broadcom описывает BCM4356 как 5 GHz 802.11ac 2x2 с Bluetooth 4.1. Отдельного Nintendo TRM по radio subsystem не найдено.

NFC нельзя смешивать с BCM4356. В раннем правом Joy-Con iFixit идентифицирует `ST21NFCB`; для Lite hardware inventory указывает `NFCDDR A92089 19`. Точная NFC-маркировка для Mariko и OLED в открытых источниках не подтверждена. FCC-фото подтверждают наличие внутренней радиоаппаратуры, но закрытые parts lists и схемы не раскрыты.

Источники: [Switchbrew Hardware](https://switchbrew.org/wiki/Hardware), [BCM4356 datasheet copy](https://www.alldatasheet.com/datasheet-pdf/pdf/1018098/CYPRESS/BCM4356XKUBG.html), [iFixit Switch](https://www.ifixit.com/Teardown/Nintendo+Switch+Teardown/78263), [FCC HEG001](https://fccid.io/BKEHEG001), [Nintendo OLED specs](https://www.nintendo.com/en-gb/Hardware/Nintendo-Switch-Family/Nintendo-Switch-OLED-Model/Nintendo-Switch-OLED-Model-2000984.html).

## 7. Аудио

Ранний Switch и Lite имеют прямое teardown-подтверждение Realtek `ALC5639`. Switchbrew также перечисляет ALC5639 для Mariko и OLED. При этом полноценный открытый официальный Realtek datasheet/TRM для ALC5639 не найден: каталоги часто подменяют его близким ALC5640 или карточками продавцов. Поэтому ALC5640 не добавляется как будто это точный Switch-документ.

Открытая Nintendo schematic аудиотракта с net names, питанием, тактированием и номиналами обвязки не найдена. OLED teardown подтверждает изменение динамиков, но не раскрывает новый codec marking.

Источники: [iFixit Switch](https://www.ifixit.com/Teardown/Nintendo+Switch+Teardown/78263), [iFixit Lite](https://www.ifixit.com/Teardown/Nintendo+Switch+Lite+Teardown/126223), [Switchbrew Hardware](https://switchbrew.org/wiki/Hardware), [NVIDIA forum discussion](https://forums.developer.nvidia.com/t/jetson-alc5639-audio-codec-specs/33132).

## 8. Дисплей, OLED и touchscreen

Для ранней Switch TechInsights идентифицирует на отдельной display board сенсорный контроллер `FT9CJ`, вероятно относящийся к STM FingerTip. Открытого официального datasheet именно FT9CJ нет. Для OLED iFixit подтверждает Samsung-made OLED display и отдельный display power IC `S2DOS04`.

Официальные характеристики Nintendo подтверждают классы экранов: 6.2-inch LCD 1280×720 для обычной Switch, 5.5-inch LCD 1280×720 для Lite и 7-inch OLED 1280×720 для OLED Model. Номера панелей по платформам перечисляет [Switchbrew Hardware](https://switchbrew.org/wiki/Hardware): Innolux `P062CCA-AZ1` для ранней Switch, `P062CCA-AZ2` для Mariko, Innolux `ZJ055IA-27A` для Lite и Samsung `AMS699VC01` для OLED. Это идентификация панели, а не datasheet: публичных документов производителя на эти модули нет, touch-controller revisions и display-board schematics для большинства плат тоже не опубликованы.

Источники: [TechInsights Switch teardown](https://www.techinsights.com/blog/nintendo-switch-teardown), [iFixit LCD guide](https://www.ifixit.com/Guide/Nintendo+Switch+LCD+Replacement/117395), [iFixit OLED teardown](https://www.ifixit.com/News/53272/nintendo-switch-oled-teardown), [Nintendo specs](https://www.nintendo.com/us/gaming-systems/switch/tech-specs/), [FCC HEG001](https://fccid.io/BKEHEG001).

## 9. IMU, temperature и light sensors

Для раннего Switch iFixit указывает `TMP451` и `BH1603FVC`, а также вероятный `LSM6DS3H`. TechInsights отдельно сообщает top-mark `SH641`; полное orderable-сопоставление SH641 ↔ LSM6DS3H не считается окончательно доказанным.

Для раннего Joy-Con Andrews-Cooper идентифицирует IMU `IM-20600`; официальная страница TDK описывает близкий `ICM-20600` как 6-axis IMU. Для OLED iFixit подтверждает TDK-InvenSense IMU без точного part number. Для Lite точные IMU markings не найдены. Отдельный proximity IC в консоли не подтверждён; distance sensing относится к IR Motion Camera правого Joy-Con.

Источники: [iFixit Switch](https://www.ifixit.com/Teardown/Nintendo+Switch+Teardown/78263), [TechInsights](https://www.techinsights.com/blog/nintendo-switch-teardown), [TMP451](https://www.ti.com/product/TMP451), [BH1603FVC](https://www.rohm.com/products/sensors-mems/ambient-light-sensor-ics/analog-current-output/bh1603fvc-product), [Andrews-Cooper Joy-Con teardown](https://www.andrews-cooper.com/tech-talks/ac-teardowns-inside-the-nintendo-switch-joy-con), [TDK ICM-20600](https://product.tdk.com/en/search/sensor/mortion-inertial/imu/info?part_no=ICM-20600).

## 10. Game-card ASIC, MCU и картриджный интерфейс

Публичная hardware inventory указывает разные board markings для game-card ASIC: `B1633` для раннего Switch, `B1834` для Mariko, `B1921` для Lite и `B2049` для OLED. Это board/package markings, а не раскрытые коммерческие part numbers MegaChips или Macronix.

Switchbrew описывает Lotus3 как bridge ASIC между Tegra и game card. Физический интерфейс карты имеет 17 контактов, 25 MHz CLK, RCLK, CS#, 8-bit DAT7..0, VCC 3.1 V, 1.8 V I/O и proprietary SPI-like protocol. Для Lite также указана `STM32F038C6`, но не доказано, что этот MCU является game-card controller.

Официальной открытой datasheet/TRM B1633/B1834/B1921/B2049 или Lotus3 не найдено. Материалы, описывающие Lotus3 и архив `datasheet.7z`, относятся к leaked/reverse-engineering sources и требуют отдельной правовой проверки.

Источники: [Switchbrew Hardware](https://switchbrew.org/wiki/Hardware), [Switchbrew Lotus3](https://switchbrew.org/wiki/Lotus3), [Switchbrew Gamecard](https://switchbrew.org/wiki/Gamecard), [RetroReversing](https://www.retroreversing.com/switch-game-card-data-sheets), [Macronix custom ROM](https://www.macronix.com/CachePages/en-us-Product-ROM-default.aspx).

## 11. Boardview и reverse-engineered PCB files

Найдены и скачаны четыре user-hosted файла из публичной Sendspace-группы: слои `HAC-CPU-10`, `HAC-CPU-20`, отдельная версия `HAC-CPU-20 YiDianTong (Diode value)` и слой `HAC-EMMC01 SUB`. Это не Nintendo service manuals и не полные схемы: автор, версия платы, лицензия и chain of custody не указаны. Файлы сохранены в [`reference/boardviews/`](reference/boardviews/) с SHA-256 и исходными ссылками, чтобы их можно было сравнивать с другими копиями.

Для Switch Lite подтверждён отдельный reverse-engineered boardview uSoldering на [Internet Archive](https://archive.org/details/switch-lite-logic-board-boardview), с CC BY-SA 4.0 и описанной методикой по 2,444 фотографиям, 760 демонтированным компонентам и 1,917 проводникам. Полный ZIP в текущей сессии не добавлен: CDN отдал неполный архив, проверка `unzip -t` не прошла. Ссылку и статус оставил в [`reference/boardviews/README.md`](reference/boardviews/README.md).

Обсуждения GBAtemp про cracked XZZ boardviews и proprietary OBData не превращены в файлы: они дают полезный provenance lead, но не дают проверяемых прав на распространение. FCC-публикации для Lite, OLED и Joy-Con подтверждены как страницы/exhibits, однако прямые PDF-эндпоинты отвечают `403`, поэтому в репозитории остаются ссылки, а не выдуманные локальные копии.

## 12. Новые component documents и repair evidence

Добавлены публичная презентация Synacktiv [Fixing Nintendo Switch for Fun and Profit?](reference/Synacktiv_Fixing_Nintendo_Switch_for_Fun_and_Profit.pdf) и три новые компонентные копии: официальный [ROHM BD8316GWL](datasheets/display/ROHM_BD8316GWL_Datasheet.pdf), официальный [Infineon/Cypress CYW4356/CG8674](datasheets/wireless/Infineon_CYW4356_CG8674_Datasheet.pdf) и [SK hynix eMMC 5.1 catalog](datasheets/storage/SK_hynix_eMMC_5.1_Product_Catalog_2020.pdf). Synacktiv — не Nintendo service manual; CYW4356 — generic radio datasheet; SK hynix PDF — family catalog с relevant `H26M62002JPR`, но не Nintendo-specific BOM.

Точный Samsung `KLMxGxJENB-B041` eMMC Confidential PDF уже был в репозитории; поиск подтвердил, что новая найденная копия байт-в-байт совпадает, поэтому дубль не добавлялся. Аналогично BQ24072 и LD39020 уже присутствуют. По ALC5639, MAX77620/MAX77621 и S2DOS04 новых проверенных datasheet не найдено: есть только provenance/repair discussions и generic близкие документы, которые не выдаются за exact part.

Источники новых материалов: [Sendspace HAC group](https://www.sendspace.com/filegroup/%2BXRTDGT2a0vow%2BNHFEIORLv5UBi8QVaI), [uSoldering Lite boardview](https://usoldering.com/switch-lite/), [Synacktiv PDF](https://www.synacktiv.com/sites/default/files/2024-11/fixing_nintendo_switch.pdf), [CYW4356 official page](https://www.infineon.com/part/CYW4356), [BD8316GWL official PDF](https://fscdn.rohm.com/en/products/databook/datasheet/ic/power/switching_regulator/bd8316gwl-e.pdf), [SK hynix eMMC catalog mirror](https://netlist.com/wp-content/uploads/2023/06/SK-Hynix_Managed-NAND_eMMC.pdf).

Второй проход дал три новые PCB-ревизии из [XZZPCB-ImHex](https://github.com/slimeinacloak/XZZPCB-ImHex/tree/main/Example%20PCB%20Files/Switch%20Boards): `HAD-CPU-10`, `HDH-CPU-02` и `HEG-CPU-01`. Их добавил в [`reference/boardviews/`](reference/boardviews/); совпавшие HAC-файлы не дублировал. Отдельно добавлен публичный [Joy-Con PCB layout PDF](reference/JoyCon_PCB_Layout_and_Test_Points.pdf) и три оригинальных dock dump-файла Switchbrew в [`reference/firmware/dock/`](reference/firmware/dock/).

Дисплейный проход дал отдельный внешний пакет в [`reference/display/`](reference/display/). Добавлены reseller-hosted candidate approval sheet `AUO A062EAN01.0` для 6.2-inch 1280×720 4-lane MIPI панели и generic `FocalTech FT5x06` datasheet только для контекста touch-controller family. Уже существующие в библиотеке TPS61162A/TPS61163A и ST FingerTip documents повторно не добавлялись. Найдены внешние exact-Switch источники по FT9CJ, LCD/backlight test points, OLED/Lite diode maps, FPC connectors и dock video path; прямые ссылки и ограничения собраны в [display source index](reference/display/).

Отдельный внешний OLED-проход не нашёл настоящего Samsung `AMS699VC01` datasheet или exact `S2DOS04` datasheet. Нашёл и добавил public FCC HEG001 internal-photo exhibit `5337295`, а также официальные generic TI AMOLED references `TPS65632` и `TPS65137A EVM`. Официальный Molex `5033004310` подтвердил механику вероятного 43-pin HEG-001 FPC-коннектора, но manufacturer drawing в этой сессии не скачался и оставлен ссылкой. Samsung Confidential phone schematics с блоком `S2DOS04` найдены как provenance leads, но не копируются и не распространяются; они не являются Switch-документами.

Широкий exact-part проход дал ещё несколько внешних datasheet-пополнений без копирования дубликатов: официальные `TPS62150` и `TPS62130A` для dock buck-сравнения, а также Infineon `AN214872` для уже подтверждённого `CYW20734`. В библиотеке уже были `MAX8969`, `MAX77812`, `BD2242G`, `TLV62568`, `TMP451`, `BH1603FVC`, `CYW20734`, `ST21NFCD` и `BM92T30`, поэтому их повторно не добавлял. По `TCR2EE48`, `AMS699VC01`, `S2DOS04`, `FT9CJ`, `RTD2172N`, `ALC5639` и `NFCBEA B123D6` внешние ссылки/part-number leads собраны, но полных авторитетных datasheet для точного Switch suffix по-прежнему нет.

Следующий узкий проход закрыл три полезных пробела. Добавлен Toshiba family PDF для `TCR2EE48`: он подтверждает fixed 4.8 V/200 mA, ESV/SOT-553, pinout и top marking `4N8`; Switch-specific placement остаётся repair evidence на left-Joy-Con rail, а не доказанным OLED-panel rail. Добавлен официальный TI `SLVA774` по `TPS65633` VELVDD/VELVSS current conditions, но TI E2E прямо подтверждает, что restricted `TPS65633B/BK` datasheet публично недоступен. Добавлен official ROHM `BM92T10MWV` PDF для Switch Lite USB-C PD marking `BM92T10MWV-Z`; exact `-Z/-ZE2` lifecycle и Lite teardown mapping сохранены отдельно.

По отдельному китайскому/азиатскому поиску новых технических утечек `S2DOS04` или `AMS699VC01` не найдено. Найдены только рыночные и ремонтные источники: китайский Taobao listing группирует markings `SOD04`, `PF3I` и `ZBL` как Switch OLED replacement ICs, Partob на китайском языке отдельно продаёт `PF3I Light Control IC`, а японская публичная listing показывает маркировку `AMS699VC01-0` на Samsung-labeled flex, одновременно снимая гарантию на оригинальность и работоспособность. Эти материалы добавлены только как low-confidence provenance leads; datasheet, pinout или доказательство `SOD04 = S2DOS04` из них не выводится. Закрытые аккаунтные разделы, CAPTCHA и непубличные файлы не обходились.

Проверка похожих панелей дала полезный отрицательный результат. Внешняя таблица `hekate` сопоставляет оригинальную `AMS699VC01-0 Rev 2.5` с raw ID `[50] 9B [20]` и enum `0x2050`. В том же 7-inch OLED/Aula bucket есть только replacement-class `SUPER7 OLED` `[E0] 01 [20]` и `SUPER7 OLED HD` `[E1] 01 [20]`; это совпадение класса/размера, но другой vendor-ID и без доказанной совместимости. Samsung `AMS692YT01`, `AMS667XX01`, `AMSA26ZP01` похожи только по префиксу `AMS`: это панели других размеров и разрешений, поэтому общий DDIC, init sequence или pinout не подтверждаются. Аналогов с опубликованным `AMS699VC01` datasheet не найдено.

Важно: `Dimasick-git` — автор репозитория. Его собственные `switch-oled-panel-lvl3` и `switch-oled-refresh-rate` не копировались, не зеркалились и не выдавались за внешние источники. В отчёте они учитываются только как уже имеющаяся работа автора, а не как новая находка.

Найдены сильные, но пока не скачанные leaked leads по Game Card/Lotus3: `Lotus3ver10_Mar16.pdf`, `Lotus3Ver11_Mar22.pdf`, `Lotus3Ver12_Mar28.pdf`, `MX23L0009ver000-Dec10.pdf`, `Lotus3_Riliability_ITEM_160201.pdf` и `Lotus3_Reliablility_Report_Tentative.pdf`. 4PDA direct endpoints в текущей сессии ответили `404/403`, поэтому я не создавал пустые или HTML-файлы с расширением PDF. Отдельно оставлены [Switchbrew Lotus3](https://switchbrew.org/wiki/Lotus3) и [RetroReversing leak index](https://www.retroreversing.com/switch-game-card-data-sheets) как provenance; это самые перспективные кандидаты для следующего прохода.

Также найдены Fixmyapp repair PDFs по основной плате и доку, но GBAtemp direct endpoints отвечают `403`; они зафиксированы как ссылки, а не добавлены обходом. Публичные XZZ/GBAtemp/Badcaps наборы содержат `OBData/OBDQ`, OLED/Lite/HAD values и конфигурации FlexBV, но cracked/premium-only вложения не забирались. Если пользователь предоставит такие архивы или авторизованный доступ, их можно будет проверить локально как данные и сопоставить с добавленными `.pcb`.

## Итог поиска

Приватная библиотека теперь дополнительно покрывает Erista, Mariko/Endurance, Lite и OLED reverse-engineered PCB layers, публичные оригинальные dock firmware dumps, Joy-Con layout/test points, отдельную repair-презентацию и документы по CYW4356, BD8316GWL, UT6J3TCR и H26M eMMC. Самые сильные неинтегрированные leads остаются для Lotus3/Game Card leaked PDFs, OLED/Lite OBData и Fixmyapp repair PDFs; их доступность и provenance требуют отдельной проверки.

При этом не найдено единого публичного полного Nintendo Switch TRM, production BOM, service schematic или boardview для всех ревизий. Самые большие пробелы остаются для Nintendo-specific Tegra T214 documentation, M92T36 datasheet, ALC5639 datasheet, FT9CJ datasheet, точных OLED/Lite display modules, revision-specific LPDDR mappings и официальных B1633/B1834/B1921/B2049 datasheets. Эти пробелы сохранены явно, чтобы каталог не создавал ложного впечатления полноты.
