# Очередь поиска Switch-документации

Дата обновления: 16 декабря 2026 года.

## Первый приоритет

| Позиция | Платформы | Текущий статус | Следующая проверка |
|---|---|---|---|
| MAX77620AEWJ/HEWJ, MAX77621AEWI | HAC, HAD | Exact datasheet закрыт производителем или не найден публично | NVIDIA Jetson, Analog Devices, дата-код и package suffix |
| M92T36/BM92T36 | HAC и связанные ревизии | Exact PDF не найден | Ревизии BM92Txx, ROHM product archive, repair evidence |
| BM92T17, BM92T55, BD92B17 | Original Dock и OLED Dock | Exact PDF не найден | ROHM и старые каталоги, HDK/EVB application notes |
| ALC5639 | HAC/HAD | Exact datasheet найден: Rev. 0.9961, 133 страницы | Добавлена точная PDF-копия; сверить package/date-code конкретной партии |
| FT9CJ/FTM3BD56 | HAC/HAD/HDH/HEG | Exact vendor PDF не найден | TechInsights, FocalTech archive, 43-pin assembly |
| AMS699VC01 | HEG | Exact panel datasheet не найден | Samsung Display, panel EDID/DDIC и FPC/connector evidence |
| S2DOS04 | HEG-сопоставление | Есть только service-schematic context | Samsung exact electrical datasheet и package marking |
| RTD2172N, RTL8154B | HEG Dock | Exact PDF не найден | Realtek и repair/manual catalog |
| STM32P411/STM32P411-like marking | Платы контроллеров | Exact ST part number не подтверждён | Сверка top marking и ST family archives |

## Следующий поиск

- [ ] Отсутствующая официальная ревизия Tegra X1 TRM DP-07225-001 v1.0: v1.3p и черновик Alpha/Beta уже сохранены в `trm/tegra-x1/`; ссылка NVIDIA на v1.0 возвращает 404. Искать только заново опубликованную или разрешённую к использованию копию.
- [ ] Nintendo-specific SoC ODNX02-A2 / ODNX10-A1 family documents.
- [ ] Полный exact electrical/timing datasheet `K4F6E304HB-MGCH`: Switch marking подтверждена, краткая product specification исключена как неподходящая.
- [ ] Exact LPDDR4X: K4U6E3S4AM-MGCJ.
- [ ] Exact LPDDR4X: найден документ `K4U6E3S4AA-MGCL` с явной конфиденциальной оговоркой Samsung; не копировать и не распространять без письменного разрешения. `MGCR` хранится отдельно и не заменяет его. Также проверить Micron/Hynix suffixes.
- [ ] Lotus3 и game-card ASIC: B1633, B1834, B1921, B2049.
- [ ] eMMC/e-NAND package и revision suffix для всех HAC/HAD/HDH/HEG партий.
- [ ] Dock MCU, RTD2172N, RTL8154B, USB-PD и Ethernet BOM по revisions.
- [ ] Joy-Con и Pro Controller MCU/sensor/charging documents.

Для SK hynix `H9HCNNNBPUMLHR` suffix-поиск ведётся раздельно: `-NLE` — LPDDR4-3200, `-NME` — LPDDR4-3733, `-NLI/-NMI` — industrial −40…95 °C. `-NME` пока не подтверждён как заводская память Nintendo Switch; repair replacement и aftermarket upgrade не смешиваются с OEM factory parts.

## Правила добавления файла

1. Источник должен иметь техническое содержимое и проверяемый origin.
2. Exact и family/candidate/reference должны храниться отдельно.
3. Перед переименованием сверяются PDF metadata, cover text, SHA-256 и номер редакции.
4. Повторный документ в другой редакции сохраняется только если revision влияет на электрические параметры.
5. Карточки продавцов, изображения и неполные HTML не считаются datasheet.

## Результаты продолженного поиска от 16 декабря 2026 года

- Найден exact datasheet `Realtek ALC5639` Rev. 0.9961, 133 страницы. Добавлен в репозиторий; титульная страница и SHA-256 проверены.
- Проверена 2-страничная Samsung product specification `K4F6E304HB-MGCH`: exact part number, 16 Gb LPDDR4, x32, 3200 Mbps, 200FBGA, 1.1 V. Документ исключён из каталога, поскольку это краткая product specification без полного набора electrical/timing tables; TechInsights, iFixit и Switchbrew независимо подтверждают применение детали в ранней HAC.
- Найденные CYW4356/CG8674 и PI3USB30532 кандидаты имеют байт-в-байт совпадение с уже сохранёнными PDF в библиотеке и не добавляются повторно.
- Проверены Ariat-Tech и Y-IC кандидаты для MAX77620AEWJ/MAX77621AEWI. Это распечатанные товарные карточки без vendor datasheet, поэтому они не добавлены в библиотеку.
- Repair-архив `shinyquagsire23/switch-repair-docs` подтверждает M92T36 в KiCad-схеме, но не содержит его manufacturer datasheet.
- Повторные exact-PDF поиска для M92T36, BM92T17, BM92T55, MAX77620AEWJ, MAX77621AEWI, BD92B17, RTD2172N, RTL8154B, S2DOS04, AMS699VC01 и FT9CJ не дали проверяемого vendor PDF.
- Дополнительно проверены Common Crawl, Wayback CDX, Yandex/Bing/Yahoo/Brave, GitLab и новые GitHub repository-каталоги. Новых exact-текстовых PDF-captures не найдено.
- Репозиторий `DavidWise01/the-switch` является live teardown/spec edition и не содержит PDF-документов или ссылок на missing exact datasheets.
- GBAtemp найден как independent repair evidence по M92T36 и S2DOS04. Он подтверждает public маркировку и board-context, но не является source для exact manufacturer datasheet.
- Проверены публичные GitHub-поиски для M92T36, MAX77620AEWJ, BD92B17, AMS699VC01 и S2DOS04. Exact vendor PDF не обнаружен.
- Найден [публичный inventory Switchbrew](https://github.com/backupbrew/switchbrew): подтверждены ODNX02-A2, ODNX10-A1, Samsung memory, MAX77620AEWJ, ALC5639 и game-card markings B1633/B1834/B1921.
- Найден [публичный repair schematic M92T36](https://github.com/shinyquagsire23/switch-repair-docs): файл содержит компонент на USB-C/controller участке и детальную KiCad-схему, но не является datasheet.
- Найден каталог [Lotus3/MXIC game-card datasheets](https://github.com/RetroReversing/retroReversing/blob/master/pages/leaks/SwitchDataSheets.md). Схема хранит названия Lotus3, MX23J/16/32/64/128/256 и Lapis ROM документов, но публичные файлы не проверены как официальные manufacturer releases и не добавлены.
- Проверены официальные vendor-направления Analog Devices, ROHM, Realtek и Samsung Display. Для перечисленных exact-позиций документация требует NDA, снята с публикации или не подтверждена публичной карточкой производителя.
- Дополнительные exact-поиски для P062CCA, H26M62002JPR, KLMBG2JETD-B041 и MX23J32GL0 в индексах GitHub не дали нового проверяемого PDF.
- Публичный coreboot SPD-манифест перечисляет `K4U6E3S4AA-MGCL` и `K4U6E3S4AA-MGCR` с одним `spd-1.hex`; это конфигурационная кросс-ссылка, а не datasheet и не подтверждение одинакового speed grade или применения в Switch.
- В поиске OLED-разъёма найден `SebasKitten/SonySwitchUp`, файл `OLED_connector_pinout.md` прямо обозначен как `full/NDA edition` и ссылается на `NDA/T214`-данные. Его схемы и маркировки не используются и не копируются; это не открытая документация для библиотеки.
- При проверке ROHM BM92T10/17/50 официальный домен вернул HTTP 403 на страницы datasheet; содержимое не получено, поэтому это не подтверждает наличие или отсутствие exact PDF для BM92T17. Ограничение не обходилось.
- PDF Samsung `K4U6E3S4AA-MGCL` присутствует в репозитории и содержит конфиденциальную оговорку; наличие файла не является разрешением на распространение без письменного разрешения Samsung.
- Новый GitHub-поиск точных обозначений `K4U6E3S4AM-MGCJ`, `K4F6E304HB-MGCH`, `ODNX02-A2` и `ODNX10-A1` вывел на BOM, прошивочные конфигурации и hardware inventory, но не на технический datasheet производителя; новых PDF не добавлено.
- Поиск `P062CCA-AZ1` и `STM32P411` не выявил нового exact datasheet. Для `MX23J32GL0` индекс GitHub вывел только на материал, помеченный как leak; его не открывали, не скачивали и не использовали.
- Дополнительный поиск по индексируемому коду GitHub для `K4F6E304HB-MGCH`, `K4U6E3S4AM-MGCJ`, `ODNX02-A2`, `MAX77620AEWJ` и `BM92T17` снова выявил только hardware inventory, firmware model/config и драйверные references, но не новый exact manufacturer datasheet. Это не исключает неиндексируемые PDF. Закрытые, NDA- и leak-материалы не открывались и не скачивались.
- Поиск по `FT9CJ`/`FTM3BD56`, `MAX77621AEWI`, `RTD2172N`, `AMS699VC01`, `BM92T55` и `BD92B17` не выявил нового datasheet. Найдена открытая реализация эмуляции `FTM3BD56` в [yellows8/tegra_qemu](https://github.com/yellows8/tegra_qemu/blob/tegra/hw/input/ftm3bd56.c), но GitHub показывает лицензию `NOASSERTION`; код не копировался и не включался в библиотеку, это не vendor datasheet.
- Найдена ссылка на официальный [Analog Devices MAX77620 datasheet PDF](https://www.analog.com/media/en/technical-documentation/data-sheets/MAX77620.pdf). Прямой запрос завершился тайм-аутом; содержимое, revision, package/suffix coverage и условия перепубликации не проверены. Пока учитывается только как источник-кандидат, PDF не скачан и в библиотеку не добавлен.
- Поиск также показал стороннюю карточку Ariat-Tech, рекламирующую `MAX77620AEWJ+T Datasheet PDF`. Страница потребовала пройти security check; проверку не обходил, PDF не открывал и не скачивал. Это не подтверждённая копия и не подтверждение права на распространение.
- По точному `MAX77621AEWI+T` поисковая выдача показывает страницы дистрибьюторов и сторонние `PDF`-листинги, но официальный файл не подтверждён; страница Mouser вернула Access Denied. По `ODNX10-A1` выдача показала teardown-материалы и пользовательский Scribd-документ о ремонте, а не TRM/datasheet. Сторонние копии не скачивались из-за непроверенного origin и прав на распространение.
- Проверка файлов репозитория: отдельные exact PDF для `MAX77620/21` и `ODNX10-A1` не найдены; PDF `Samsung K4U6E3S4AA-MGCL` присутствует и содержит явное ограничение передачи/копирования. Это подтверждает ограничение в самом документе, но не доказывает наличие подписанного NDA. Внешний публичный `SonySwitchUp`-источник маркирует OLED-разъёмный документ как `full/NDA edition` и упоминает `NDA/T214`: это подтверждает маркировку источника, но не подлинность или объём договора. В репозитории есть две Samsung service schematics по `S2DOS04`; это не exact datasheet, и их наличие само по себе NDA не доказывает.
- `Raydium RM67295` отмечен как кандидатный reference; точный публичный поиск не подтвердил связь с Nintendo Switch, а общие teardown-результаты не идентифицируют этот IC. Документ содержит прямые ограничения на распространение и преобразование без разрешения Raydium и требует обработки по NDA; в репозитории оставлена только запись о статусе, сам PDF не добавлен.
- По `H9HCNNNBPUMLHR-NLE` выдача показала сторонний PDF-результат с названием `200ball FBGA Specification 16Gb LPDDR4` и точной маркировкой в сниппете, размещённый на `14469692.s21i.faiusr.com`. Поиск на официальном домене SK hynix результата не дал; сам документ не проверен, происхождение и права не подтверждены. Не считать его официальным datasheet и не добавлять до проверки источника и условий распространения.
- Проверен `edatasheets/edatasheets.github.io`, commit `323471635536ddeaba4a9fcc44d316ccbcf2eec0`: это проект спецификации machine-readable Electronic Datasheet (JSON Schema), а не архив PDF. В репозитории 0 PDF и только демонстрационные JSON; exact Switch-маркировок и Nintendo references нет. Добавлять в библиотеку нечего.
