# Сравнение новых документов памяти

Проверка выполнена после fast-forward до коммита `24ea2d7` в основной ветке; после этого добавлен Samsung AB. Все перечисленные PDF проходят `pdfinfo`; SHA-256 указаны для исключения повторной загрузки одного и того же файла.

| Файл | Part number / семейство | Объём и интерфейс | Связь со Switch | Статус |
|---|---|---|---|---|
| `Samsung_K4U6E3S4AA_MGCL_LPDDR4X_Datasheet.pdf` | `K4U6E3S4AA-MGCL` | Exact suffix документ присутствует в репозитории | Точное обозначение из списка OLED/Lite; документ содержит ограничения Samsung на разглашение и копирование | **Restricted**; не распространять без письменного разрешения |
| `Samsung_K4U6E3S4AA_MGCR_LPDDR4X_Datasheet.pdf` | `K4U6E3S4AA-MGCR` | 16 Gb LPDDR4X, 200-FBGA 10×15, 4266 Mbps (`CR`) | Близкий документ для `K4U6E3S4AA-MGCL`, который указан для Lite/OLED; базовый номер совпадает, speed suffix отличается | **family/near**, не exact `MGCL`; Samsung document |
| `Samsung_K4UBE3D4AA_MGCL_LPDDR4X_Datasheet.pdf` | `K4UBE3D4AA-MGCL` | 32 Gb DDP LPDDR4X, 200-FBGA 10×15, x32, 4266 Mbps; Rev. 1.0 / Oct. 2018 | Samsung LPDDR4X AA-generation family/near reference; not exact Switch marking | **family/near**, Samsung document |
| `Samsung_K4U6E3S4AB_MGCL_LPDDR4X_Datasheet.pdf` | `K4U6E3S4AB-MGCL` | 16 Gb LPDDR4X, 200-FBGA 10×15, 16 Gb; Rev. 1.0 / Jul. 2021 | Exact Samsung AB suffix document; Switch-board association remains marking evidence, not asserted from PDF alone | **exact vendor datasheet**; SHA-256 `e4701a826f70bd756f412725c9273bd87beadf376cb2c9ab9de1419879f2a13a` |
| `Micron_MT53D512M32D2DS_053_WTD_LPDDR4X_Datasheet.pdf` | `MT53D512M32D2DS-053:WT:D` family | 8/16/32 Gb variants, LPDDR4/LPDDR4X, 200-ball | Полезен для Micron 1y/1z/1a вариантов, но в нём нет доказательства конкретной платы или exact marking Switch | **family**, Micron document |
| `Micron_MT53E512M32D1_Z42M_LPDDR4X_Datasheet.pdf` | `MT53E512M32D1` / z42m family | 16/32 Gb LPDDR4/LPDDR4X, варианты `WT:B`/`IT:B`, speed `-046` | Reference для Micron LPDDR4X generation; не exact Switch marking | **family**, Micron document |
| `Micron_MT53D1024M32D4DT_046_WT_LPDDR4X_Datasheet.pdf` | `MT53D1024M32D4DT-046-WT:D` | x32 LPDDR4/LPDDR4X, 32 Gb-class D4 die family, 200-ball DT, 4266 Mbps | Новый package/revision variant; полезен для Micron 1y/1z/1a comparison, но не exact Switch marking | **family**, Micron document |
| `SK_hynix_H9HCNNN8KUMLHR_NxE_LPDDR4_Datasheet.pdf` | `H9HCNNN8KUMLHR-NLE/-NME` | 8 Gb LPDDR4, 200-ball FBGA; 3200/3733 Mbps; −25…85 °C; Rev. 0.1 / Dec. 2015 | Separate 8 Gb SK hynix family useful for early LPDDR4 comparison; not exact Switch board proof | **exact marking / family datasheet**, `SK hynix Confidential`; SHA-256 `22d54e740aeb2d7f1dd9916dee666bf1e5d6f8bb0f4b75d1758847492441b6ce` |
| `SK_hynix_LPDDR_Products_List_2021.pdf` | H9HCNNN/H54G product list | 16/32 Gb, 200-ball, до 4266 Mbps | Прямо подтверждает `CPMMLXR-NEE/NEI`, `BKMMLXR-NEE/NEI`, `CPUMLXR-NEE/NEI` и `BKUMLXR-NEE/NEI` | **catalog/reference**, не individual datasheet |
| `INMYS_LPDDR4_Part_Number_Reference_2026.pdf` | `H9HCNNNBPUMLHR-NLE/-NME/-NMI` | 2 GB, LPDDR4, 200-ball; 3200/3733 Mbps; −25…85/−40…95 °C | Прямо содержит exact Hynix string и suffix matrix, но является exported catalog/reference, не SK hynix individual datasheet | **exact identification reference** |
| `SK_hynix_H9HCNNNBPUMLHR_NxE_NxI_LPDDR4_Datasheet.pdf` | `H9HCNNNBPUMLHR-NxE/NxI`, включая exact `-NLE` | 16 Gb LPDDR4, 200-ball FBGA; `-NLE` = DDR4-3200, −25…85 °C; `-NME` = DDR4-3733, −25…85 °C; `-NLI/-NMI` = −40…95 °C | Exact NLE ordering row прямо напечатана в SK hynix family document; это reference для Switch DRAM identification, но не доказательство конкретной платы | **exact marking / family datasheet**, `SK hynix Confidential`; SHA-256 `1b44d335515a4a1fe92e69206960ebb5a3678b6c4290961dabd7064f09470f9c` |
| `SK_hynix_H54G46CYRBX267_LPDDR4_LPDDR4X_Datasheet.pdf` | Exact `H54G46CYRBX267` | 2 GB, 2CH 1CS, LPDDR4/LPDDR4X, 4266 Mbps, 200-ball FBGA, −25…85 °C | Exact ordering row и полный register/timing/electrical/ballout материал; Switch-board placement не заявляется | **exact vendor datasheet**, `SK hynix Confidential`; SHA-256 `160b0853e603944c88d6044360fef2530dd60ed45aa1810d51286cc0d1cd2ea6` |
| `Samsung_K4F6E3S4HM_MGCJ_LPDDR4_Datasheet.pdf` | `K4F6E3S4HM-MGCJ` | 16 Gb LPDDR4 | Samsung LPDDR4 family reference; не exact ранний `K4F6E304HB-MGCH` | **family/near** |
| `Micron_200b_Z00M_NonAutomotive_LPDDR4_LPDDR4X_Datasheet.pdf` | `MT53E256M16D1` / `MT53E256M32D2`, Z00M | 4/8 Gb, 200-ball DS/FW, LPDDR4/LPDDR4X, -053/-046, WT/IT, :B | Micron Z00M family reference for legacy 200-ball parts; not exact Switch NP marking | **family**, Micron document; SHA-256 `371a3798e4efedbddc1dfbceb3d120b1c1b7ce7846b93e29a576a90fe9379515` |
| `Micron_MT53B512M32D2NP_062_WTC_LPDDR4_Datasheet.pdf` | `MT53B512M32D2NP-062:WT:C` | 16 Gb LPDDR4, 200-WFBGA | Exact part number из одного из публичных Switch hardware inventories | **exact marking / distributor PDF** |

## Проверка дубликатов

- Удалён байт-в-байт дубликат `Samsung_KLMBG2JENB_B041_eMMC_Datasheet.pdf`; в каталоге оставлен canonical `Samsung_KLMxGxJENB_B041_eMMC_Datasheet.pdf`. SHA-256 сохранённого PDF: `7f70c6a5324b88786a00763ecd19c270c8cd853d6f2225a7d2ddbe802b74804d`.
- Новые LPDDR-файлы имеют разные SHA-256 и разные содержательные документы.
- Exact PDF `K4U6E3S4AA-MGCL` присутствует в репозитории и помечен как **Restricted** из-за ограничений на распространение. Новый SK hynix PDF содержит exact `H9HCNNNBPUMLHR-NLE` в ordering table, но является общим `NxE/NxI` family document с пометкой `SK hynix Confidential`; `MGCR`, `MT53D...`, `MT53E...` и остальные catalog/reference документы остаются отдельными.

## Практический вывод по ревизиям

- **Erista/HAC-001:** exact официальный PDF для Samsung `K4F6E304HB-MGCH` не включён в репозиторий; найденная Arrow-ссылка не подтверждает доступность самого файла.
- **Mariko/Lite/OLED:** exact `K4U6E3S4AA-MGCL` PDF присутствует в репозитории, но имеет конфиденциальную оговорку и помечен как **Restricted**. `MGCR` остаётся отдельным near/family документом и не заменяет `MGCL`.
- **Micron:** `MT53B512M32D2NP-062:WT:C` — exact part document, а `MT53D...`/`MT53E...` — полезные family documents для анализа других DRAM IDs.
- **SK hynix:** exact `H9HCNNNBPUMLHR-NLE` подтверждён строкой ordering information в family datasheet `NxE/NxI`; отдельного NLE-only PDF не найдено. `-NLE` нельзя смешивать с `-NME`, `-NLI` или `-NMI`.
