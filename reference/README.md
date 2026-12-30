# Reference library

В этом каталоге находятся вспомогательные материалы для идентификации плат, ремонта и reverse engineering Nintendo Switch. Они не должны автоматически считаться Nintendo TRM, official service manual или manufacturer datasheet.

## Структура каталога

| Каталог | Содержимое |
|---|---|
| [`boardviews/`](./boardviews/) | PCB layers, boardviews и diode-value references для HAC/HAD/HDH/HEG |
| [`board-diagrams/`](./board-diagrams/) | Public pinout, repair и Picofly board-level diagrams с provenance |
| [`candidates/`](./candidates/) | Candidate PDFs и nearby-part documents, не подтверждающие exact Switch component |
| [`display/`](./display/) | FCC/internal-photo материалы по дисплейным и OLED-платам |
| [`fcc/`](./fcc/) | FCC filing photographs для базовой модели HAC-001 |
| [`firmware/`](./firmware/) | Сохранённые dock firmware dumps и их provenance |
| [`gamecard/`](./gamecard/) | Lotus3/Game Card BridgeASIC материалы и reconstructed page captures |
| [`joycon/`](./joycon/) | Joy-Con PCB layout, test points и pinout |
| [`memory/`](./memory/) | Micron PCN и lifecycle/reference документы по Switch memory parts |
| [`nvidia/`](./nvidia/) | Архитектурные cross-reference схемы NVIDIA; не схемы Switch |
| [`power/`](./power/) | MAX77620/MAX77621 и другие power-management reverse-engineering материалы |
| [`repair/`](./repair/) | Repair presentations, component inventories и board-level troubleshooting |
| [`teardown/`](./teardown/) | Teardown references |

## Правила классификации

- `reference/` предназначен для board-level evidence, repair documents, FCC photographs, teardown, PCN, reconstructed pages и reverse-engineering notes.
- `datasheets/` предназначен только для проверенных technical PDFs производителя или точных официальных documents с валидными `%PDF-`, `pdfinfo`, извлечённым текстом, page count и SHA-256.
- Карточки продавцов, HTML-страницы, динамические listing pages и невалидные ответы HTTP не считаются техническими документами.
- Family/near/exact соответствие маркировки фиксируется отдельно; близкий part нельзя описывать как exact Switch component без подтверждения.
- Reconstructed или page-capture PDF всегда помечается как reconstructed и не выдаётся за byte-identical original.

## Основные исходные группы

- [Switchbrew Hardware](https://switchbrew.org/wiki/Hardware) — board codes, platform mappings и component inventory.
- [FCC ID BKEHAC001](https://fccid.io/BKEHAC001) — первичный источник внутренних фотографий HAC-001.
- [Creased/HWTest-RCM](https://github.com/Creased/HWTest-RCM) — Switch-specific probing и power/I²C evidence.
- [RetroReversing Game Card leak](https://www.retroreversing.com/switch-game-card-data-sheets) и [Switchbrew Lotus3](https://switchbrew.org/wiki/Lotus3) — контекст Lotus3.

Для каждого отдельного раздела действует собственный README с описанием файлов, provenance и ограничений.
