# Дополнительные узлы платы и дисплейной сборки

Эти позиции обнаружены сверх основного перечня. Маркировки и роли взяты из публичных разборок [Repair Wiki](https://repair.wiki/w/Nintendo_Switch), [iFixit](https://www.ifixit.com/Teardown/Nintendo+Switch+Teardown/78263) и [TechInsights](https://www.techinsights.com/blog/nintendo-switch-teardown). Где вывод относится только к HAC-001, не переносим его автоматически на Mariko/HAC-001(-01).

## PDF, добавленные в репозиторий

- **PI3USB30532ZLEX — USB 3.0/DisplayPort 1.2 matrix switch.** [Сохранённый PDF](datasheets/interfaces/Diodes_PI3USB30532_Matrix_Switch_Datasheet.pdf). В datasheet PI3USB30532 явно указана линейка/коды заказа; суффиксы объясняют ZLE и X. Документ 2015 года, 9 страниц, семейный match, не отдельная спецификация ZLEX. [Страница Diodes](https://www.diodes.com/part/view/PI3USB30532); [PDF-архив](https://datasheet4u.com/pdf/1391436/PI3USB30532.pdf).

- **BQ24193 — зарядный контроллер.** [Сохранённый datasheet TI](datasheets/power/TI_BQ24193_Battery_Charger_Datasheet.pdf), Rev. A, Nov. 2017, 50 страниц. Это точная модель BQ24193. [TI product page](https://www.ti.com/product/BQ24193); [официальный PDF](https://www.ti.com/lit/ds/symlink/bq24193.pdf).

- **MAX17050 — индикатор/оценка заряда батареи.** [Сохранённый datasheet Analog Devices/Maxim](datasheets/power/Analog_MAX17047_MAX17050_Fuel_Gauge_Datasheet.pdf), Rev. 7, 2016, 47 страниц; документ общий для MAX17047/MAX17050 и содержит сведения по MAX17050. [Страница MAX17050](https://www.analog.com/en/products/max17050.html); [официальный PDF](https://www.analog.com/media/en/technical-documentation/data-sheets/MAX17047-MAX17050.pdf).

- **TMP451 — датчик температуры.** [Сохранённый datasheet TI](datasheets/sensors/TI_TMP451_Temperature_Sensor_Datasheet.pdf), Rev. A, Dec. 2014, 43 страницы. Точное совпадение TMP451; это не отдельная автомобильная модификация TMP451-Q1. [Страница TI](https://www.ti.com/product/TMP451); [официальный PDF](https://www.ti.com/lit/gpn/TMP451).

- **BH1603FVC — датчик окружающего света.** [Сохранённый документ ROHM](datasheets/sensors/ROHM_BH1603FVC_Ambient_Light_Sensor_Datasheet.pdf), 7 страниц. Модель и корпус подтверждаются страницей производителя и PDF; номер ревизии в извлечённом содержимом не обозначен. [Страница ROHM](https://www.rohm.com/products/sensors-mems/ambient-light-sensor-ics/analog-current-output/bh1603fvc-product); [официальный PDF](https://fscdn.rohm.com/en/products/databook/datasheet/ic/sensor/light/bh1603fvc_spec-e.pdf).

- **LSM6DS3H — кандидат для IMU с top-mark SH641.** [Сохранённый кандидатный PDF](datasheets/sensors/LSM6DS3H_Candidate_for_SH641.pdf), Rev. 4, Feb. 2016. iFixit предлагает LSM6DS3H как вероятную идентификацию узла, а TechInsights указывает top-mark SH641; сам datasheet не связывает SH641 с LSM6DS3H. Не считать подтверждённым точным совпадением. [Архивная копия datasheet](https://www.alldatasheet.com/html-pdf/796180/STMICROELECTRONICS/LSM6DS3H/1945/1/LSM6DS3H.html).

## Не удалось подтвердить точный документ

- **FT9CJ — touchscreen controller дисплейной сборки.** TechInsights указывает, что это отдельная display board и кастомное решение для Nintendo. Проверенные публичные источники не дали datasheet/TRM именно FT9CJ. Общий [ST FingerTip data brief](https://www.st.com/resource/en/data_brief/fingertip.pdf) не содержит маркировку FT9CJ и не добавлен как будто это точная спецификация. Атрибуция к FocalTech не подтверждена проверенными источниками.

- **Дополнительная ревизионная оговорка.** TMP451, BH1603FVC и SH641 обнаружены в разборках HAC-001; те же точные микросхемы для Mariko/HAC-001(-01) независимо не подтверждены. PI3USB30532 и BQ24193 перечислены для HAC-001 и HAC-001(-01) в Repair Wiki, но наличие каждой ревизии следует сверять с конкретной платой.
