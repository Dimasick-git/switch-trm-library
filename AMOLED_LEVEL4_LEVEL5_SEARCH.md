# Поиск разблокировки 4-й и 5-й групп `E2`

## Результат

В открытых datasheet и исходниках не найден подтверждённый пакет, который открывает четвёртую и пятую группы регистра `E2` панели Samsung `AMS699VC01`.

Текущее измеренное состояние регистра:

```text
до:
5A 5A | A5 A5 | A5 A5 | A5 00 | A5 00

после E2 5A 5A 5A 5A 5A 5A:
5A 5A | 5A 5A | 5A 5A | A5 00 | A5 00
```

Таким образом, проверенный пакет открывает группы 2 и 3. Группы 4 и 5 остаются без изменений. В опубликованном дампе они не названы уровнями защиты: их назначение обозначено как неизвестное.

## Что найдено в похожей документации

### Samsung S6E3HA2

В открытом Linux-драйвере для другой Samsung AMOLED-панели используются:

```text
F0 5A 5A    открыть test-key F0
FC 5A 5A    открыть test-key FC
F0 A5 A5    закрыть test-key F0
FC A5 A5    закрыть test-key FC
```

Это реальный механизм Samsung test-key, но он не является продолжением `E2`-протокола `AMS699VC01`. В этом драйвере нет схемы `E2` с пятью 16-битными группами и нет ключа для четвёртой или пятой группы.

Источник: [Linux panel-samsung-s6e3ha2.c](https://github.com/torvalds/linux/blob/master/drivers/gpu/drm/panel/panel-samsung-s6e3ha2.c).

### Другие Android/Linux init tables

Поиск по Android kernel display tables находит много команд `E2`, но в большинстве случаев это параметры гаммы, напряжений или vendor registers. Наличие байта `E2` само по себе не означает lock-команду. В найденных таблицах нет совпадения с десятибайтным ответом:

```text
5A 5A A5 A5 A5 A5 A5 00 A5 00
```

и нет документированной связи с `AMS699VC01`.

### AMS699VC01

Авторский дамп панели подтверждает:

- `E2` отвечает длинным десятибайтным значением;
- шестипараметрный пакет открывает до третьей группы;
- группы 4 и 5 остаются `A5 00 | A5 00`;
- после Level-3 unlock карта отвечающих регистров не расширяется;
- `F2`, `0x60` и `0x68`, которые встречаются у родственных Samsung-контроллеров, на этой панели отвечают только стандартной однобайтной заглушкой.

Источники: [panel dump](https://github.com/Dimasick-git/switch-oled-panel-lvl3/blob/main/data/panel_dump.txt), [Level-3 README](https://github.com/Dimasick-git/switch-oled-panel-lvl3), [PANEL_PROBES.md](https://github.com/Dimasick-git/switch-oled-refresh-rate/blob/main/PANEL_PROBES.md).

## Почему нельзя считать `A5 00` готовым ключом

Первые три группы имеют одинаковую форму `5A 5A`/`A5 A5`, поэтому их можно интерпретировать как состояния lock. Четвёртая и пятая группы имеют форму `A5 00`, а не `A5 A5`. Это может означать другое поле, reserved bits, однотактный флаг или отдельный механизм, а не уровни 4 и 5.

Поэтому пакет вроде:

```text
E2 5A 5A 5A 5A 5A 5A 5A 5A
```

не подтверждён документацией и не должен объявляться способом открытия 4-й/5-й группы. Не найдено доказательств, что DDIC принимает такой формат или что последние два поля вообще открываются значением `5A`.

## Что подтверждено на данный момент

- **Точный unlock:** `E2 5A 5A 5A 5A 5A 5A` — подтверждённое открытие Level 2 и Level 3.
- **Четвёртая группа:** exact unlock key не найден.
- **Пятая группа:** exact unlock key не найден.
- **Публичный AMS699VC01 DDIC datasheet:** не найден.
- **Публичный register map AMS699VC01:** не найден; доступна измеренная карта из авторского проекта.
- **Родственные Samsung test keys:** `F0/FC + 5A 5A`, но переносить их на `E2` нельзя.

## References

[1]: https://github.com/Dimasick-git/switch-oled-panel-lvl3/blob/main/data/panel_dump.txt "AMS699VC01 panel dump"
[2]: https://github.com/Dimasick-git/switch-oled-panel-lvl3 "AMS699VC01 Level-3 unlock project"
[3]: https://github.com/Dimasick-git/switch-oled-refresh-rate/blob/main/PANEL_PROBES.md "AMS699VC01 panel probes"
[4]: https://github.com/torvalds/linux/blob/master/drivers/gpu/drm/panel/panel-samsung-s6e3ha2.c "Samsung S6E3HA2 Linux panel driver"
