# Каталог компонентов и источников

Расширенный результат поиска по всем основным категориям вынесен в [DOCUMENT_DISCOVERY.md](DOCUMENT_DISCOVERY.md). Там отдельно разобраны Tegra/TRM, LPDDR, eMMC, питание, USB-C, wireless/NFC, аудио, дисплей, сенсоры и game-card.

Каталог охватывает основные узлы и маркировки, опубликованные в аппаратном справочнике Switch. Он не является полным BOM: пассивные элементы, все разъёмы, Joy-Con, док-станции и часть вспомогательных сенсоров требуют отдельной идентификации. Для ревизий HAC-001, Mariko, Lite и OLED состав компонентов различается, поэтому каждый документ привязан к конкретному part number или помечен как семейный/кандидатный. Сверка выполнена по [Switchbrew Hardware](https://switchbrew.org/wiki/Hardware), а общие характеристики моделей — по [Nintendo technical specifications](https://www.nintendo.com/us/gaming-systems/switch/tech-specs/).

## Недавно добавленные PDF

В каталог добавлены реальные PDF-файлы, которые скачиваются и открываются локально:

- [Samsung K4F6E3S4HM-MGCJ LPDDR4](datasheets/memory/Samsung_K4F6E3S4HM_MGCJ_LPDDR4_Datasheet.pdf) — 16 Gb LPDDR4 SDRAM, семейный документ для сопоставления с LPDDR4-компонентами ранней Switch. Источник-копия: [NXP community attachment](https://community.nxp.com/pwmxy87654/attachments/pwmxy87654/imx-processors/178542/1/K4F6E3S4HM-MGCJ_200F_10x15_R10.pdf). Это не точный K4F6E304HB-MGCH и не точный K4U6E3S4AM-MGCJ.
- [Samsung KLMxGxJENB-B041 eMMC](datasheets/storage/Samsung_KLMBG2JENB_B041_eMMC_Datasheet.pdf) — 28-страничный документ Samsung для семейства eMMC 5.1, в котором присутствует part-family ранней Switch. Источник-копия: [TI E2E attachment](https://e2e.ti.com/cfs-file/__key/communityserver-discussions-components-files/791/KLMxGxJENB_2D00_B041_2800_eMMC5.1-1ynm-based-e_5F00_MMC_2900_1.0.pdf).
- [Samsung JETD-B041 eMMC family](datasheets/storage/Samsung_JETD_B041_eMMC_Family_Datasheet.pdf) — семейный 28-страничный документ для 32/64 GB JETD-B041 вариантов, включая семейство Lite/OLED. Источник-копия: [UUgear mirror](https://www.uugear.com/doc/datasheet/KLMAG1JETD-B041.pdf).
- [Micron MT53B512M32D2NP-062-WT:C LPDDR4](datasheets/memory/Micron_MT53B512M32D2NP_062_WTC_LPDDR4_Datasheet.pdf) — 3-страничный PDF с точной маркировкой Micron из аппаратного перечня раннего Switch. Источник-копия: [DiGi Electronics PDF](https://pdf.digi-electronics.com/pdf/1638/MT53B512M32D2NP062WTC-datasheet.pdf).
- [SK hynix LPDDR Products List](datasheets/memory/SK_hynix_LPDDR_Products_List_2021.pdf) — скачанный 5-страничный PDF с маркировками ближайшего семейства H9HCNNN/H54G, плотностями 16/32/64 Gb, 200-ball и скоростями до 4266 Mbps. В проверенной копии нет точной `H9HCNNNBPUMLHR-NLE`, поэтому документ обозначен как family/nearby, а не exact datasheet. Источник-копия: [SK hynix product-list PDF mirror](https://suntsu.com/wp-content/uploads/2026/09/H9HCNNNCPMMLXR-NEE_Datasheet.pdf).
- **SK hynix suffix matrix.** В найденных H9HCNNN family PDFs `-NLE` и `-NME` различаются speed grade (3200 против 3733 для 8Gb LPDDR4), а `H9HCNNNCPMMLHR-NME` и `-NMI` имеют одинаковые 3733, но разные temperature grade (−25…85 °C против −40…95 °C). Эти полные PDFs явно помечены `SK hynix Confidential` и не копируются в библиотеку; сводка вариантов записана в [README памяти](datasheets/memory/README.md), чтобы не смешивать suffix в один part number.
- **Micron WT/IT suffix matrix.** В проверенном Micron ordering chart `WT` означает −25…85 °C, `IT` — −40…95 °C, а `:A/:B/:C/:D/:E` — design revision. Поэтому `WTB/WTC/WTD/WTE` в каталогах обычно являются сокращённой записью `WT:B/WT:C/WT:D/WT:E`, а не отдельными LPDDR-поколениями. Speed grades `-062/-053/-046` и package codes `DS/DT/NP/NQ` или `ZW/FW/NZ/HJ` идут отдельными полями. Источники: [Micron WTD family PDF](https://community.nxp.com/pwmxy87654/attachments/pwmxy87654/imx-processors/162633/1/MT53D512M32D2DS-053%20WTD.pdf), [Micron WT:B family PDF](https://e2e.ti.com/cfs-file/__key/communityserver-discussions-components-files/791/z42m_5F00_embedded_5F00_lpddr4x_5F00_lpddr4_2D00_3077590.pdf). Оба файла проверены как PDF, но явно помечены `Micron Confidential and Proprietary` и поэтому не добавлены локально.
- [Toshiba THGBMHG8C2LBAIL eMMC](datasheets/storage/Toshiba_FAB_eMMC_Product_List.pdf) — скачанный 3-страничный Toshiba e-MMC product-list PDF; таблица прямо содержит `THGBMHG8C2LBAIL`, 32 GB, 15 nm, JEDEC 5.1 и 153-FBGA 11.5×13 mm. Это family/product-list, а не отдельный индивидуальный TRM. Источник-копия: [Toshiba FAB eMMC PDF mirror](https://www.mouser.lt/datasheet/2/408/Toshiba_FAB_eMMC_Web-963994.pdf).
- [Panasonic ERBRD2R00X micro-fuse](datasheets/power/Panasonic_ERBRD2R00X_USB-C_Fuse_Datasheet.pdf) — 8-страничный datasheet производителя для серии ERB RD/RE/RG; точный MPN ERBRD2R00X соответствует дистрибьюторскому SKU P15123CT-ND, который ремонтный справочник связывает с USB-C protection Switch. Это не доказательство маркировки корпуса.
- [ROHM BM92T30MWV USB-PD controller](datasheets/interfaces/ROHM_BM92T30MWV_USB-PD_Controller_Datasheet.pdf) — точная модель на титульной странице, Rev. 001, 30 Jul. 2015, 31 страниц; публичная копия размещена на Mouser. Она не подтверждает совпадение с отдельными маркировками BM92T36/M92T36.
- [ST FingerTip family data brief](datasheets/display/ST_FingerTip_Family_Data_Brief_Candidate_for_FT9CJ.pdf) — официальный 5-страничный brief семейства, DocID028206 Rev. 1. Документ не называет FT9CJ или FTM3BD56 и хранится только как кандидат, не exact datasheet.

Страницы-карточки продавцов и HTML, сохранённые под расширением PDF, не добавляются. Для M92T36, ALC5639, FT9CJ, B1633/B1834/B1921/B2049 и точного K4U6E3S4AM-MGCJ открытый проверяемый datasheet PDF пока не найден.

## Узлы с добавленными PDF

1. **SoC NVIDIA Tegra X1 — ODNX02-A2 / ODNX10-A1.** В репозитории уже лежат две локальные копии публичных TRM Tegra X1. Дополнительно сохранён [семейный datasheet NVIDIA](datasheets/tegra/NVIDIA_Tegra_X1_Family_Datasheet.pdf). В нём указаны другие коммерческие обозначения Tegra X1, а не Nintendo ODNX02-A2/ODNX10-A1; используйте его как общий reference, не как точную спецификацию Switch silicon. [Оригинал PDF](https://cdck-file-uploads-global.s3.dualstack.us-west-2.amazonaws.com/nvidia/original/2X/1/1eecf66463f700c4515bfe091b2a0f6527d13571.pdf). Также сохранён официальный [whitepaper NVIDIA Tegra X1 v1.0](datasheets/tegra/NVIDIA_Tegra_X1_Whitepaper_v1.0.pdf), Jan. 2015, 41 страница: обзор CPU, GPU Maxwell и видеоконвейера. [PDF NVIDIA](https://images.nvidia.com/content/pdf/tegra/Tegra-X1-whitepaper-v1.0.pdf). Открытые TRM Arm на Cortex-A57 и GIC-400 лежат в [`trm/arm/`](trm/arm/).

2. **Wi-Fi/Bluetooth Broadcom BCM4356XKUBG.** Добавлен [datasheet CYW4356](datasheets/wireless/Broadcom_BCM4356XKUBG_CYW4356_Datasheet.pdf). В таблице Broadcom/Cypress для этого варианта указана маркировка BCM4356XKUBG; документ Rev. D помечен ADVANCE. [PDF-копия DigiKey](https://media.digikey.com/pdf/Data%20Sheets/Cypress%20PDFs/CYW4356_RevD_Nov14%2C2016.pdf).

3. **eMMC SK hynix H26M62002JPR, Switch Mariko.** Добавлена [семейная спецификация e-NAND](datasheets/storage/SKHynix_H26M62002JPR_eMMC_Datasheet.pdf), Rev. 1.0, Sep. 2017. В перечне моделей прямо присутствует H26M62002JPR как 32 GB, корпус 153-FBGA. [Страница архива и PDF](https://datasheet4u.com/datasheets/Hynix/H26M62002JPR/1568185).

4. **Secondary PMIC MAX77812EWB.** Добавлен [официальный datasheet MAX77812](datasheets/power/Analog_MAX77812_Datasheet.pdf), Rev. 12, Oct. 2022; ordering table включает MAX77812EWB+T. Суффикс +T — вариант упаковки/поставки. [PDF Analog Devices](https://www.analog.com/media/en/technical-documentation/data-sheets/max77812.pdf).

5. **FCC-фото HAC-001.** Это не TRM/datasheet, а вспомогательный документ для сверки платы и модулей. Он доступен в публичной записи [FCC ID BKEHAC001](https://fccid.io/BKEHAC001/Internal-Photos/Internal-photos-3239267); внутри PDF есть отметка «Nintendo Confidential», хотя в карточке FCC указано, что документ опубликован и не имеет активного срока конфиденциальности.

## Семейные документы и ограничения

6. **LCD Innolux P062CCA-AZ1 / P062CCA-AZ2.** Точный публичный datasheet/TRM панели не подтверждён. Switchbrew указывает AZ1 для обычной модели и AZ2 для Mariko, но найденные LCD PDF относились к другим панелям. Никакой похожий экран не добавлен вместо нужного.

7. **Samsung eMMC KLMBG2JENB-B041, ранняя HAC.** Найдена семейная спецификация Samsung eMMC 5.1, в таблицах которой прямо указан KLMBG2JENB-B041, 32 GB. PDF размещён как вложение обсуждения [TI E2E](https://e2e.ti.com/support/processors-group/processors/f/processors-forum/673003/linux-am5728-custom-board-emmc-issue), сам файл помечен «SAMSUNG CONFIDENTIAL». Локальная копия при этом лежит в репозитории: [datasheets/storage/Samsung_KLMBG2JENB_B041_eMMC_Datasheet.pdf](datasheets/storage/Samsung_KLMBG2JENB_B041_eMMC_Datasheet.pdf) (см. раздел «Недавно добавленные PDF»).

8. **Toshiba eMMC THGBMHG8C2LBAIL, ранняя HAC.** Добавлен скачанный 3-страничный семейный обзор Toshiba eMMC: в таблице моделей присутствует точный THGBMHG8C2LBAIL (32 GB, 15 nm, JEDEC 5.1, 153-FBGA 11.5×13 mm). Это обзор линейки, а не полный TRM; локальная копия лежит в `datasheets/storage/Toshiba_FAB_eMMC_Product_List.pdf`, источник — [Toshiba FAB eMMC PDF](https://www.mouser.lt/datasheet/2/408/Toshiba_FAB_eMMC_Web-963994.pdf).

9. **Samsung LPDDR4 K4F6E304HB-MGCH, ранняя HAC.** Найден публичный краткий product sheet с точной маркировкой, но не полный электрический/временной datasheet. Ссылка на [карточку/документ Arrow](https://static6.arrow.com/aropdfconversion/817bb2c490e9336379c57fbe4dc8ce19ade99e16/pgurl_k4f6e304hb-mgchia3107.pdf); передача самого файла с этого хоста не завершилась, поэтому он не вошёл в репозиторий.

10. **SK hynix LPDDR4 H9HCNNNBPUMLHR-NLE, ранняя HAC.** Точный NLE datasheet/TRM не найден. Добавленный [SK hynix LPDDR product-list](datasheets/memory/SK_hynix_LPDDR_Products_List_2021.pdf) является валидным family/nearby PDF и содержит другие H9HCNNN/H54G SKU; exact NLE в скачанной копии отсутствует, поэтому документ не используется как его замена.

11. **Micron LPDDR4 MT53B512M32D2NP-062-WTC, ранняя HAC.** Точное совпадение маркировки подтверждается карточкой компонента, но доступный публичный результат не является полноценным datasheet. Официальная страница Micron относится к варианту AUT:C, а не точному WT:C; PDF для целевой ревизии не добавлен.

12. **Samsung LPDDR4x K4U6E3S4AM-MGCJ, Mariko.** Публичный datasheet/TRM с точным суффиксом MGCJ не подтверждён. Документ на близкую маркировку MGCL не добавлен, потому что это другой part number.

13. **Primary PMIC MAX77620AEWJ / MAX77620HEWJ.** Маркировки для обычной Switch и Mariko подтверждаются аппаратным справочником, но проверяемый публичный PDF datasheet/TRM не найден. Карточки продавцов без содержимого технического документа не считались достаточным источником. Analog Devices выдаёт материалы по MAX77620 только через форму запроса на странице [Powering NVIDIA Jetson with MAX77620](https://analog.com/en/lp/forms/powering-nvidia-jetson-with-max77620-form.html); свободно скачиваемого PDF нет.

14. **MAX77621AEWI / MAX77812EWB.** Для MAX77812EWB документ добавлен выше. Публичный точный datasheet для MAX77621AEWI не подтверждён; найденные сторонние PDF-ссылки не соответствовали этой микросхеме.

15. **Audio codec Realtek ALC5639.** Публичный datasheet/TRM точной модели не найден. ALC5640 — отдельный близкий codec, и его datasheet не добавлялся как будто он относится к ALC5639.

16. **Game-card interface ASIC B1633 / B1834.** Найдено упоминание предварительного Lotus3 Bridge ASIC PDF в сообществе, но точная связь номера документа с маркировками B1633/B1834 не подтверждена, а ссылка на сам файл была недоступна при скачивании. Поэтому он не добавлен.

Для Lite и OLED основные маркировки дополнительно перечислены в аппаратном справочнике, но отдельные точные datasheet для дисплеев, памяти, аудиокодека и game-card ASIC публично не подтверждены. Список следует расширять только после проверки конкретной платы и источника производителя. Наличие похожего part-family документа не означает, что он полностью описывает точную модификацию чипа в консоли.
