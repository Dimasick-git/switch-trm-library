# Nintendo Switch Hardware Documentation Library

Публичная исследовательская библиотека технических материалов для аппаратных ревизий Nintendo Switch: Tegra X1, платы HAC/HAD/HDH/HEG, Joy-Con, Pro Controller, док-станции и связанные компоненты.

## Быстрый вход

| Раздел | Назначение |
|---|---|
| [`CATALOG.md`](CATALOG.md) | Полный индекс всех файлов |
| [`trm/`](trm/) | Tegra X1, Arm и cross-reference TRM |
| [`datasheets/`](datasheets/) | Datasheet и vendor family references |
| [`reference/`](reference/) | FCC photos, boardviews, repair references и firmware |
| [`SOURCES.md`](SOURCES.md) | Проверка источников и статусы сопоставления |
| [`ADDITIONAL_PARTS.md`](ADDITIONAL_PARTS.md) | Дополнительные узлы и оставшиеся пробелы |
| [`DOCUMENT_DISCOVERY.md`](DOCUMENT_DISCOVERY.md) | Отчёт расширенного поиска |
| [`POWER_CHARGING_DISCOVERY.md`](POWER_CHARGING_DISCOVERY.md) | Питание, USB-C и зарядка |
| [`RESEARCH_QUEUE.md`](RESEARCH_QUEUE.md) | Очередь продолжения поиска и exact-кандидатов |
| [`CONTRIBUTING.md`](CONTRIBUTING.md) | Правила добавления документов и Pull Request review |
| [`SECURITY.md`](SECURITY.md) | Секреты, персональные данные и чувствительные материалы |
| [`LICENSE.md`](LICENSE.md) | Лицензия собственных notes и права на сторонние artifacts |

## Структура библиотеки

```text
trm/
├── tegra-x1/       семейство Tegra X1 T210
├── arm/            Cortex-A57/A53 и CoreSight
└── nvidia-orin/    отдельный cross-reference

datasheets/
├── tegra/          Tegra X1 family и whitepaper
├── memory/         LPDDR4 / LPDDR4X
├── storage/        eMMC / e-NAND
├── flash/          SPI-NOR
├── power/          PMIC и DC/DC
├── protection/     ESD и дискретная защита
├── interfaces/     USB-C, USB 3.0 и HDMI/DP
├── wireless/       Wi-Fi, Bluetooth и NFC
├── sensors/        IMU и датчики
├── display/        panel, backlight и DSI context
├── dock/           компоненты док-станции
└── ...

reference/
├── boardviews/     PCB/boardview-файлы
├── candidates/     nearby-part и candidate documents
├── firmware/dock/  оригинальные firmware dumps
├── nvidia/         посторонний TK1 reference
├── display/        внешний LCD/OLED context
├── power/          PMIC и power reverse engineering
├── repair/         repair/reverse-engineering documents
└── ...             FCC, Joy-Con, gamecard, memory и teardown
```

## Статусы документов

- **Exact / verified** — маркировка или part number подтверждён по техническому документу и аппаратному источнику.
- **Family / nearby** — vendor datasheet относится к другому SKU или общей семье; не выдаётся за точную спецификацию установленной детали.
- **Candidate** — public-контекст указывает вероятное семейство, но точное сопоставление не подтверждено.
- **Reference** — repair, FCC, boardview или schematic-контекст, не являющийся datasheet производителя.

Кандидатные и неподтверждённые позиции перечислены в [SOURCES.md](SOURCES.md) и не смешиваются с exact-документами.

## Публичные contributions

Новые материалы принимаются через Issues и Pull Requests по правилам [CONTRIBUTING.md](CONTRIBUTING.md). Все изменения требуют ревью владельца репозитория; `.github/CODEOWNERS` назначает `Dimasick-git` reviewer для каждого пути. Для защиты `main` в настройках GitHub также включается branch protection с запретом прямого push, force-push и удаления ветки.

## Покрытие платформ

| Платформа | Основная область |
|---|---|
| HAC | Original Erista, CPU-10/20, eMMC, Joy-Con |
| HAD | Mariko |
| HDH | Switch Lite |
| HEG | OLED, dock, Ethernet и display |
| Joy-Con / Pro Controller | Audio, sensors, MCU, wireless и battery |

## Основные ограничения

Полного официального Nintendo Switch TRM или полного BOM для всех ревизий нет. Поэтому конкретные offsets, reset values и спецификации нельзя переносить с Orin или близких family-документов на Tegra X1.

Перед цитированием PDF из репозитория сверяйте:

1. ревизию платы;
2. exact marking и package;
3. status в соответствующем README;
4. правообладателя и условия распространения документа.
