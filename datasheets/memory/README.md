# LPDDR4 / LPDDR4X

Здесь хранятся реальные PDF-документы по мобильной памяти, сопоставленной с Nintendo Switch.

- [Samsung K4F6E3S4HM-MGCJ](Samsung_K4F6E3S4HM_MGCJ_LPDDR4_Datasheet.pdf) — 16 Gb LPDDR4 SDRAM, семейный документ. Он полезен для сравнения с ранними Samsung LPDDR4, но не является точным документом для `K4F6E304HB-MGCH` и `K4U6E3S4AM-MGCJ`.
- [Micron MT53B512M32D2NP-062-WT:C](Micron_MT53B512M32D2NP_062_WTC_LPDDR4_Datasheet.pdf) — 16 Gbit LPDDR4, 200-WFBGA, точный part number из списка Micron-вариантов раннего Switch; PDF-копия дистрибьютора, не официальный Micron-hosted файл.
- [SK hynix LPDDR Products List](SK_hynix_LPDDR_Products_List_2021.pdf) — действительный 5-страничный каталог SK hynix с вариантами LPDDR4/LPDDR4X. Он содержит ближайшие H9HCNNN/H54G-позиции (16/32/64 Gb, 200-ball, до 4266 Mbps), но скачанная копия не содержит точную строку `H9HCNNNBPUMLHR-NLE`; этот файл не выдаётся за exact datasheet.

## Варианты suffix у SK hynix

В найденных family-документах суффиксы не взаимозаменяемы. Для `H9HCNNN8KUMLHR` вариант `-NLE` означает LPDDR4 3200, 200-ball, −25…85 °C, а `-NME` — LPDDR4 3733 при том же температурном диапазоне. Для LPDDR4X `H9HCNNNCPMMLHR-NME` означает 32 Gb, 3733, −25…85 °C, а `-NMI` — тот же speed grade и диапазон −40…95 °C. Полные найденные технические PDFs для этих SKU помечены `SK hynix Confidential`, поэтому они не добавлены в репозиторий; значения сохранены здесь как результат идентификации вариантов, а не как разрешение использовать один suffix вместо другого.

Точные открытые PDF для `K4F6E304HB-MGCH`, `K4U6E3S4AM-MGCJ` и `H9HCNNNBPUMLHR-NLE` не удалось подтвердить. Для SK hynix найден только product-list PDF через рабочее зеркало; поиск exact-строки в скачанном файле отрицательный. Карточки продавцов, confidential-файлы и документы на близкие part number сюда не выдаются за точные datasheet.

## Варианты Micron WT/IT и package suffix

В Micron-партномере записи `WTB`, `WTC`, `WTD`, `WTE` обычно являются склеенными вариантами `WT:B`, `WT:C`, `WT:D`, `WT:E`: `WT` — диапазон −25…85 °C, последняя буква — design revision. `IT:B` использует диапазон −40…95 °C и revision B. Это не следует путать с speed grade `-062` (625 ps), `-053` (535 ps) и `-046` (468 ps). Отдельный код корпуса также значим: например, `DS/DT/NP/NQ` — 200-ball WFBGA/VFBGA, а в другой Micron family `ZW/FW/NZ/HJ` обозначают другие корпуса.

Полные Micron PDFs с таблицами `WT:B`, `WT:D` и другими revision были найдены и локально проверены, но в них прямо напечатано `Micron Confidential and Proprietary`; поэтому они не добавлены в библиотеку. В каталог попадают только открытые документы без такой отметки.
