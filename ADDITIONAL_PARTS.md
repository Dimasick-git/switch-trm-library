# Дополнительные узлы платы и дисплейной сборки

Эти позиции обнаружены сверх основного перечня. Маркировки и роли взяты из публичных разборок [Repair Wiki](https://repair.wiki/w/Nintendo_Switch), [iFixit](https://www.ifixit.com/Teardown/Nintendo+Switch+Teardown/78263) и [TechInsights](https://www.techinsights.com/blog/nintendo-switch-teardown). Где вывод относится только к HAC-001, не переносим его автоматически на Mariko/HAC-001(-01).

## PDF, добавленные в репозиторий

- **PI3USB30532ZLEX — USB 3.0/DisplayPort 1.2 matrix switch.** [Сохранённый PDF](datasheets/interfaces/Diodes_PI3USB30532_Matrix_Switch_Datasheet.pdf). В datasheet PI3USB30532 явно указана линейка/коды заказа; суффиксы объясняют ZLE и X. Документ 2015 года, 9 страниц, семейный match, не отдельная спецификация ZLEX. [Страница Diodes](https://www.diodes.com/part/view/PI3USB30532); [PDF-архив](https://datasheet4u.com/pdf/1391436/PI3USB30532.pdf).

- **BQ24193 — зарядный контроллер.** [Сохранённый datasheet TI](datasheets/power/TI_BQ24193_Battery_Charger_Datasheet.pdf), Rev. A, Nov. 2017, 50 страниц. Это точная модель BQ24193. [TI product page](https://www.ti.com/product/BQ24193); [официальный PDF](https://www.ti.com/lit/ds/symlink/bq24193.pdf).

- **MAX17050 — индикатор/оценка заряда батареи.** [Сохранённый datasheet Analog Devices/Maxim](datasheets/power/Analog_MAX17047_MAX17050_Fuel_Gauge_Datasheet.pdf), Rev. 7, 2016, 47 страниц; документ общий для MAX17047/MAX17050 и содержит сведения по MAX17050. [Страница MAX17050](https://www.analog.com/en/products/max17050.html); [официальный PDF](https://www.analog.com/media/en/technical-documentation/data-sheets/MAX17047-MAX17050.pdf).

- **TMP451 — датчик температуры.** [Сохранённый datasheet TI](datasheets/sensors/TI_TMP451_Temperature_Sensor_Datasheet.pdf), Rev. A, Dec. 2014, 43 страницы. Точное совпадение TMP451; это не отдельная автомобильная модификация TMP451-Q1. [Страница TI](https://www.ti.com/product/TMP451); [официальный PDF](https://www.ti.com/lit/gpn/TMP451).

- **BH1603FVC — датчик окружающего света.** [Сохранённый документ ROHM](datasheets/sensors/ROHM_BH1603FVC_Ambient_Light_Sensor_Datasheet.pdf), 7 страниц. Модель и корпус подтверждаются страницей производителя и PDF; номер ревизии в извлечённом содержимом не обозначен. [Страница ROHM](https://www.rohm.com/products/sensors-mems/ambient-light-sensor-ics/analog-current-output/bh1603fvc-product); [официальный PDF](https://fscdn.rohm.com/en/products/databook/datasheet/ic/sensor/light/bh1603fvc_spec-e.pdf).

- **LSM6DS3H — кандидат для IMU с top-mark SH641.** [Сохранённый кандидатный PDF](reference/candidates/LSM6DS3H_Candidate_for_SH641.pdf), Rev. 4, Feb. 2016. iFixit предлагает LSM6DS3H как вероятную идентификацию узла, а TechInsights указывает top-mark SH641; сам datasheet не связывает SH641 с LSM6DS3H. Не считать подтверждённым точным совпадением. [Архивная копия datasheet](https://www.alldatasheet.com/html-pdf/796180/STMICROELECTRONICS/LSM6DS3H/1945/1/LSM6DS3H.html).

- **LSM6DS3 — family/reference для IMU.** [Официальный ST datasheet](datasheets/sensors/ST_LSM6DS3_IMU_Datasheet.pdf), 100 страниц, описывает 3D accelerometer/gyroscope LSM6DS3. [AN4650](datasheets/sensors/ST_AN4650_LSM6DS3_Application_Note.pdf), 118 страниц, содержит register/interface и usage guidance. Эти документы технически полезны для сравнения с Switch IMU, но не доказывают, что top-mark `SH641` является exact `LSM6DS3` вместо `LSM6DS3H`.

- **Samsung KLMxGxJENB-B041 eMMC.** [PDF в репозитории](datasheets/storage/Samsung_KLMxGxJENB_B041_eMMC_Datasheet.pdf), 28 страниц, eMMC 5.1 family document; в документе прямо указаны `KLMxGxJENB-B041` и `Samsung document`. Это не открытый vendor PDF.

- **Micron MT53D512M32D2DS-053 WT:D.** [PDF в репозитории](datasheets/memory/Micron_MT53D512M32D2DS_053_WTD_LPDDR4X_Datasheet.pdf), 304 страницы, unified LPDDR4/LPDDR4X family datasheet; содержит `MT53D512M32D2` и пометку `Micron document`.

- **Micron z42m family.** [PDF в репозитории](datasheets/memory/Micron_MT53E512M32D1_Z42M_LPDDR4X_Datasheet.pdf), 296 страниц, LPDDR4X/LPDDR4 для `MT53E512M32D1`, `MT53E1G32D2`, `MT53E512M64D2`; содержит таблицу `WT:B/IT:B` и пометку `Micron document`.

- **SK hynix H9HCNNNBPUMLHR-NLE/NME/NLI/NMI.** [Family PDF в репозитории](datasheets/memory/SK_hynix_H9HCNNNBPUMLHR_NxE_NxI_LPDDR4_Datasheet.pdf), 215 страниц, `Rev. 1.1 / Sep. 2016`, 16 Gb LPDDR4, 200-ball FBGA. Ordering table прямо содержит `-NLE` (DDR4-3200, −25…85 °C), `-NME` (DDR4-3733, −25…85 °C), `-NLI` и `-NMI` (−40…95 °C). Это exact identification reference для NLE, но общий `NxE/NxI` документ с пометкой `SK hynix Confidential`, а не NLE-only datasheet.

## Документ с ограничениями на распространение

- **Samsung K4U6E3S4AA-MGCL.** Exact suffix PDF присутствует в репозитории и содержит конфиденциальную оговорку Samsung о передаче и копировании. Он помечен как **Restricted**; не распространять без письменного разрешения.

## Не удалось подтвердить точный документ

- **FT9CJ — touchscreen controller дисплейной сборки.** TechInsights указывает, что это отдельная display board и кастомное решение для Nintendo. Публичного datasheet/TRM именно FT9CJ или bus-ID `FTM3BD56` не найдено. В библиотеку добавлен только [официальный ST FingerTip family data brief](reference/candidates/ST_FingerTip_Family_Data_Brief_Candidate_for_FT9CJ.pdf), DocID028206 Rev. 1, Aug. 2015, 5 страниц; в нём нет маркировок FT9CJ/FTM3BD56, поэтому это кандидат по семейству, не точная спецификация. Атрибуция к FocalTech не подтверждена.

- **Дополнительная ревизионная оговорка.** TMP451, BH1603FVC и SH641 обнаружены в разборках HAC-001; те же точные микросхемы для Mariko/HAC-001(-01) независимо не подтверждены. PI3USB30532 и BQ24193 перечислены для HAC-001 и HAC-001(-01) в Repair Wiki, но наличие каждой ревизии следует сверять с конкретной платой.

## Joy-Con, Pro Controller, Switch Lite и док-станция

Источники маркировок:
- Joy-Con: [Switchbrew Joy-Con](https://switchbrew.org/wiki/Joy-Con) и [iFixit Switch teardown](https://www.ifixit.com/Teardown/Nintendo+Switch+Teardown/78263).
- Pro Controller: [Switchbrew Pro Controller](https://switchbrew.org/wiki/Pro_Controller).
- Switch Lite: [Switchbrew Hardware](https://switchbrew.org/wiki/Hardware) и [iFixit Lite teardown](https://www.ifixit.com/Teardown/Nintendo+Switch+Lite+Teardown/126223).
- Док-станция: [Switchbrew Dock](https://switchbrew.org/wiki/Dock), [TechInsights](https://www.techinsights.com/blog/nintendo-switch-teardown) (ранний док) и [ChargerLAB](https://www.chargerlab.com/teardown-of-original-nintendo-switch-oled-charging-dock/) (док OLED).

Ревизии Joy-Con в этих источниках не разделяются, поэтому привязка деталей к конкретной ревизии контроллера не подтверждена. Все добавленные PDF проверены: это валидные PDF без дополнительных служебных отметок.

### PDF, добавленные в репозиторий

- **BQ24072 — зарядный контроллер Joy-Con (левый и правый).** [Сохранённый datasheet TI](datasheets/power/TI_BQ24072_Joy-Con_Battery_Charger_Datasheet.pdf), SLUS810N, Rev. N, Oct. 2021, 55 страниц. Документ общий для BQ24072/73/74/75/79 и содержит точную модель BQ24072. Маркировку `CKP` на этом чипе указывают [TechInsights](https://www.techinsights.com/blog/nintendo-switch-teardown) для обоих Joy-Con и Switchbrew для Pro Controller; в таблице TI `CKP` принадлежит `BQ24072RGT` (у BQ24073 — `CKQ`, у BQ24074 — `NXK`), так что в обоих контроллерах стоит именно BQ24072. [Страница TI](https://www.ti.com/product/BQ24072); [официальный PDF](https://www.ti.com/lit/ds/symlink/bq24072.pdf).

- **MX25U4033E — SPI flash Joy-Con, 4 Mbit, 1.8 V.** [Сохранённый datasheet Macronix](datasheets/storage/Macronix_MX25U4033E_Joy-Con_SPI_Flash_Datasheet.pdf), P/N PM1755, Rev. 1.9, Jan. 12, 2016, 70 страниц. Точное совпадение part number; это PDF-копия дистрибьютора Rapid Electronics, а не файл с macronix.com. [PDF-копия](https://static.rapidonline.com/pdf/73-3760.pdf).

- **BD27400GUL — моно class-D усилитель динамика Joy-Con.** [Сохранённый datasheet ROHM](datasheets/audio/ROHM_BD27400GUL_Joy-Con_Speaker_Amplifier_Datasheet.pdf), Rev. 004, May 2017, 22 страницы. Точное совпадение; iFixit нашёл чип на плате правого Joy-Con. [Страница ROHM](https://www.rohm.com/products/audio-video/audio-amplifiers/speaker-amplifiers/portable-amplifiers/bd27400gul-product); [официальный PDF](https://fscdn.rohm.com/en/products/databook/datasheet/ic/audio_video/audio_amplifier/bd27400gul-e.pdf).

- **ICM-20600 — кандидат для IMU раннего Joy-Con.** [Сохранённый datasheet TDK InvenSense](reference/candidates/TDK_ICM-20600_IMU_Candidate_for_Joy-Con.pdf), DS-000184, Rev. 1.1, May 2021, 57 страниц. [Andrews-Cooper](https://www.andrews-cooper.com/tech-talks/ac-teardowns-inside-the-nintendo-switch-joy-con) указывает в раннем Joy-Con маркировку `IM-20600`, а Switchbrew — `LSM6DS3H` (его datasheet уже лежит в `datasheets/sensors/`). Связь `IM-20600` ↔ ICM-20600 производителем не подтверждена, поэтому документ — кандидат, а не точное совпадение. TDK помечает ICM-20600 как not recommended for new designs. [Страница TDK](https://product.tdk.com/en/search/sensor/mortion-inertial/imu/info?part_no=ICM-20600); [PDF-копия](https://cdn.components.ru/media/PDF/2182852.pdf).

- **BM92T10MWV-Z — USB Type-C Power Delivery controller Switch Lite.** [Сохранённый datasheet ROHM](datasheets/interfaces/ROHM_BM92T10MWV_USB-PD_Controller_Lite_Datasheet.pdf), Rev. 002, Mar. 2017, 34 страницы. Маркировку `BM92T10MWV-Z` для HDH-CPU-02 даёт iFixit; ремонтные источники для Lite называют `M92T36` (см. [DOCUMENT_DISCOVERY.md](DOCUMENT_DISCOVERY.md), раздел 5), так что на разных платах Lite может стоять разный чип. [Официальный PDF](https://fscdn.rohm.com/en/products/databook/datasheet/ic/interface/usb_pd/bm92t10mwv-e.pdf).

- **RP602Z330C — buck-boost DC/DC 3.3 V Switch Lite.** [Сохранённый datasheet Nisshinbo (ex-Ricoh)](datasheets/power/Nisshinbo_RP602Z330C_Buck-Boost_Lite_Datasheet.pdf), No. EA-353-251006, Oct. 2025, 34 страницы. Документ общий для RP602x; вариант `RP602Z330C` (маркировка EN) указан в таблице part marking. Маркировку для HDH-CPU-02 даёт iFixit. [Официальный PDF](https://www.nisshinbo-microdevices.co.jp/en/pdf/datasheet/rp602-ea.pdf).

- **RP602Z330C / EN — официальный part-marking документ.** [Сохранённая таблица маркировок Nisshinbo](datasheets/power/Nisshinbo_RP602Z_Part_Marking.pdf), Ver. A, 2 страницы; таблица прямо сопоставляет `RP602Z330C` с top-mark `EN`. Это отдельный marking reference, не дубликат основного electrical datasheet. [Официальный PDF](https://www.nisshinbo-microdevices.co.jp/en/pdf/mark/me-rp602z.pdf).

- **CYW20734 / BCM20734 — Bluetooth SoC Joy-Con и Pro Controller.** [Сохранённый datasheet Infineon (Cypress)](datasheets/wireless/Infineon_CYW20734_Joy-Con_Pro_Controller_Bluetooth_Datasheet.pdf), Document Number 002-14874, Rev. *S, Oct. 2016, 51 страница. Чип BCM20734 в обоих Joy-Con указывают iFixit и TechInsights, в Pro Controller Switchbrew видит маркировку `BCM20734UA1`. [PDF Infineon](https://www.infineon.com/dgdl/Infineon-CYW20734_Single-Chip_Bluetooth_Transceiver_for_Wireless_Input_Devices_Datasheet-AdditionalTechnicalInformation-v20_00-EN.pdf?fileId=8ac78c8c7d0d8da4017d0ee2030d683e).

- **CYW20734/CYW20735 OTA и HID references.** [AN214896](datasheets/wireless/Infineon_AN214896_CYW20734_OTA_Firmware_Update.pdf) — официальный 12-страничный OTA application note; [CYW2073X HID firmware upgrade reference](datasheets/wireless/Infineon_CYW2073X_HID_Firmware_Upgrade_Reference.pdf) — 27-страничный Cypress/Broadcom документ по обновлению HID firmware. Они дополняют exact CYW/BCM20734 datasheet, но не являются Switch firmware dumps и не добавляют новый exact part.

- **ST21NFCB — NFC правого Joy-Con.** [Сохранённый data brief ST](datasheets/wireless/ST_ST21NFCB_Joy-Con_NFC_Data_Brief.pdf), DocID023616, Rev. 1, Feb. 2014, 8 страниц. Это краткое описание; полного datasheet в открытых источниках нет. [Страница ST](https://www.st.com/en/secure-mcus/st21nfcb.html).

- **ST21NFCD — NFC Switch Lite.** [Сохранённый data brief ST](datasheets/wireless/ST_ST21NFCD_Lite_NFC_Data_Brief.pdf), DocID030297, Rev. 2, Feb. 2017, 3 страницы. Маркировку даёт iFixit; Switchbrew указывает для Lite NFC-чип с маркировкой `NFCDDR A92089 19`, вероятно это тот же компонент. Полного datasheet в открытых источниках нет. [Страница ST](https://www.st.com/en/secure-mcus/st21nfcd.html).

- **MAX77620HEWJ — primary PMIC Switch Lite.** Маркировка `MAX77620HEWJ` прямо указана в iFixit teardown HDH-CPU-02. Общая ссылка Analog Devices на семейство `MAX77620` сохранена в [SOURCES.md](SOURCES.md), но exact electrical datasheet с покрытием Nintendo suffix `HEWJ` публично не подтверждён. Торговые карточки Y-IC/Ariat-Tech не считаются datasheet и в библиотеку не добавляются. [iFixit Lite teardown](reference/teardown/Nintendo_Switch_Lite_iFixit_Teardown.pdf).

- **B1913 GCBRG HAC STD T1056719A1 — candidate secure/game-card MCU marking.** Маркировка видна в iFixit teardown Switch Lite и описана там как вероятный secure MCU. Производитель, точный part number и electrical datasheet не подтверждены; запись хранится только как candidate/reference и не выдаётся за exact ASIC document. [iFixit Lite teardown](reference/teardown/Nintendo_Switch_Lite_iFixit_Teardown.pdf).

- **ABLIC S-1318 — LDO-регулятор Pro Controller (маркировка `D1878`).** [Сохранённый datasheet ABLIC](datasheets/power/ABLIC_S-1318_Pro_Controller_LDO_Datasheet.pdf), Rev. 1.3, 2023, 42 страницы. Серия выпускается в корпусе HSNT-4(1010), который указывает Switchbrew; таблицы маркировок в datasheet нет, поэтому сопоставление `D1878` ↔ S-1318 дано только по Switchbrew. [Официальный PDF](https://www.ablic.com/en/doc/datasheet/voltage_regulator/S1318_E.pdf).

### PDF для док-станции

Маркировки на корпусах сверены с таблицами Package Option / Part Marking в самих datasheet.

- **TLV62130A — step-down DC/DC 3 A, ранний док и док OLED.** [Сохранённый datasheet TI](datasheets/power/TI_TLV62130A_Dock_Buck_Converter_Datasheet.pdf), SLVSB74H, Rev. H, Jun. 2018, 41 страница. TechInsights и ChargerLAB указывают маркировку `VUNI`; в таблице TI она принадлежит `TLV62130ARGT`. [Страница TI](https://www.ti.com/product/TLV62130A); [официальный PDF](https://www.ti.com/lit/ds/symlink/tlv62130a.pdf).

- **TLV62150A — step-down DC/DC 1 A, док OLED.** [Сохранённый datasheet TI](datasheets/power/TI_TLV62150A_OLED_Dock_Buck_Converter_Datasheet.pdf), SLVSB71E, Rev. E, Sep. 2016, 41 страница. ChargerLAB называет чип `TPS62150`, но его маркировка `VUOI` в таблицах TI принадлежит `TLV62150ARGT`; у TPS62150 маркировки другие (`QUA`, `PA8I`). [Страница TI](https://www.ti.com/product/TLV62150A); [официальный PDF](https://www.ti.com/lit/ds/symlink/tlv62150.pdf).

- **TLV62568P — step-down DC/DC 1 A с Power Good, док OLED.** [Сохранённый datasheet TI](datasheets/power/TI_TLV62568P_OLED_Dock_Buck_Converter_Datasheet.pdf), SLVSD89B, Rev. B, Nov. 2017, 31 страница. ChargerLAB указывает `TLV62568` с маркировкой `18N`; по таблице TI `18N` — это вариант `TLV62568PDRL` (у обычного TLV62568 маркировка `18L`). [Страница TI](https://www.ti.com/product/TLV62568); [официальный PDF](https://www.ti.com/lit/ds/symlink/tlv62568.pdf).

- **BD2242G — high-side power switch USB-A, док OLED (две штуки).** [Сохранённый datasheet ROHM](datasheets/power/ROHM_BD2242G_OLED_Dock_USB_Power_Switch_Datasheet.pdf), Rev. 006, Nov. 2020, 31 страница; документ общий для BD2222G/BD2242G/BD2243G. Маркировка `AY` по ChargerLAB совпадает с таблицей ROHM для BD2242G. [Страница ROHM](https://www.rohm.com/products/power-management/power-management-switch-ics/1-channel-high-side-switch-ics/bd2242g-product); [официальный PDF](https://fscdn.rohm.com/en/products/databook/datasheet/ic/power/power_switch/bd2242g-e.pdf).

- **VIA Labs VL210 / VL210-Q4 / VL210N-Q4 — USB 3.0 hub controller Dock.** [Сохранённый exact datasheet](datasheets/interfaces/VIA_Labs_VL210_USB_3_Hub_Datasheet.pdf), 18 страниц, Revision 0.80, March 31, 2014; документ прямо озаглавлен `VL210 USB 3.0 Hub Controller` и указывает VIA Labs. OLED-вариант `VL210N-Q4` подтверждён разборкой как близкая/маркировочная версия; отдельный документ для suffix `N-Q4` не найден. [Публичный PDF-источник](http://ftp3.us.freebsd.org/pub/misc/bitsavers/components/viaTechnologies/VL210_USB_3.0_Hub_201403.pdf).

- **Realtek RTL8153-CG — USB Gigabit Ethernet family reference.** [PDF-копия](datasheets/interfaces/Realtek_RTL8153_CG_Datasheet.pdf), документ `RTL8153-CG Datasheet 1.1`, 33 страницы по PDF-метаданным; document. Это не exact `RTL8154B`, а соседнее USB-Ethernet семейство.

- **Realtek RTL8153B-VB-CG — USB Gigabit Ethernet family reference.** [PDF-копия](datasheets/interfaces/Realtek_RTL8153B_VB_CG_Datasheet.pdf), Rev. 1.4, 35 страниц; document. Это не exact `RTL8154B`, но наиболее близкий найденный document Realtek.

- **Realtek RTD2171U — USB-C/DP-to-HDMI reference design.** [PDF-копия](datasheets/display/Realtek_RTD2171U_C2HDMI_Reference_Design.pdf), 1-страничная схема/reference design. Это соседний reference design, не exact `RTD2172N`; добавлен только как контекст для DP-to-HDMI семейства.

- **STM32F070RBT6 — MCU док-станции HEG-CDH-MN-02.** [Сохранённый datasheet ST](datasheets/mcu/ST_STM32F070RB_OLED_Dock_MCU_Datasheet.pdf), DS10697, Rev. 4, Apr. 2024, 84 страницы; документ общий для STM32F070CB/RB/C6/F6. Маркировку для дока OLED дают Switchbrew и ChargerLAB. [Страница ST](https://www.st.com/en/microcontrollers-microprocessors/stm32f070rb.html); [reference manual RM0360](https://www.st.com/resource/en/reference_manual/dm00091010-stm32f030x4x6x8xc-and-stm32f070x6xb-advanced-armbased-32bit-mcus-stmicroelectronics.pdf) (без PDF-копии).

### PDF, добавленные по оставшимся позициям

- **STM32L052C6 — MCU Pro Controller (маркировка `32LP052`).** [Сохранённый datasheet ST](datasheets/mcu/ST_STM32L052C6_Pro_Controller_MCU_Datasheet.pdf), DS10182 Rev. 10, 150 страниц; семейство STM32L052x6/x8, таблица Device summary явно включает `STM32L052C6`. [Официальный PDF ST](https://www.st.com/resource/en/datasheet/stm32l052c6.pdf).

- **STM32F038C6 — MCU Switch Lite (HDH-CPU-02).** [Сохранённый datasheet ST](datasheets/mcu/ST_STM32F038C6_Switch_Lite_MCU_Datasheet.pdf), STM32F038x6, DocID026079 Rev. 5, 102 страницы; таблица Device summary включает `STM32F038C6`, корпус LQFP48. [Официальный PDF ST](https://www.st.com/resource/en/datasheet/stm32f038c6.pdf).

- **LD39020D — LDO в Joy-Con и раннем доке.** [Сохранённый datasheet ST](datasheets/power/ST_LD39020_LDO_Datasheet.pdf), DS9956 Rev. 6, 29 страниц; точное семейство `LD39020`, 200 mA, вход 1.5–5.5 V. [Официальный PDF ST](https://www.st.com/resource/en/datasheet/ld39020.pdf).

- **STDP2550 — MyDP/DisplayPort-to-HDMI converter в Dock.** [Сохранённый ST data brief](datasheets/display/ST_STDP2550_MyDP_to_HDMI_Data_Brief.pdf), DocID023732 Rev. 2, 8 страниц; содержит точный базовый код `STDP2550` и order codes STDP2550-AC/-ACT. Это публичный data brief, не полный document datasheet и не доказательство конкретного суффикса `-AD/-ADT` в конкретной плате. [Копия PDF](https://datasheet.octopart.com/STDP2550-AD-STMicroelectronics-datasheet-16348532.pdf).

- **STDP2550 — exact datasheet Rev. 03b (Rev. H).** [PDF-копия](datasheets/display/Kinetic_STDP2550_Rev03b_Datasheet.pdf), 48 страниц, April 2020; в документе указана ревизия и маркировка производителя, order codes `STDP2550-AD/-ADT`, корпус 81 VFBGA 5×5 mm. Сохранён в в каталогем архиве.

- **Macronix MX25L512E — 512 Kbit Serial NOR Flash.** [Сохранённый datasheet Macronix](datasheets/flash/Macronix_MX25L512E_512Kb_Serial_Flash_Datasheet.pdf), PM1669 Rev. 1.4, 49 страниц; 2.7–3.6 V, до 104 MHz, варианты SOP/USON/TSSOP. [Официальный PDF Macronix](https://www.macronix.com/Lists/Datasheet/Attachments/8654/MX25L512E,%203V,%20512Kb,%20v1.4.pdf).

- **Macronix MX25V2006E — 2 Mbit Serial NOR Flash.** [Сохранённый datasheet Macronix](datasheets/flash/Macronix_MX25V2006E_2Mb_Serial_Flash_Datasheet.pdf), PM1709 Rev. 1.3, 49 страниц; 2.35–3.6 V, до 75 MHz, 4-KB sectors. [Проверенная копия PDF Digi-Key](https://media.digikey.com/pdf/data%20sheets/macronix/mx25v2006e.pdf).

- **Genesys GL3510-OSY52 — USB 3.1 Gen 1 Hub Controller в Dock.** [PDF-копия](datasheets/usb/Genesys_GL3510_OSY52_Datasheet.pdf), 30 страниц; точный текст `GL3510-52`, order code `GL3510-OSY52`, документ Genesys Logic с ограничениями производителя на воспроизведение.

### Не удалось подтвердить точный документ

- **STM32P411 — MCU правого Joy-Con.** Маркировка не совпадает с публичными part number STM32; точная модель не подтверждена.

- **Остаток проверки.** Для `STM32P411` exact part number ST не подтверждён; ближайший публичный документ — STM32F411, его нельзя выдавать за `P411`. Для `RTD2172N`, `RTL8154B` и `BD92B17` exact PDF производителя не найден. Маркировки и роли OLED Dock подтверждены [Switchbrew](https://switchbrew.org/wiki/Dock) и [ChargerLAB](https://www.chargerlab.com/teardown-of-original-nintendo-switch-oled-charging-dock); [официальный каталог Realtek](https://www.realtek.com/download/List?cate_id=585) подтверждает семейство RTL8154/RTL8154B, но не даёт exact PDF. Для RTD2172N есть только [каталожная запись RTD2172N-CG](https://www.hkinventory.com/p/d/RTD2172NCG.htm) без datasheet. Для Lotus3 найдены три именованных PDF-ссылки `Lotus3ver10_Mar16.pdf`, `Lotus3Ver11_Mar22.pdf`, `Lotus3Ver12_Mar28.pdf`, но текущий хост 4PDA отвечает 404/проверкой доступа, поэтому файлы пока не добавлены: [ver10](https://4pda.to/forum/dl/post/29768684/Lotus3ver10_Mar16.pdf), [ver11](https://4pda.to/forum/dl/post/29768685/Lotus3Ver11_Mar22.pdf), [ver12](https://4pda.to/forum/dl/post/29768686/Lotus3Ver12_Mar28.pdf). Для VIA Labs VL210 exact PDF уже добавлен выше.

- **Winbond W25X20CL — 2 Mbit Serial Flash.** [Сохранённый PDF](datasheets/flash/Winbond_W25X20CL_2Mb_Serial_Flash_Datasheet.pdf), 50 страниц, Publication Release Date 2015-08-06, Revision F; текст документа точно озаглавлен `W25X20CL`, 2.3–3.6 V, 4-KB sectors, Dual I/O SPI. Файл скачан через публичный AllDatasheet Download endpoint; metadata viewer содержит имя варианта `W25X20CLUXIG-TR`, но содержимое самого документа — общий exact datasheet `W25X20CL`.

## Устройства из таблицы I2C Switchbrew

Источник — таблица `I2cDevice` на странице [Switchbrew Bus services](https://switchbrew.org/wiki/Bus_services): в ней перечислены I2C-устройства, к которым обращается системное ПО, с номером шины, адресом и списком платформ (Icosa — ранняя Switch, Iowa — Mariko, Hoag — Lite, Aula — OLED). Адреса из таблицы сверены с адресами в самих datasheet, поэтому можно определить конкретный вариант чипа. Все PDF скачаны с сайтов производителей и проверены: PDF-файлы проверены по структуре и part number.

### PDF, добавленные в репозиторий

- **BH1730FVC — цифровой датчик окружающего света (I2C 1:0x29), Icosa/Hoag/Iowa/Aula.** [Сохранённый datasheet ROHM](datasheets/sensors/ROHM_BH1730FVC_Ambient_Light_Sensor_Datasheet.pdf), Rev. 001, Jun. 2016, 23 страницы. Slave address `0101001` (0x29) в datasheet совпадает с таблицей Switchbrew. iFixit на ранней плате определил `BH1603FVC` (аналоговый датчик без I2C, его datasheet тоже лежит в `datasheets/sensors/`), а системное ПО работает с BH1730 по I2C; какой датчик стоит на конкретной плате, нужно проверять по маркировке. [Официальный PDF](https://fscdn.rohm.com/en/products/databook/datasheet/ic/sensor/light/bh1730fvc-e.pdf).

- **NCT72 — датчик температуры (I2C 0:0x4C), все платформы.** [Сохранённый datasheet onsemi](datasheets/sensors/onsemi_NCT72_Temperature_Sensor_Datasheet.pdf), NCT72/D, Rev. 6, Feb. 2026, 22 страницы. Switchbrew даёт NCT72 тот же адрес 0x4C, что и TMP451, то есть это взаимозаменяемая альтернатива на той же позиции. По datasheet адрес 0x4C у обычного NCT72, а у варианта NCT72D — 0x4D, поэтому речь о NCT72 без суффикса D. [Официальный PDF](https://www.onsemi.com/pdf/datasheet/nct72-d.pdf).

- **FAN53528 — I2C-программируемый buck-регулятор питания RAM (I2C 4:0x52), Hoag/Iowa/Aula.** [Сохранённый datasheet onsemi](datasheets/power/onsemi_FAN53528_RAM_Buck_Regulator_Datasheet.pdf), FAN53528/D, Rev. 4, Feb. 2025, 20 страниц. Switchbrew указывает адрес 0x52, а для прошивок 4.0.0–8.0.0 — запись `A4` (8-битная форма того же адреса). По таблице I2C Slave Address в datasheet адрес `A4` имеют варианты FAN53528DUC/EUC/GUC, а у FAN53528BUC — `A0`, поэтому вариант BUC исключён. onsemi помечает FAN53528 как Last Shipments. [Страница onsemi](https://www.onsemi.com/products/power-management/dc-dc-power-conversion/converters/FAN53528); [официальный PDF](https://www.onsemi.com/pdf/datasheet/fan53528-d.pdf).

- **MAX77801 — buck-boost регулятор питания аудиокодека ALC5639 (I2C 4:0x18), только Aula (OLED), прошивки 12.0.0+.** [Сохранённый datasheet Analog Devices](datasheets/power/ADI_MAX77801_OLED_Audio_Buck-Boost_Datasheet.pdf), 19-7515, Rev. 8, Jun. 2023, 31 страница. 7-битный slave address 0x18 в datasheet совпадает с таблицей Switchbrew. [Страница ADI](https://www.analog.com/en/products/max77801.html).

### Публичный документ в библиотеке: factory/debug only

- **INA226 — монитор тока и напряжения (I2C шина 1, адреса 0x40–0x4E).** [Сохранённый datasheet TI](datasheets/power/TI_INA226_Current_Monitor_Datasheet.pdf), Rev. C, revised Aug. 2026, 41 страница. В таблице Switchbrew эти устройства отмечены как `Factory`: они используются на заводских и отладочных платах, а не в розничных консолях. [Страница TI](https://www.ti.com/product/INA226); [официальный PDF](https://www.ti.com/lit/ds/symlink/ina226.pdf).

### Не удалось подтвердить точный документ

- **BM92Txx family — related ROHM USB Type-C/PD controller outline.** [Сохранённый family outline](datasheets/interfaces/ROHM_BM92Txx_USB-PD_Controller_Family_Outline.pdf), 1 страница; документ официально описывает серию BM92Txx и перечисляет BM92T10MWV, BM92T20MWV, BM92T30MWV и BM92T50MWV. Он добавлен как общий related reference для `M92T36/BM92T36` и `BM92T17`, но не выдаётся за их exact datasheet. [Официальный PDF ROHM](https://www.rohm.com/documents/11303/3474435/58F8001E_USB_ss_EN.pdf).

- **BM92T50MWV — related USB-PD controller datasheet для BM92T55.** [Сохранённый datasheet ROHM](datasheets/interfaces/ROHM_BM92T50MWV_USB-PD_Controller_Datasheet.pdf), 10 страниц; содержит технические параметры `BM92T50MWV`, но не part number `BM92T55`, поэтому хранится только как family/near reference. [PDF-копия](https://www.mouser.com/datasheet/2/348/bm92t50mwv-e-1139948.pdf).

- **BM92T30MWV — USB-PD controller name in Switch software (I2C 0:0x18).** [Сохранённый datasheet](datasheets/interfaces/ROHM_BM92T30MWV_USB-PD_Controller_Datasheet.pdf), exact BM92T30MWV, Rev. 001, 30 Jul. 2015, 31 pages; public PDF copy hosted by Mouser. Это не доказывает, что физически на каждой плате стоит именно BM92T30MWV: разборки указывают `BM92T36` на ранней плате и `BM92T10MWV-Z` на Lite.

- **BM92T36/M92T36, BM92T17 и BM92T55.** Публичный exact datasheet для этих маркировок не найден. Наличие документа BM92T30MWV выше не означает, что он покрывает другие номера; семейные страницы ROHM не подтверждают их точные характеристики.

- **FTM3BD56 — контроллер сенсорного экрана (I2C 2:0x49), Icosa/Hoag/Iowa/Aula.** Это контроллер семейства ST FingerTip; открытый datasheet точной модели не найден.

## Предохранитель USB-C

- **Panasonic ERBRD2R00X — микропредохранитель 2 A, корпус 0402; distributor SKU P15123CT-ND.** [Сохранённый datasheet Panasonic](datasheets/power/Panasonic_ERBRD2R00X_USB-C_Fuse_Datasheet.pdf), серия ERB RD/RE/RG, 8 страниц. DigiKey связывает SKU P15123CT-ND с MPN ERBRD2R00X; Repair Wiki приводит P15123CT для USB-C protection на HAC-001/HAC-001(-01). `P15123CT` здесь — distributor SKU, не подтверждённая маркировка корпуса. [Карточка Panasonic](https://industrial.panasonic.com/ww/products/pt/fuses/models/ERBRD2R00X); [официальный PDF](https://industrial.panasonic.com/cdbs/www-data/pdf/AFA0000/AFA0000C7.pdf); [DigiKey mapping](https://www.digikey.com/en/products/detail/panasonic-industry/ERB-RD2R00X/2796785); [Repair Wiki](https://repair.wiki/w/Nintendo_Switch).

## Дисплей: подсветка и питание панели

Точные маркировки этих узлов в открытых teardown не опубликованы. Ниже — кандидаты по ремонтным форумам; они проверены только по функции и корпусу, а не по маркировке на конкретной плате. PDF скачаны с сайтов производителей, PDF-файлы проверены по структуре и part number.

- **TPS61162A / TPS61163A — кандидат на драйвер подсветки LCD (ранняя Switch).** [Сохранённый datasheet TI](reference/candidates/TI_TPS61162A_TPS61163A_Backlight_Driver_Candidate.pdf), SLVSC26B, Rev. B, May 2024, 36 страниц; один документ описывает оба варианта (TPS61162A — с PWM-управлением яркостью, TPS61163A — с однопроводным интерфейсом EasyScale), корпус DSBGA-9. На Tronics Fix Forum опытный ремонтник по памяти называет микросхему подсветки [TPS61162A](https://www.tronicsfixforum.com/t/anyone-know-what-this-chip-is/3818) и пишет, что её можно заменить на TPS61163A; в [другой теме](https://www.tronicsfixforum.com/t/need-info-on-missing-chip/6111) участник сообщает, что после замены на TPS61163A экран заработал, а в [третьей](https://www.tronicsfixforum.com/t/lost-components/11558) обвязку подбирают по этому datasheet (дроссель 4.7 µH). Маркировкой на плате и производителем это не подтверждено. Для OLED продавцы запчастей указывают микросхему подсветки с маркировкой `PF3I`; с TPS6116xA она не сопоставлена. [Страница TI TPS61163A](https://www.ti.com/product/TPS61163A); [официальный PDF](https://www.ti.com/lit/ds/symlink/tps61163a.pdf).

- **BD8316GWL — кандидат на питание (bias) LCD-панели.** [Сохранённый datasheet ROHM](datasheets/display/ROHM_BD8316GWL_Datasheet.pdf), редакция от 03.08.2012, 23 страницы. Это двухканальный step-up + inverting DC/DC, то есть типичный источник положительного и отрицательного напряжения для LCD. Ремонтные форумы называют «8316»/BD8316GWL микросхемой питания LCD; точная позиция на плате не подтверждена. [Страница ROHM](https://www.rohm.com/products/power-management/switching-regulators/integrated-fet/boost-converters/bd8316gwl-product); [официальный PDF](https://fscdn.rohm.com/en/products/databook/datasheet/ic/power/switching_regulator/bd8316gwl-e.pdf).

- **Amelin E555HBM2 — AMOLED panel reference candidate.** [Сохранённый 16-страничный PDF](reference/candidates/Amelin_E555HBM2_AMOLED_Panel_Reference_Candidate.pdf), Shenzhen Amelin Electronic Technology, model `E555HBM2`, version 05: 5.55-inch 720×1280 AMOLED, 30-pin MIPI-related panel specification, revision history, pin assignment, optical/electrical characteristics и drawing. Панель похожа по разрешению/интерфейсу на раннюю Switch, но публичного доказательства, что именно E555HBM2 установлена в серийной Nintendo Switch, нет; хранится только как reference/candidate, не exact Switch panel document. SHA-256: `5b6c191d1ac437354358c4077b58440ebca1121601c116c61ac0124179fe1c52`. [Публичный PDF-источник](http://17859535.s21d-17.faiusrd.com/0/ABUIABA9GAAg6qvl3gUo2Pu0kwE?f=5.55inch+AML-E555HBM2.pdf&v=1540969969).

## Прочее питание платы

- **MAX8969 — boost-преобразователь 5 V для вентилятора и зарядки Joy-Con (Mariko).** [Сохранённый datasheet Analog Devices](datasheets/power/ADI_MAX8969_Mariko_5V_Boost_Datasheet.pdf), 19-6038, Rev. 7, Apr. 2020, 18 страниц. По [Tronics Fix Forum](https://www.tronicsfixforum.com/t/info-board-diagram-and-part-numbers/91) на плате Mariko стоит чип с маркировкой `+AJZxxx`; участники форума сопоставляют `+AJZ` с MAX8969EWL50+, а `+ALJ` — с MAX8969EWL53+ (последние три символа — date code). По таблице вариантов в datasheet EWL50+ даёт на выходе 5.0 V, а EWL53+ — 5.3 V, что согласуется с цепью 5 V. Маркировок корпуса в datasheet нет, поэтому сопоставление `AJZ` ↔ EWL50+ остаётся по данным форума. [Страница ADI](https://www.analog.com/en/products/max8969.html).

## Разъём eMMC

- **Molex 500913-0302 — 30-контактный разъём eMMC на плате.** [Сохранённый part-detail лист Molex](datasheets/connectors/Molex_5009130302_eMMC_Connector_Part_Detail.pdf), 2 страницы, опубликован на molex.com 05.02.2013. Это SlimStack Board-to-Board Receptacle, 0.40 мм шаг, два ряда, 30 контактов, высота стыка 1.80 мм, фосфористая бронза с золотым покрытием, 30 циклов сочленения, корпус из высокотемпературного термопласта. [Switchbrew Hardware](https://switchbrew.org/wiki/Hardware) называет этот же номер (`Molex 5009130302`) гнездом, в которое вставляется плата eMMC, и приводит распиновку разъёма: 30 контактов, из них `3.3 V` на 1/30, `1.8 V` на 15/16, `CLK`, `CMD`, `DAT0…DAT7`, `DAT_STRB` и `RESET` на остальных. [Карточка Molex](https://www.molex.com/en-us/products/part-detail/5009130302); [PDF-копия на Octopart](https://datasheet.octopart.com/500913-0302-Molex-datasheet-15648426.pdf).

  Это именно part-detail лист, а не полный комплект документов: в нём указаны только номера `PS-500913-001`, `RPS-500913-003/005/006` и `SD-500913-001/002`, сами product specification и sales drawing отдельно не приложены, и скачать их с molex.com из этого окружения не удалось. Электрические пределы по току и напряжению в сохранённом листе не приведены.

## Дополнительная проверка power/charging

Подробный аудит новых позиций и оставшихся exact-datasheet пробелов вынесен в [`POWER_CHARGING_DISCOVERY.md`](POWER_CHARGING_DISCOVERY.md). В текущем проходе добавлен официальный PDF `TPD2E1B06DRLR`; `MCZ1210DH900L2TA0G`, `MCZ0605AH900SDT000` и `NSR05F40` подтверждены техническими страницами производителей, но относятся к EMI/diode parts, а не к PMIC.

## Samsung display-power service schematics: S2DOS04

- **S2DOS04 — сервисная схема Samsung SM-A520F OLED/display power.** [Сохранённый PDF](datasheets/display/Samsung_SM-A520F_S2DOS04_OLED_Display_Service_Schematic.pdf), 10 страниц. Компонент `U7015 S2DOS04` показан в OLED/display rail. Это board service schematic, **не exact electrical datasheet** производителя. [Источник-зеркало](https://www.tamiraat.com/_static/repository/other/1398/11/07/jaqjlusx.siv.pdf).

- **S2DOS04 — сервисная схема Samsung SM-A530F OLED/display power.** [Сохранённый PDF](datasheets/display/Samsung_SM-A530F_S2DOS04_OLED_Display_Service_Schematic.pdf), 10 страниц. Компонент `U7094 S2DOS04` показан вместе с OLED rail. Схема независимо подтверждает pin/function context, но **не является exact datasheet** производителя. [Источник-зеркало](https://raw.githubusercontent.com/bizoonydb/db/main/SM-A530F_sch.pdf).
