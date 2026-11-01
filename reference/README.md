# Справочные материалы для идентификации платы

Здесь лежат вспомогательные документы, которые не являются ни TRM, ни datasheet, но нужны для сверки ревизий плат, корпусов и маркировок. Основной источник таких материалов — база FCC: заявка на оборудование содержит внутренние фотографии, а иногда block diagram и перечень деталей.

- [Nintendo_Switch_HAC-001_FCC_Internal_Photos_2016.pdf](Nintendo_Switch_HAC-001_FCC_Internal_Photos_2016.pdf) — внутренние фотографии HAC-001 из заявки FCC ID `BKEHAC001`. Внутри PDF стоит отметка «Nintendo Confidential», при этом в карточке FCC документ опубликован и активного срока конфиденциальности у него нет. [Карточка FCC](https://fccid.io/BKEHAC001/Internal-Photos/Internal-photos-3239267).
- [Synacktiv_Fixing_Nintendo_Switch_for_Fun_and_Profit.pdf](Synacktiv_Fixing_Nintendo_Switch_for_Fun_and_Profit.pdf) — публичная 27-страничная презентация 2024 года по диагностике и ремонту Switch. Это не Nintendo service manual, а авторская reverse-engineering/repair presentation; на страницах перечислены ODNX02-A2, K4F6E304HB-MGCH, MAX77621, ALC5639, PI3USB30532 и другие компоненты Erista. SHA-256: `c99b037108ce97cbeadfa8affbbfe6a19c5cd71626ca65d10f0d12b9a154f1c7`. [Источник Synacktiv](https://www.synacktiv.com/sites/default/files/2024-11/fixing_nintendo_switch.pdf).
- [JoyCon_PCB_Layout_and_Test_Points.pdf](JoyCon_PCB_Layout_and_Test_Points.pdf) — 4-страничный PDF из публичного reverse-engineering-репозитория dekuNukem, с layout/test points и pinout левой и правой Joy-Con платы. Это не native CAD boardview и не Nintendo schematic. SHA-256: `2fc876066421f6045c914f46a2adfe1c0ad9b1ffd20833c0379fd9993e437350`. [Источник](https://github.com/dekuNukem/Nintendo_Switch_Reverse_Engineering/blob/master/joycon_pcb.pdf).

- [`firmware/dock/`](firmware/dock/) — три опубликованных Switchbrew dump-файла оригинального дока: `Dock.512K.bin`, `Dock.2M.bin` и STM32 region `Dock.stm.08000000-08008000.bin`. Они относятся к `HAC-CDH-MAIN-01`/firmware 1.0.0, не к LAN-доку `HEG-007`; точные размеры и SHA-256 находятся в [firmware README](firmware/dock/README.md).

- [`boardviews/`](boardviews/) — четыре публично скачанных user-hosted PCB/boardview-файла для HAC-CPU-10, HAC-CPU-20 и HAC-EMMC01, с URL, хешами и оговорками о неизвестной лицензии. Отдельно зафиксирован найденный, но пока не скачанный полностью Switch Lite boardview от uSoldering/Internet Archive.

## Заявки FCC по моделям

| Модель | FCC ID | Что опубликовано | Что закрыто |
|---|---|---|---|
| HAC-001 | [BKEHAC001](https://fccid.io/BKEHAC001) | внутренние и внешние фото, тестовые отчёты | block diagram, schematics, theory of operation, parts list |
| Switch Lite, HDH-001 | [BKEHDH001](https://fccid.io/BKEHDH001) | внутренние и внешние фото (были short-term, срок истёк), тестовые отчёты, SAR | block diagram, schematics, theory of operation, parts list |
| OLED, HEG-001 | [BKEHEG001](https://fccid.io/BKEHEG001) | внутренние и внешние фото (short-term до 2022-01-10), тестовые отчёты, SAR | block diagram, schematics, theory of operation, parts list |

Правило FCC здесь простое: `Short-Term Confidential` действует ограниченное время, после чего exhibit открывается, а `Confidential` без срока остаётся закрытым навсегда. Поэтому внутренние фотографии Lite и OLED доступны, а схемы и перечни деталей — нет. В карточках fccid.io такие закрытые документы помечены как `Metadata only`: видно имя файла и размер, но не содержимое.

## Что не удалось скачать автоматически

Внутренние фотографии Lite и OLED в эту папку не добавлены: `fccid.io`, `fcc.report`, `fccid.ai` и `apps.fcc.gov` отдают `403` на прямые запросы к PDF из этого окружения, хотя сами карточки открываются. Ссылки для ручного скачивания:

- Lite, `04 Short-Term Confidential_Internal Photo`, PDF 1.2 MB — [BKEHDH001](https://fccid.io/BKEHDH001/Internal-Photos/04-Short-Term-Confidential-Internal-Photo-4376240).
- OLED, `04 Short-Term Confidential_Internal Photo`, PDF 769.9 KB — [BKEHEG001](https://fccid.io/BKEHEG001/Internal-Photos/04-Short-Term-Confidential-Internal-Photo-5337295).
- Joy-Con L, `04 Internal Photo`, released exhibit — [BKEHAC015](https://fccid.io/BKEHAC015/Internal-Photos/04-Internal-Photo-3826893).
- Joy-Con R, short-term internal-photo exhibit — [BKEHAC016](https://fccid.io/BKEHAC016/Internal-Photos/Short-Term-Confidential-Internal-Photo-HAC-016-3232343).

Файлы стоит добавить сюда после ручной загрузки: они дают те же ракурсы платы HDH-CPU-02 и HEG-CPU-01, что уже есть для HAC-CPU-01, и позволяют сверять маркировки без разборки консоли. Пока в каталоге эти две модели опираются на публичные разборки iFixit, ChargerLAB и Switchbrew.

## Как этим пользоваться

Внутренние фото FCC показывают экранирование, расположение экранов и общий вид платы, но не дают принципиальной схемы: дорожки видны только частично, номиналы не подписаны. Для привязки конкретного part number к позиции на плате фото FCC нужно сопоставлять с teardown, где чип уже прочитан по маркировке, и с datasheet из [`../datasheets/`](../datasheets/). Локальные копии схем, boardview и сервисных мануалов в библиотеку не добавляются.
