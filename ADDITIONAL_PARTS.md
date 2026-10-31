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

## Joy-Con, Switch Lite MCU и док-станция

Маркировки Joy-Con взяты из [Switchbrew Joy-Con](https://switchbrew.org/wiki/Joy-Con), док-станции — из [Switchbrew Dock](https://switchbrew.org/wiki/Dock), MCU Switch Lite — из [Switchbrew Hardware](https://switchbrew.org/wiki/Hardware). Switchbrew не разделяет ревизии Joy-Con, поэтому привязка деталей к конкретной ревизии контроллера не подтверждена. Все добавленные PDF проверены: это валидные PDF без отметок `Confidential`/NDA.

### PDF, добавленные в репозиторий

- **BQ24072 — зарядный контроллер Joy-Con (левый и правый).** [Сохранённый datasheet TI](datasheets/power/TI_BQ24072_Joy-Con_Battery_Charger_Datasheet.pdf), SLUS810N, Rev. N, Oct. 2021, 55 страниц. Документ общий для BQ24072/73/74/75/79 и содержит точную модель BQ24072. [Страница TI](https://www.ti.com/product/BQ24072); [официальный PDF](https://www.ti.com/lit/ds/symlink/bq24072.pdf).

- **MX25U4033E — SPI flash Joy-Con, 4 Mbit, 1.8 V.** [Сохранённый datasheet Macronix](datasheets/storage/Macronix_MX25U4033E_Joy-Con_SPI_Flash_Datasheet.pdf), P/N PM1755, Rev. 1.9, Jan. 12, 2016, 70 страниц. Точное совпадение part number; это PDF-копия дистрибьютора Rapid Electronics, а не файл с macronix.com. [PDF-копия](https://static.rapidonline.com/pdf/73-3760.pdf).

- **ICM-20600 — кандидат для IMU раннего Joy-Con.** [Сохранённый datasheet TDK InvenSense](datasheets/sensors/TDK_ICM-20600_IMU_Candidate_for_Joy-Con.pdf), DS-000184, Rev. 1.1, May 2021, 57 страниц. [Andrews-Cooper](https://www.andrews-cooper.com/tech-talks/ac-teardowns-inside-the-nintendo-switch-joy-con) указывает в раннем Joy-Con маркировку `IM-20600`, а Switchbrew — `LSM6DS3H` (его datasheet уже лежит в `datasheets/sensors/`). Связь `IM-20600` ↔ ICM-20600 производителем не подтверждена, поэтому документ — кандидат, а не точное совпадение. TDK помечает ICM-20600 как not recommended for new designs. [Страница TDK](https://product.tdk.com/en/search/sensor/mortion-inertial/imu/info?part_no=ICM-20600); [PDF-копия](https://cdn.components.ru/media/PDF/2182852.pdf).

### Публичные документы без локальной копии

- **ST21NFCB — NFC правого Joy-Con.** ST публикует только 8-страничный data brief (DocID023616, Rev. 1, Feb. 2014); полный datasheet открыто не распространяется. При проверке сервер ST обрывал загрузку, поэтому копии в репозитории нет. [Страница ST](https://www.st.com/en/secure-mcus/st21nfcb.html); [data brief](https://www.st.com.cn/resource/en/data_brief/st21nfcb.pdf).

- **STM32F038C6 — MCU Switch Lite (HDH-CPU-02).** Открытый datasheet ST для линейки `STM32F038x6` (DM00110868) доступен на странице продукта. Копии нет по той же причине: сервер ST обрывал загрузку. [Страница ST](https://www.st.com/en/microcontrollers-microprocessors/stm32f038c6.html).

- **STM32F070RBT6 — MCU док-станции HEG-CDH-MAIN-02.** Открытый datasheet ST DS10697 (Rev. 4, Apr. 2024) общий для STM32F070CB/RB/C6/F6. Локальной копии нет: сервер ST обрывал загрузку. [Страница ST](https://www.st.com/en/microcontrollers-microprocessors/stm32f070rb.html); [официальный PDF](https://www.st.com/resource/en/datasheet/stm32f070rb.pdf); [reference manual RM0360](https://www.st.com/resource/en/reference_manual/dm00091010-stm32f030x4x6x8xc-and-stm32f070x6xb-advanced-armbased-32bit-mcus-stmicroelectronics.pdf).

### Не удалось подтвердить точный документ

- **BCM20734 — Bluetooth SoC Joy-Con.** Открытый datasheet Broadcom/Cypress не найден.

- **STM32P411 — MCU правого Joy-Con.** Маркировка не совпадает с публичными part number STM32; точная модель не подтверждена.

- **Док-станция.** Для MegaChips STDP2550, Realtek RTD2172N и RTL8154B, Genesys GL3510, ROHM BM92T17, BM92T55 и BD92B17 открытые datasheet точных моделей не найдены. Для Macronix MX25L512E, MX25V2006E и Winbond 25X20CL нашлись только копии на сторонних сайтах или документы на соседние part number, поэтому они не добавлены. Для VIA Labs VL210 найден только `Preliminary Engineering Draft` Rev. 0.80 (2014) на хостинге дистрибьютора LCSC с запретом воспроизведения без разрешения VIA Labs. Копия не добавлена: [ссылка](https://atta.szlcsc.com/upload/public/pdf/source/20161119/1479540132786.pdf).
