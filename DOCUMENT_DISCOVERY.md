# Document discovery

Этот файл содержит результаты проверки публичной технической документации по Nintendo Switch и связанным аппаратным узлам. Подтверждённым считается совпадение маркировки детали с teardown, hardware inventory или документом производителя. Семейный datasheet или близкая модель отмечаются отдельно и не выдаются за exact part.

## 1. SoC и TRM

Для раннего Switch используются обозначения `ODNX02-A2`, связанные с Tegra X1/T210; для Mariko, Lite и OLED встречается `ODNX10-A1`. В каталоге лежат две редакции Tegra X1 TRM `DP07225001`: `v1.3p` и ранний draft с обозначениями `ALPHA/BETA`. Они описывают семейство Tegra X1, а не отдельную Nintendo-спецификацию кристалла.

В каталог также включены документы Arm, на которые ссылается глава `Design for Debugging` Tegra X1: CoreSight SoC-400, Trace Memory Controller, System Trace Macrocell и PFT. Эти документы используются как reference для соответствующих IP-блоков.

## 2. Память

Для ранней платформы подтверждены Samsung `K4F6E304HB-MGCH`, SK hynix `H9HCNNNBPUMLHR-NLE` и Micron `MT53B512M32D2NP-062-WTC` как варианты 2 GB LPDDR4 на микросхему. Для Mariko и Lite используется Samsung `K4U6E3S4AM-MGCJ`; для OLED hardware inventory указывает Samsung `K4U6E3S4AA-MGCL`, а отдельные разборки также показывают Micron-варианты.

В каталоге собраны Samsung, SK hynix и Micron family documents. Exact part, семейный документ и part-number reference разделены в `datasheets/memory/README.md` и `datasheets/memory/COMPARISON.md`.

## 3. Storage

Для ранней платформы встречаются Toshiba `THGBMHG8C2LBL` и Samsung `KLMBG2JENB-B041`; для Mariko — SK hynix `H26M62002JPR`; для Lite — Samsung `KLMBG2JETD-B041`; для OLED — Samsung `KLMCG4JETD-B041`. В каталоге есть соответствующие family/product-list документы и отдельные part references.

## 4. Power

Основные найденные узлы: `BQ24193`, `MAX77812`, `MAX17050`, `MAX77620/MAX77621`, `RP602Z330C`, `TLV62130A`, `TLV62150A`, `TLV62568P`, `BD2242G`, `TCR2EE48` и другие LDO/DC-DC компоненты. Для `MAX77812` и `BQ24193` доступны полноценные vendor datasheet; для `MAX77620/MAX77621` отдельная открытая документация по Nintendo-вариантам не подтверждена.

## 5. USB-C, PD и display path

Маркировка `M92T36` подтверждена repair evidence для нескольких ревизий. Для Lite в каталоге есть datasheet `BM92T10MWV-Z`; exact public datasheet для `M92T36` не найден. В display path добавлены `PI3USB30532`, `STDP2550`, `RTD2171U`, `TPS65632`, `TPS65137A`, `TPS65633` references и связанные connector documents.

## 6. Wireless, NFC и sensors

В каталог включены документы для `BCM4356/CYW4356`, `CYW20734`, `ST21NFCB`, `ST21NFCD`, `TMP451`, `BH1603FVC`, `BH1730FVC`, `LSM6DS3H` и `ICM-20600`. Кандидатные идентификации помечены в соответствующих индексах и не смешиваются с точными совпадениями.

## 7. Audio

Hardware inventory указывает Realtek `ALC5639`. Exact datasheet Rev. 0.9961 найден и добавлен в [`datasheets/audio/`](datasheets/audio/). Близкие файлы ALC5640/ALC5645 не выдаются за другую модель и не используются как точная спецификация ALC5639.

## 8. Game card

Для game-card ASIC встречаются Nintendo markings `B1633`, `B1834`, `B1921` и `B2049`, а также обозначение Lotus3. Публичный exact datasheet/TRM по этим ASIC не подтверждён. В Switch Lite teardown дополнительно указана candidate marking `B1913 GCBRG HAC STD T1056719A1`, но её manufacturer и точный part number не подтверждены. В `datasheets/gamecard/README.md` собраны доступные reference links и границы подтверждения.

## 10. Boardview и PCB references

В `reference/boardviews/` собраны слои для `HAC-CPU-10`, `HAC-CPU-20`, `HAC-EMMC01 SUB`, `HAD-CPU-10`, `HDH-CPU-02` и `HEG-CPU-01`. В `reference/` также находятся Joy-Con layout/test points, dock firmware references и display index. Для каждого бинарного файла сохраняется SHA-256; совпадающие копии не добавляются.

## 10a. CPU power-state software interface

Добавлен ARM `Power State Coordination Interface Platform Design Document`, `DEN 0022D`, revision D / PSCI 1.1. Он описывает стандартные SMC/HVC-интерфейсы и состояния для CPU idle, CPU_ON/OFF, secondary boot, system shutdown/reset и suspend. Это полезный software reference при разборе power-management стека Cortex-A53/A57, но не доказательство конкретной реализации NVIDIA Tegra X1 или Nintendo Switch и не описание PMIC rails.

Дополнительно проверены три последних файла из Google Drive. `W25Q128JW` добавлен как generic 1.8 V SPI-NOR reference; его PDF metadata ошибочно называет `W25Q32JW`, а технический текст — `W25Q128JW`, и exact Switch mapping не подтверждён. `602-7R375-0000-D00` добавлен отдельно как NVIDIA TK1 Compact Development Module schematic: он полезен для сравнения power-tree, AS3722/AS3728 и TK1 I/O, но не является Tegra X1/Switch schematic. `AirJet Mini Product Card` исключён как нерелевантный документ по стороннему охлаждающему модулю.

Следующая семёрка из Google Drive дала только одно новое Switch-relevant пополнение: официальный onsemi `NSR05F40` datasheet для 40 V/500 mA Schottky в DSN2/0402, который уже был связан repair-источниками с LCD-bias узлом вокруг `BD8316GWL`. `tpd2e1b06.pdf`, `fixing_nintendo_switch.pdf` и `Tegra-X1-whitepaper-v1.0.pdf` совпали с файлами каталога по SHA-256. `A700000012409076.pdf` — более старая RP602x revision; в каталоге уже есть более свежая редакция EA-353-251006, поэтому старую копию не дублировал. `MCZ1210AD221` — distributor-generated Hongda page, не оригинальный TDK datasheet, поэтому не добавлен. `p579520-DG-09693-001_v0.91.pdf` — Jetson Xavier NX module design guide, не Switch/Tegra X1 документ; сохранён только как Drive lead без копирования.

## 10. Display references

В display index собраны `AUO A062EAN01.0`, `FT5x06`, `ST FingerTip`, `AMS699VC01` marking references, OLED PMIC references и FPC connector information. Полные публичные datasheet для `Innolux P062CCA-AZ1/AZ2`, `Samsung AMS699VC01`, exact `FT9CJ` и `S2DOS04` не подтверждены.

Повторная проверка исходников `Metis` обнаружила более точные обозначения touch-контроллера: комментарий драйвера прямо называет `FTM4CD60DA1BE` и `FTM4CD50TA1BE` контроллерами сенсорного экрана Nintendo Switch семейства ST FingerTip. Это board/software evidence для двух order-code-like вариантов и уточнение старой записи `FT9CJ`/`FTM3BD56`, но не заменяет проверенный vendor datasheet: публичного PDF именно для этих двух suffix не найдено. В библиотеке уже есть только семейный ST FingerTip Data Brief, поэтому новый файл не добавлялся.

## 11. Правило проверки новых файлов

Каждый новый PDF проходит четыре проверки: валидность PDF, part number и технический текст, SHA-256 против всего каталога и проверка на повторяющиеся family/revision documents. HTML-страницы, карточки продавцов и неполные загрузки не добавляются как datasheet.

Пользовательский файл `NVIDIA Orin Series TRM DP-10508-002_v1.2` (29.09.2023, 8783 страницы) добавлен в отдельный `trm/nvidia-orin/` как cross-reference. Полный текст не содержит прямых упоминаний `Tegra X1`, `T210`, `Erista`, `Nintendo` или `Switch`, поэтому он не считается новым Switch TRM. Его полезность — в публичных описаниях NVIDIA SMMU, BPMP, CCPLEX, Host Controller, MIPI CSI и Display Controller для сравнительного анализа; offsets, reset values, clocks, power domains и GPU-блоки Orin нельзя переносить на Tegra X1.

## Итог

Каталог покрывает Erista, Mariko, Lite и OLED, а также Joy-Con, Pro Controller и dock-related components. Основные оставшиеся пробелы: Nintendo-specific Tegra variants, `M92T36`, `FT9CJ`, `S2DOS04`, точные OLED/Lite display modules, revision-specific LPDDR mappings и официальные game-card ASIC documents.
