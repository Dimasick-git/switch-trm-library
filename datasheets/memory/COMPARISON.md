# Сравнение новых документов памяти

Проверка выполнена после fast-forward до коммита `fc24be4` в основной ветке. Все перечисленные PDF проходят `pdfinfo`; SHA-256 указаны для исключения повторной загрузки одного и того же файла.

| Файл | Part number / семейство | Объём и интерфейс | Связь со Switch | Статус |
|---|---|---|---|---|
| `Samsung_K4U6E3S4AA_MGCL_LPDDR4X_Datasheet.pdf` | `K4U6E3S4AA-MGCL` | 16 Gb LPDDR4X, 200-FBGA 10×15, `Rev. 1.0`, Oct. 2018 | Exact suffix-specific document для Samsung `K4U6E3S4AA-MGCL`, который указывается для OLED/Lite; не смешивать с `MGCR` | **exact suffix document**, Samsung document; SHA-256 `a8bcd7caa00b3b85c49eaaee05dce020427d88d910f490976b969da6f96fb05a` |
| `Samsung_K4U6E3S4AA_MGCR_LPDDR4X_Datasheet.pdf` | `K4U6E3S4AA-MGCR` | 16 Gb LPDDR4X, 200-FBGA 10×15, 4266 Mbps (`CR`) | Близкий документ для `K4U6E3S4AA-MGCL`, который указан для Lite/OLED; базовый номер совпадает, speed suffix отличается | **family/near**, не exact `MGCL`; Samsung document |
| `Micron_MT53D512M32D2DS_053_WTD_LPDDR4X_Datasheet.pdf` | `MT53D512M32D2DS-053:WT:D` family | 8/16/32 Gb variants, LPDDR4/LPDDR4X, 200-ball | Полезен для Micron 1y/1z/1a вариантов, но в нём нет доказательства конкретной платы или exact marking Switch | **family**, Micron document |
| `Micron_MT53E512M32D1_Z42M_LPDDR4X_Datasheet.pdf` | `MT53E512M32D1` / z42m family | 16/32 Gb LPDDR4/LPDDR4X, варианты `WT:B`/`IT:B`, speed `-046` | Reference для Micron LPDDR4X generation; не exact Switch marking | **family**, Micron document |
| `Micron_MT53D1024M32D4DT_046_WT_LPDDR4X_Datasheet.pdf` | `MT53D1024M32D4DT-046-WT:D` | x32 LPDDR4/LPDDR4X, 32 Gb-class D4 die family, 200-ball DT, 4266 Mbps | Новый package/revision variant; полезен для Micron 1y/1z/1a comparison, но не exact Switch marking | **family**, Micron document |
| `SK_hynix_LPDDR_Products_List_2021.pdf` | H9HCNNN/H54G product list | 16/32/64 Gb, 200-ball, до 4266 Mbps | Подтверждает семейства и варианты SK hynix, но не содержит точную строку `H9HCNNNBPUMLHR-NLE` | **catalog/near**, не exact datasheet |
| `INMYS_LPDDR4_Part_Number_Reference_2026.pdf` | `H9HCNNNBPUMLHR-NLE/-NME/-NMI` | 2 GB, LPDDR4, 200-ball; 3200/3733 Mbps; −25…85/−40…95 °C | Прямо содержит exact Hynix string и suffix matrix, но является exported catalog/reference, не SK hynix individual datasheet | **exact identification reference** |
| `Samsung_K4F6E3S4HM_MGCJ_LPDDR4_Datasheet.pdf` | `K4F6E3S4HM-MGCJ` | 16 Gb LPDDR4 | Samsung LPDDR4 family reference; не exact ранний `K4F6E304HB-MGCH` | **family/near** |
| `Micron_MT53B512M32D2NP_062_WTC_LPDDR4_Datasheet.pdf` | `MT53B512M32D2NP-062:WT:C` | 16 Gb LPDDR4, 200-WFBGA | Exact part number из одного из публичных Switch hardware inventories | **exact marking / distributor PDF** |

## Проверка дубликатов

- Удалён байт-в-байт дубликат `Samsung_KLMBG2JENB_B041_eMMC_Datasheet.pdf`; в каталоге оставлен canonical `Samsung_KLMxGxJENB_B041_eMMC_Datasheet.pdf`. SHA-256 сохранённого PDF: `7f70c6a5324b88786a00763ecd19c270c8cd853d6f2225a7d2ddbe802b74804d`.
- Новые LPDDR-файлы имеют разные SHA-256 и разные содержательные документы.
- Ветка содержит отдельные документы для `K4U6E3S4AA-MGCL` и `K4U6E3S4AA-MGCR`: это разные revision/speed-suffix документы, а не дубликаты. Документы `MT53D...`, `MT53E...` и SK hynix catalog также не заменяют exact-документы для других part number.

## Практический вывод по ревизиям

- **Erista/HAC-001:** exact официальный PDF для Samsung `K4F6E304HB-MGCH` всё ещё не скачан из рабочего зеркала; найденная Arrow-ссылка известна, но endpoint не отдаёт файл в текущей среде.
- **Mariko/Lite/OLED:** exact `K4U6E3S4AA-MGCL` теперь добавлен отдельно (`Rev. 1.0, Oct. 2018`); `K4U6E3S4AA-MGCR` (`Rev. 0.0, Oct. 2019`) остаётся отдельным near/family документом с другой редакцией и speed suffix. Параметры `MGCR` нельзя автоматически приписывать `MGCL`.
- **Micron:** `MT53B512M32D2NP-062:WT:C` — exact part document, а `MT53D...`/`MT53E...` — полезные family documents для анализа других DRAM IDs.
- **SK hynix:** INMYS reference теперь подтверждает exact `H9HCNNNBPUMLHR-NLE` и suffix matrix; отдельный официальный SK hynix datasheet всё ещё не найден.
