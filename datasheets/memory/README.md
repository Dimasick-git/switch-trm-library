# LPDDR4 / LPDDR4X

Здесь хранятся реальные PDF-документы по мобильной памяти, сопоставленной с Nintendo Switch.

- [Samsung K4F6E3S4HM-MGCJ](Samsung_K4F6E3S4HM_MGCJ_LPDDR4_Datasheet.pdf) — 16 Gb LPDDR4 SDRAM, семейный документ. Он полезен для сравнения с ранними Samsung LPDDR4, но не является точным документом для `K4F6E304HB-MGCH` и `K4U6E3S4AM-MGCJ`.
- **Samsung K4U6E3S4AA-MGCL.** Exact suffix PDF присутствует в репозитории, но содержит ограничения Samsung на разглашение и копирование. Он помечен как **Restricted** и не должен распространяться без письменного разрешения Samsung.
- [Samsung K4U6E3S4AA-MGCR](Samsung_K4U6E3S4AA_MGCR_LPDDR4X_Datasheet.pdf) — 16 Gb LPDDR4X SDRAM, 200-FBGA 10×15, `Rev. 0.0, Oct. 2019`, 107 страниц, на каждой странице `Samsung document`. Это отдельный документ на суффикс `MGCR`, а не замена `MGCL`: у них общий базовый номер, но разные speed code.
- [Samsung K4UBE3D4AA-MGCL](Samsung_K4UBE3D4AA_MGCL_LPDDR4X_Datasheet.pdf) — настоящий 107-страничный Samsung LPDDR4X DDP datasheet, Rev. 1.0 / Oct. 2018, 32 Gb DDP, 200-FBGA 10×15, x32, 4266 Mbps. Это семейный/near документ для ветки Samsung LPDDR4X `AA`, не exact Switch marking.
- [Samsung K4U6E3S4AB-MGCL](Samsung_K4U6E3S4AB_MGCL_LPDDR4X_Datasheet.pdf) — настоящий 108-страничный Samsung LPDDR4X datasheet, `Rev. 1.0, Jul. 2021`, 16 Gb, 200-FBGA 10×15. Документ содержит exact ordering suffix `K4U6E3S4AB-MGCL`, электрические параметры, timing, mode registers и ballout; он относится к ветке `AB`, а не заменяет `AA` или `AM`.
- [Micron 200b Z00M non-automotive LPDDR4/LPDDR4X family](Micron_200b_Z00M_NonAutomotive_LPDDR4_LPDDR4X_Datasheet.pdf) — настоящий 305-страничный Micron PDF, Rev. I / 02/2021, для `MT53E256M16D1` и `MT53E256M32D2`, 200-ball DS/FW, speed -053/-046, WT/IT и revision :B. Это Z00M family reference, не exact Switch NP part.
- [Micron MT53B512M32D2NP-062-WT:C](Micron_MT53B512M32D2NP_062_WTC_LPDDR4_Datasheet.pdf) — 16 Gbit LPDDR4, 200-WFBGA, точный part number из списка Micron-вариантов раннего Switch; PDF-копия дистрибьютора, не официальный Micron-hosted файл.
- [INMYS LPDDR4 part-number reference](INMYS_LPDDR4_Part_Number_Reference_2026.pdf) — 14-страничный PDF-справочник, экспортированный 27 октября 2026 года. В таблице прямо указаны `H9HCNNNBPUMLHR-NLE` (2 GB, LPDDR4, 3200 Mbps, 200-ball, −25…85 °C), `-NME` (3733 Mbps) и `-NMI` (3733 Mbps, −40…95 °C). Это part-number reference/catalog, не официальный SK hynix individual datasheet.
- [SK hynix H9HCNNNBKUMLXR-NEE/NEI LPDDR4 datasheet](SK_hynix_H9HCNNNBKUMLXR_NEE_NEI_LPDDR4_Datasheet.pdf) — настоящий 251-страничный consumer PDF, Rev. 1.0 / Apr. 2020; exact ordering rows `H9HCNNNBKUMLXR-NEE` (16 Gb, LPDDR4-4266, 200-ball, −25…85 °C) и `-NEI` (−40…95 °C). Это exact NEE/NEI family document, но не proof конкретной Switch платы.
- [SK hynix H54G56CYRBX247 LPDDR4/LPDDR4X](SK_hynix_H54G56CYRBX247_LPDDR4_LPDDR4X_Datasheet.pdf) — настоящий 321-страничный Rev. 1.5 / Jul. 2022 document, exact `H54G56CYRBX247`: 4 GB, 2CH 2CS, LPDDR4/LPDDR4X-4266, 200-ball FBGA, −25…85 °C.
- [SK hynix H9HCNNN8KUMLHR-NxE LPDDR4 datasheet](SK_hynix_H9HCNNN8KUMLHR_NxE_LPDDR4_Datasheet.pdf) — настоящий 215-страничный Rev. 0.1 / Dec. 2015 family PDF для 8 Gb LPDDR4, 200-ball FBGA; ordering table содержит exact `H9HCNNN8KUMLHR-NLE` (3200 Mbps, −25…85 °C) и `-NME` (3733 Mbps). Это отдельная 8 Gb family ветка и не exact 16 Gb `H9HCNNNBPUMLHR`.
- [SK hynix H9HCNNNBPUMLHR-NxE/NxI LPDDR4 datasheet](SK_hynix_H9HCNNNBPUMLHR_NxE_NxI_LPDDR4_Datasheet.pdf) — 215-страничный family PDF `Rev. 1.1 / Sep. 2016`, 16 Gb LPDDR4, 200-ball FBGA. В официальной ordering table прямо указаны `H9HCNNNBPUMLHR-NLE` (DDR4-3200, −25…85 °C), `-NME` (DDR4-3733, −25…85 °C), `-NLI` и `-NMI` (−40…95 °C). Exact NLE теперь подтверждён datasheet’ом, но файл является общим `NxE/NxI` документом и содержит пометку `SK hynix Confidential`.
- [SK hynix LPDDR Products List](SK_hynix_LPDDR_Products_List_2021.pdf) — действительный 5-страничный каталог SK hynix с вариантами LPDDR4/LPDDR4X. В нём прямо присутствуют `H9HCNNNCPMMLXR-NEE/NEI` (32 Gb, 4 GB, 200-ball, 4266 Mbps), `H9HCNNNBKMMLXR-NEE/NEI` (16 Gb, 2 GB, 200-ball, 4266 Mbps), а также `CPUMLXR-NEE/NEI` и `BKUMLXR-NEE/NEI`; это product-list/reference, не individual datasheet.
- [SK hynix H54G46CYRBX267](SK_hynix_H54G46CYRBX267_LPDDR4_LPDDR4X_Datasheet.pdf) — настоящий 321-страничный документ SK hynix, Rev. 1.5 / Jul. 2022, с exact ordering row `H54G46CYRBX267`: 2 GB, LPDDR4/LPDDR4X, 2CH 1CS, 4266 Mbps, 200-ball FBGA, −25…85 °C. PDF содержит полный register, timing, electrical и ballout материал. SHA-256: `160b0853e603944c88d6044360fef2530dd60ed45aa1810d51286cc0d1cd2ea6`. Это exact vendor datasheet для H54G46CYRBX267; связь с конкретной платой Switch проверяется отдельно.
- [Micron MT53D512M32D2DS-053 WT:D](Micron_MT53D512M32D2DS_053_WTD_LPDDR4X_Datasheet.pdf) — 304-страничный Micron LPDDR4/LPDDR4X family PDF с 8/16/32 Gb вариантами; document family reference, не exact Switch part.
- [Micron MT53E512M32D1 / z42m](Micron_MT53E512M32D1_Z42M_LPDDR4X_Datasheet.pdf) — 296-страничный family PDF с WT/IT и package/speed variant tables; не exact Switch part.
- [Micron MT53D1024M32D4DT-046-WT:D](Micron_MT53D1024M32D4DT_046_WT_LPDDR4X_Datasheet.pdf) — 300-страничный 200-ball x32 LPDDR4/LPDDR4X family PDF, package `DT`, speed `-046`, temperature/revision `WT:D`; отдельный документ от DS/NP family, не exact Switch marking.
- [Micron PCN-33294 exact WT:E evidence](../../reference/memory/Micron_PCN_33294_MT53E512M32D2NP_046_WTE_Replacement.pdf) — 1-страничный Micron Product Change Notification от 25.06.2019. В таблице прямо указано `MT53B512M32D2NP-062 WT:C` → `MT53E512M32D2NP-046 WT:E`. Это evidence для exact ordering part и replacement relation, а не datasheet или доказательство полного Z11N technical identity.
- [Micron 200b Z11M automotive LPDDR4/LPDDR4X family](Micron_200b_Z11M_Automotive_LPDDR4_LPDDR4X_Family_Datasheet.pdf) — настоящий 306-страничный Micron family datasheet, Rev. H, 01/2021. Он покрывает `MT53D512M16D1`, `MT53D512M32D2` и `MT53D1024M32D4` в корпусах `DS`, а также их pinout, timing, electrical characteristics и ordering table. Это Z11M/`MT53D` family reference, не exact OLED `MT53E512M32D2NP-046 WT:E`.
- [Micron PCN-34164 Z11N EOL evidence](../../reference/memory/Micron_PCN_34164_Z11N_LPDDR4_EOL.pdf) — настоящий 1-страничный PCN от 06.05.2021. Он прямо называет затронутое семейство `LPDDR4 (Z11N) 556b, 432b, and 200b`, перечисляет `MT53E512M32D2NP-046 WT:E` и соседние NP/WT:E позиции. Это manufacturer reference для Z11N identity и lifecycle, не technical datasheet.

Полная сверка новых файлов, хешей, дубликатов и статусов находится в [COMPARISON.md](COMPARISON.md).

## LPDDR4X: что означает суффикс `MGC…`

В документе Samsung на `K4U6E3S4AA-MGCR` есть собственный декодер part number. Он разбирает `K4U6E3S4AA-MGCR` так: `K4` — Samsung, `U` — LPDDR4X SDRAM, `6E` — плотность и организация, `3S` — организация 2 канала ×16, `4` — revision, `AA` — поколение, затем `M` — Mobile DRAM, `G` — температурный диапазон `Tc = −25…85 °C` (стандартный), и последние два символа — speed code. В таблице ordering information для `MGCR` указано `CR: 0.468 ns`, то есть PC 4266 Mbps.

Отсюда практический вывод для каталога: `K4U6E3S4AA-MGCL` и `K4U6E3S4AA-MGCR` относятся к одному базовому 16 Gb LPDDR4X part family, но имеют разные speed code и отдельные документы. Параметры `MGCR` нельзя переносить на `MGCL`; применяйте каждый документ только в пределах его суффикса и условий разрешённого использования.

В [сгенерированном SPD-манифесте coreboot](https://raw.githubusercontent.com/MrChromebox/coreboot/MrChromebox-2609/spd/lp4x/set-1/parts_spd_manifest.generated.txt) оба обозначения — `K4U6E3S4AA-MGCL` и `K4U6E3S4AA-MGCR` — привязаны к `spd-1.hex` в одном наборе. Это только кросс-ссылка на конфигурацию памяти в другом проекте: она не является datasheet, не подтверждает одинаковые параметры speed grade и не доказывает применение этой SPD-конфигурации в Nintendo Switch.

## Варианты suffix у SK hynix

В найденных family-документах суффиксы не взаимозаменяемы. Новый документ прямо показывает для `H9HCNNNBPUMLHR`: `-NLE` — LPDDR4 3200, 200-ball, −25…85 °C; `-NME` — LPDDR4 3733 при том же температурном диапазоне; `-NLI` и `-NMI` — варианты −40…95 °C. Для LPDDR4X `H9HCNNNCPMMLHR-NME` означает 32 Gb, 3733, −25…85 °C, а `-NMI` — тот же speed grade и диапазон −40…95 °C. Суффиксы нужно считать отдельными вариантами, даже когда они присутствуют в одном family PDF.

Exact Switch marking `K4F6E304HB-MGCH` подтверждена TechInsights, iFixit и Switchbrew Hardware как ранняя HAC-память: две микросхемы по 2 GB LPDDR4. Публичный краткий Samsung product sheet с exact part number найден, но его Arrow-hosted PDF не удалось получить валидным файлом в текущей проверке, поэтому он не добавлен в каталог; seller-card не используется как замена. Для `K4U6E3S4AM-MGCJ` точный документ по-прежнему не подтверждён. Для `H9HCNNNBPUMLHR-NLE` есть exact-строка в SK hynix family datasheet; это не NLE-only документ, но он прямо содержит ordering row с его speed и температурой. INMYS reference остаётся отдельным каталогом/справочником и не заменяет технический PDF.

## Варианты Micron WT/IT и package suffix

В Micron-партномере записи `WTB`, `WTC`, `WTD`, `WTE` обычно являются склеенными вариантами `WT:B`, `WT:C`, `WT:D`, `WT:E`: `WT` — диапазон −25…85 °C, последняя буква — design revision. `IT:B` использует диапазон −40…95 °C и revision B. Это не следует путать с speed grade `-062` (625 ps), `-053` (535 ps) и `-046` (468 ps). Отдельный код корпуса также значим: например, `DS/DT/NP/NQ` — 200-ball WFBGA/VFBGA, а в другой Micron family `ZW/FW/NZ/HJ` обозначают другие корпуса.

Полные Micron PDFs с таблицами `WT:B`, `WT:D` и другими revision были найдены и проверены. В них прямо напечатано `Micron document`, поэтому в каталоге они находятся как копии PDF с явной пометкой, а не как открытые документы производителя: [MT53D512M32D2DS-053 WT:D](Micron_MT53D512M32D2DS_053_WTD_LPDDR4X_Datasheet.pdf) и [family z42m](Micron_MT53E512M32D1_Z42M_LPDDR4X_Datasheet.pdf). Ни один из них не является точным документом на `MT53B512M32D2NP-062-WTC` из ранней Switch.

## Варианты DRAM по платформам (DramId)

Системное ПО определяет установленную память по значению `DramId` из фьюза `FUSE_RESERVED_ODM4` и по нему выбирает таблицы тренировки памяти (PCV). Полный список значений с историей по версиям прошивки приведён на странице [Switchbrew SMC](https://switchbrew.org/wiki/SMC) (раздел GetConfig, ConfigItem DramId); описание фьюза — на [Switchbrew Fuses](https://switchbrew.org/wiki/Fuses). Ниже сводка по текущим значениям: какие производители и поколения техпроцесса памяти предусмотрены для каждой платформы. Объём 4 GB, если не указано иное. Значения 7 и 16 сейчас зарезервированы.

| Платформа | Samsung | SK hynix | Micron |
|---|---|---|---|
| Erista Icosa (HAC-001) | 0; 4 (6 GB) | 1 | 2 |
| Mariko Iowa (HAC-001(-01)) | 8; 9 (8 GB); 17 (1y); 18 (1y, 8 GB); 20 (1z) | 10; 3 (1y); 29 (1a) | 11; 25 (1y); 32 (1a) |
| Mariko Hoag (Lite) | 12; 13 (8 GB); 19 (1y); 21 (1z); 23 (1y, 8 GB) | 14; 5 (1y); 30 (1a) | 15; 26 (1y); 33 (1a) |
| Mariko Aula (OLED) | 22 (1z); 24 (1y); 28 (1y, 8 GB) | 6 (1y); 31 (1a) | 27 (1y); 34 (1a) |

Что из этого следует для каталога:

- Для всех трёх платформ Mariko, включая OLED, предусмотрена память Samsung, SK hynix и Micron. Поэтому указание Switchbrew Hardware на Samsung `K4U6E3S4AA-MGCL` в OLED и сообщение iFixit о Micron LPDDR4 в OLED не противоречат друг другу: это разные партии одной модели.
- Таблица называет производителя, поколение техпроцесса (1y/1z/1a) и объём, но не точный part number. Конкретная маркировка чипа по-прежнему проверяется по плате.
- Значения 3, 5 и 6 до прошивок 10.2.0, 11.0.1 и 12.1.0 соответственно обозначали память отладочных плат Erista Copper; на текущих версиях это Hynix 1y для Iowa, Hoag и Aula.
