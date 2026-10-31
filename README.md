# Nintendo Switch / Tegra X1 TRM library

Частная коллекция TRM и технических документов по основным компонентам Nintendo Switch. В репозитории хранятся оригиналы двух переданных PDF и публичные datasheet/справочные документы, найденные для главных узлов платы.

## Исходные Tegra X1 TRM

- [Tegra_X1_TRM_DP07225001_v1.pdf](trm/tegra-x1/Tegra_X1_TRM_DP07225001_v1.pdf) — переданный TRM, версия 1.
- [Tegra_X1_TRM_DP07225001_vB2_sec_Hovi.pdf](trm/tegra-x1/Tegra_X1_TRM_DP07225001_vB2_sec_Hovi.pdf) — переданный TRM, версия B2/Hovi; оригинал ограничивает копирование/изменение.
- В папке [trm/tegra-x1/](trm/tegra-x1/) лежит локальный индекс этих двух исходных файлов.

## Добавленные документы

- `datasheets/tegra/` — семейный datasheet NVIDIA Tegra X1.
- `datasheets/storage/` — найденный datasheet SK hynix eMMC.
- `datasheets/wireless/` — datasheet Broadcom/Cypress Wi‑Fi/Bluetooth.
- `datasheets/interfaces/` — USB 3.0/DisplayPort matrix switch.
- `datasheets/power/` — PMIC, зарядный контроллер и gauge батареи.
- `datasheets/sensors/` — датчики; кандидат IMU помечен отдельно из-за неустановленного соответствия top-mark.
- `reference/` — вспомогательное FCC-приложение.
- Ещё полный перечень найденных и не найденных документов см. в [SOURCES.md](SOURCES.md) и [ADDITIONAL_PARTS.md](ADDITIONAL_PARTS.md).

Репозиторий приватный. Перед публичным распространением проверяй права и ограничения источника.
