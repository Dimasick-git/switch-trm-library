# Nintendo Switch boardview / PCB files

Эти файлы — пользовательские boardview/PCB-слои, а не официальные Nintendo service manuals и не электрические схемы. Они добавлены в приватную библиотеку после обычного скачивания с публичных страниц Sendspace. Формат `.pcb` предназначен для сторонних ремонтных просмотрщиков (в том числе FlexBV/YiDianTong); содержимое не запускалось и не трактуется как программа.

## Erista / HAC

- [HAC-CPU-10 PCB layer.pcb](HAC-CPU-10%20PCB%20layer.pcb) — 2,449,724 bytes, SHA-256 `14fafcb00e5d760c7be57e79ad0ee817f212fe95cbde1e8b1829ed861449e12c`. Источник: [Sendspace 6xcjdu](https://www.sendspace.com/file/6xcjdu).
- [HAC-CPU-20 PCB layer.pcb](HAC-CPU-20%20PCB%20layer.pcb) — 1,271,797 bytes, SHA-256 `7816b7530ef0dd75c23fbf190c66a49986787684bfd736b0456d7974e3e8b361`. Источник: [Sendspace up5fa7](https://www.sendspace.com/file/up5fa7).
- [HAC-CPU-20 YiDianTong Diode value.pcb](HAC-CPU-20%20YiDianTong%20Diode%20value.pcb) — 648,546 bytes, SHA-256 `f7b712ca9456e32be64981e60651763868ecb7ded178507a708fec769a3dc7a6`. Это отдельная версия с diode values, не считать её заменой обычного HAC-CPU-20 слоя. Источник: [Sendspace 9ze8ro](https://www.sendspace.com/file/9ze8ro).
- [HAC-EMMC01 SUB PCB layer.pcb](HAC-EMMC01%20SUB%20PCB%20layer.pcb) — 28,651 bytes, SHA-256 `bb34fcf4fb330911e4f843bd066ddc2af83052949ff4c320e80fb2e62f77c982`. Источник: [Sendspace 9j1muo](https://www.sendspace.com/file/9j1muo).

Из публичного GitHub-репозитория [XZZPCB-ImHex — Example PCB Files/Switch Boards](https://github.com/slimeinacloak/XZZPCB-ImHex/tree/main/Example%20PCB%20Files/Switch%20Boards) добавлены три новые ревизии. Это уже не Sendspace-копии: GitHub показывает сами файлы и commit history, но репозиторий не доказывает право на исходные XZZ-данные, поэтому provenance всё равно помечен как `XZZ-derived / redistribution unclear`.

- [SWITCH Endurance-HAD-CPU-10 PCB Layer.pcb](SWITCH%20Endurance-HAD-CPU-10%20PCB%20Layer.pcb) — 1,633,773 bytes, SHA-256 `a29f8b971f0574b2bab55ee218c6d3c5c30e1c587a0a6e307801f8b4c79f1462`.
- [SWITCH OLED-HEG-CPU-01 PCB Layer.pcb](SWITCH%20OLED-HEG-CPU-01%20PCB%20Layer.pcb) — 1,610,148 bytes, SHA-256 `0b1fb38a811e5d485f1cc88dbeabc9d7d276898203c15a9f463c04a12a99629c`.
- [SWITCH lite-HDH-CPU-02 PCB Layer.pcb](SWITCH%20lite-HDH-CPU-02%20PCB%20Layer.pcb) — 1,483,215 bytes, SHA-256 `da2af97561e90d19bc867c37c23530d5ed0d9d99e1bb760bf29c76723b34787c`.

HAC-CPU-10 и HAC-CPU-20 из GitHub совпали с уже сохранёнными Sendspace-файлами, поэтому дубли не добавлялись. В каталоге также есть `No XOR`, `decrypted` и Switch 2 `BEE-CPU-01` варианты, но они не добавлены: первые два требуют отдельного сравнения формата, а Switch 2 не относится к текущему охвату Switch 1.

У этих четырёх файлов не указан автор, лицензия, версия платы или цепочка происхождения. Поэтому они помечены как `user-hosted / unknown provenance`; названия файлов сами по себе подтверждают целевую ревизию, но не доказывают точность каждого слоя или соответствие каждой физической плате.

## Lite boardview

Отдельно найден [Switch Lite Logic Board Boardview](https://archive.org/details/switch-lite-logic-board-boardview) от uSoldering. Страница Internet Archive указывает CC BY-SA 4.0, дату загрузки 2024-02-11 и reverse-engineered netlist на основе 2,444 фотографий платы, 760 демонтированных компонентов и 1,917 проводников; companion page — [usoldering.com/switch-lite](https://usoldering.com/switch-lite/). Полный ZIP в этой сессии не добавлен: CDN Internet Archive отдал неполную 8.3-MB копию вместо заявленных 26.1 MB, проверка ZIP не прошла. Битый файл намеренно удалён. При следующем доступном зеркале нужно скачать полный архив, проверить `unzip -t` и только затем добавить его сюда с сохранением CC BY-SA attribution.

## Не добавлено

- Sendspace-группа также рекламирует boardview для HAD-CPU-01, HDH-CPU-02 и HEG-CPU-01, но прямые загрузки для этих позиций не были независимо проверены в этой сессии.
- FCC internal-photo exhibits для HDH-001, HEG-001, HAC-015 и HAC-016 подтверждены как публичные страницы, но прямые PDF-эндпоинты из этого окружения отвечают `403`. Они остаются ссылками в [`../README.md`](../README.md), а не фиктивными локальными файлами.
- Обсуждение GBAtemp про cracked XZZ boardviews не добавлено: там неизвестны права на архивы и происхождение данных. Сама страница может служить только provenance lead.
