# Nintendo Switch dock firmware dumps

Эти бинарные файлы опубликованы на Switchbrew как community-collected dumps для оригинального дока. Они не являются официальными release packages и не должны автоматически прошиваться в док. Файлы добавлены как reference-артефакты; содержимое не исполнялось.

Switchbrew связывает их с `HAC-CDH-MAIN-01` и firmware 1.0.0 оригинального дока. Не считать их прошивками LAN-дока `HEG-007`/`HEG-CDH-MAIN-02`: Nintendo отдельно пишет, что обновляемым является только док с LAN-портом.

- [Dock.512K.bin](Dock.512K.bin) — 65,536 bytes, SHA-256 `575f0c3730c55856ee3e948d5cc24569650291c3d1e52f0813f84be834a1d38c`. Switchbrew file page: [Dock.512K.bin](https://switchbrew.org/wiki/File:Dock.512K.bin). На странице указано: dock USB hub config flash for system firmware 1.0.0; текущий файл имеет 64 KiB, несмотря на имя `512K`.
- [Dock.2M.bin](Dock.2M.bin) — 262,144 bytes, SHA-256 `f4d1b4593c095b2ca760e72f03fbff4d501af8d9165923aa48fc9b0fe8c93a38`. Switchbrew file page: [Dock.2M.bin](https://switchbrew.org/wiki/File:Dock.2M.bin). Не путать название файла с фактическим размером текущего опубликованного объекта: скачано 256 KiB.
- [Dock.stm.08000000-08008000.bin](Dock.stm.08000000-08008000.bin) — 32,768 bytes, SHA-256 `65cb9f65888d8fcd43a9fd8d474207e0c409f744b5f320a6965a0933da7a8369`.

Для точного анализа перед использованием нужно сверить SHA-256 с текущей страницей Switchbrew и проверить, не изменился ли файл. Не запускать как программу и не использовать для перепрошивки без подтверждения модели, ревизии платы и резервной копии.

## Источник и ограничения

Родительская статья [Switchbrew Dock](https://switchbrew.org/wiki/Dock) связывает оригинальный док с `HAC-CDH-MAIN-01`/`HAC-CDH-MAIN-10`, описывает `STDP2550`, `VL210`, `GL3510`, `MX25L512E`, `MX25V2006E` и отдельные STM32 memory regions. Для OLED LAN-дока используются другие обозначения и компоненты, включая `HEG-CDH-MAIN-02`, `RTD2172N`, `RTL8154B` и `STM32F070RBT6`; эти дампы нельзя автоматически к нему привязывать.
