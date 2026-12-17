# Справочные материалы для идентификации платы

Здесь лежат вспомогательные документы, которые не являются TRM или datasheet, но нужны для сверки ревизий плат, корпусов и маркировок. Основные категории: FCC photographs, teardown references, PCB layouts, boardviews и dock firmware dumps.

- [Nintendo_Switch_HAC-001_FCC_Internal_Photos_2016.pdf](Nintendo_Switch_HAC-001_FCC_Internal_Photos_2016.pdf) — фотографии HAC-001 из заявки FCC ID `BKEHAC001`. [Карточка FCC](https://fccid.io/BKEHAC001/Internal-Photos/Internal-photos-3239267).
- [Synacktiv_Fixing_Nintendo_Switch_for_Fun_and_Profit.pdf](Synacktiv_Fixing_Nintendo_Switch_for_Fun_and_Profit.pdf) — 27-страничная презентация по диагностике и ремонту Switch с перечнем ряда компонентов Erista. SHA-256: `c99b037108ce97cbeadfa8affbbfe6a19c5cd71626ca65d10f0d12b9a154f1c7`.
- [JoyCon_PCB_Layout_and_Test_Points.pdf](JoyCon_PCB_Layout_and_Test_Points.pdf) — layout/test points и pinout левой и правой Joy-Con платы. SHA-256: `2fc876066421f6045c914f46a2adfe1c0ad9b1ffd20833c0379fd9993e437350`.
- [`firmware/dock/`](firmware/dock/) — три Switchbrew dump-файла оригинального дока. Размеры и SHA-256 указаны в [firmware README](firmware/dock/README.md).
- [`boardviews/`](boardviews/) — PCB/boardview-файлы для ревизий HAC, HAD, HDH и HEG с хешами и индексом моделей.
- [`memory/Micron_PCN_33294_MT53E512M32D2NP_046_WTE_Replacement.pdf`](memory/Micron_PCN_33294_MT53E512M32D2NP_046_WTE_Replacement.pdf) — Micron PCN-33294, reference evidence для exact OLED LPDDR4 ordering part `MT53E512M32D2NP-046 WT:E`; это PCN, а не datasheet.
- [`memory/Micron_PCN_34164_Z11N_LPDDR4_EOL.pdf`](memory/Micron_PCN_34164_Z11N_LPDDR4_EOL.pdf) — Micron PCN-34164 от 06.05.2021. Документ прямо идентифицирует affected family как LPDDR4 `Z11N` 556b/432b/200b и содержит exact `MT53E512M32D2NP-046 WT:E` в таблице affected parts; это lifecycle/reference evidence, а не datasheet. SHA-256: `e43214b417815c2878e6e622ed5fdaf75da4c945ceea37fc3d72aac356d33864`.

## Заявки FCC по моделям

| Модель | FCC ID | Доступные материалы |
|---|---|---|
| HAC-001 | [BKEHAC001](https://fccid.io/BKEHAC001) | внутренние и внешние фото, тестовые отчёты |
| Switch Lite, HDH-001 | [BKEHDH001](https://fccid.io/BKEHDH001) | внутренние и внешние фото, тестовые отчёты, SAR |
| OLED, HEG-001 | [BKEHEG001](https://fccid.io/BKEHEG001) | внутренние и внешние фото, тестовые отчёты, SAR |

## Дополнительные ссылки

- [BKEHAC015 Joy-Con L](https://fccid.io/BKEHAC015/Internal-Photos/04-Internal-Photo-3826893)

## Как этим пользоваться

FCC photographs показывают экранирование, расположение экранов и общий вид платы, но не заменяют схемы. Для привязки part number к позиции на плате фотографии сопоставляются с teardown и datasheet из [`../datasheets/`](../datasheets/).
