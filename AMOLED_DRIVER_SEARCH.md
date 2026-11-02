# Exact `E2 5A 5A 5A 5A 5A 5A` и близкие AMOLED-драйверы

## Exact match

Точная последовательность найдена. Это не общий DSI-пример и не случайный набор байтов, а пакет разблокировки третьего уровня вендорских регистров панели Samsung `AMS699VC01`, установленной в Nintendo Switch OLED.

Пакет передаётся как DSI DCS long write длиной 7 байт:

```text
E2 5A 5A 5A 5A 5A 5A
```

Здесь `E2` — команда, а после неё идут шесть параметров `5A`. В регистре `E2` панель хранит пять 16-битных групп:

```text
до:    5A 5A | A5 A5 | A5 A5 | A5 00 | A5 00
после: 5A 5A | 5A 5A | 5A 5A | A5 00 | A5 00
```

Пятибайтный вариант `E2 5A 5A 5A 5A` открывает только второй уровень. Семибайтный вариант с шестью параметрами `5A` открывает также третий уровень. Возврат выполняется тем же пакетом с `A5` вместо последних шести `5A`.

Это подтверждено измерениями на живой панели, обратным чтением и исходниками авторских исследований:

- [switch-oled-panel-lvl3](https://github.com/Dimasick-git/switch-oled-panel-lvl3) — пакет, readback и карта 176 опрошенных адресов;
- [PANEL_PROBES.md](https://github.com/Dimasick-git/switch-oled-refresh-rate/blob/main/PANEL_PROBES.md) — сравнение Level 2/Level 3;
- [switch-oled-refresh-rate](https://github.com/Dimasick-git/switch-oled-refresh-rate) — связь с частотой панели и отправкой DSI-пакетов;
- [GBAtemp hardware report](https://gbatemp.net/threads/120hz-oled-handled-mode.683599/) — независимая публикация результатов измерений автором проекта.

Важно: exact match найден для команды разблокировки регистров DDIC. Это не datasheet панели и не доказательство, что `E2` имеет такое же значение у других AMOLED-контроллеров.

## Что было перепутано с exact key

### Родственные Samsung panel drivers

В Linux-драйвере `panel-samsung-s6e3ha2.c` встречаются ключи `F0 5A 5A` и `FC 5A 5A`. Они относятся к другой Samsung-панели и другому механизму test-key/page unlock. Это близкая по семейству команда, но не совпадение с `E2` плюс шестью `5A`.

У `AMS699VC01` команда `E2` используется как собственный lock register. Публичной документации на DDIC этой панели не найдено; открытая информация получена через аппаратные чтения, init-последовательности и репозитории исследования.

## Близкий документированный AMOLED driver

### SH8601A

В каталог добавлен 157-страничный preliminary user-command datasheet [`SH8601A_AMOLED_MIPI_DSI_Driver_Preliminary_Datasheet.pdf`](datasheets/display/SH8601A_AMOLED_MIPI_DSI_Driver_Preliminary_Datasheet.pdf).

Документ описывает отдельный AMOLED display driver IC для панели 480 × 480. В нём есть описание MIPI DSI, command/video mode, D-PHY, packet formats и таблица пользовательских команд DCS. Это полезный сравнительный материал для структуры команд и инициализации, но он не идентифицирует DDIC `AMS699VC01` и не подтверждает смысл команды `E2` в Switch OLED.

Источник PDF: [SH8601A public datasheet copy](https://dl.espressif.com/AE/esp-iot-solution/SH8601A0_DataSheet_Preliminary_V0.0_UCS__191107_1_.pdf).

## Разделение результатов

- **Точное совпадение:** `E2 5A 5A 5A 5A 5A 5A` для Level-3 unlock `AMS699VC01`.
- **Похожая команда, но другой контроллер:** `F0 5A 5A` и `FC 5A 5A` в Samsung `S6E3HA2` Linux driver.
- **Похожий интерфейс с открытым документом:** `SH8601A`, MIPI DSI AMOLED driver, 480 × 480.
- **Не найдено:** публичный exact datasheet или официальная карта регистров DDIC `AMS699VC01`; открытые авторские репозитории содержат измеренную карту и механизм unlock, но не заводскую документацию Samsung.

## References

[1]: https://github.com/Dimasick-git/switch-oled-panel-lvl3 "Nintendo Switch OLED panel Level-3 register unlock"
[2]: https://github.com/Dimasick-git/switch-oled-refresh-rate/blob/main/PANEL_PROBES.md "AMS699VC01 panel probes"
[3]: https://github.com/torvalds/linux/blob/master/drivers/gpu/drm/panel/panel-samsung-s6e3ha2.c "Linux Samsung S6E3HA2 panel driver"
[4]: https://dl.espressif.com/AE/esp-iot-solution/SH8601A0_DataSheet_Preliminary_V0.0_UCS__191107_1_.pdf "SH8601A AMOLED driver datasheet"
[5]: https://gbatemp.net/threads/120hz-oled-handled-mode.683599/ "Switch OLED AMS699VC01 hardware report"
