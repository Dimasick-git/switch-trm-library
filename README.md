# Nintendo Switch / Tegra X1 TRM library

Частная коллекция TRM и технических документов по основным компонентам Nintendo Switch. В репозитории хранятся оригиналы двух переданных PDF и публичные datasheet/справочные документы, найденные для главных узлов платы.

## Исходные Tegra X1 TRM

- `Tegra_X1_TRM_DP07225001_v1.pdf` — переданный TRM, версия 1.
- `Tegra_X1_TRM_DP07225001_vB2_sec_Hovi.pdf` — переданный TRM, версия B2/Hovi; исходный PDF зашифрован и ограничивает копирование/изменение.

## Добавленные документы

- `datasheets/tegra/NVIDIA_Tegra_X1_Family_Datasheet.pdf` — дополнительная спецификация семейства Tegra X1 от NVIDIA; это не спецификация модифицированных Nintendo маркировок SoC.
- `datasheets/storage/SKHynix_H26M62002JPR_eMMC_Datasheet.pdf` — семейная спецификация SK hynix, в таблице вариантов указан точный H26M62002JPR (32 GB).
- `datasheets/wireless/Broadcom_BCM4356XKUBG_CYW4356_Datasheet.pdf` — datasheet Cypress/Broadcom CYW4356; таблица маркировок сопоставляет BCM4356XKUBG.
- `datasheets/power/Analog_MAX77812_Datasheet.pdf` — официальный datasheet Analog Devices/Maxim MAX77812; включает вариант MAX77812EWB.
- `reference/Nintendo_Switch_HAC-001_FCC_Internal_Photos_2016.pdf` — приложение с внутренними фото HAC-001 из публичной FCC-записи. В самом PDF есть отметка «Nintendo Confidential»; он сохранён отдельно от datasheet.
- Ещё шесть PDF по USB/DisplayPort, зарядке, контролю батареи и сенсорам перечислены в [ADDITIONAL_PARTS.md](ADDITIONAL_PARTS.md); для IMU там явно отмечено, что это только кандидат по маркировке.

## Каталог покрытия и источников

Статусы для остальных основных компонентов, включая LCD-панель, варианты памяти и PMIC, указаны в [SOURCES.md](SOURCES.md). Там отмечено, где найден только семейный документ, где точный публичный PDF не подтверждён, а где документ не добавлен из-за несовпадения модели или отметки о конфиденциальности.

Новые документы раскладываются по `datasheets/<категория>/`; вспомогательные разборы и регуляторные материалы — в `reference/`. Репозиторий приватный. Перед публичным распространением проверяй права и ограничения источника.
