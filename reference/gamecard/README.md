# Lotus3 / Game Card BridgeASIC

## Reconstructed page capture

[`Lotus3_BridgeASIC_Specification_Reconstructed_Page_Captures.pdf`](./Lotus3_BridgeASIC_Specification_Reconstructed_Page_Captures.pdf) — трёхстраничный PDF, собранный из оригинальных изображений страниц, предоставленных владельцем библиотеки. Страницы содержат:

1. Overview: питания, токи, eMMC host interface, Nintendo custom memory interface, скорости, T1/T2 security, Cortex-M3, ROM/OTP/SRAM, CSP48.
2. Pin Configurations: полная распиновка корпуса CSP48 6×8.
3. Pin Description и Block Diagram: электрические свойства выводов, eMMC I/F, FIFO, Card Memory I/F, Cortex-M3, ROM, OTP, instruction RAM и random seed generator.

Это **не байтовая копия исходного leaked PDF**: оригинальный файл Lotus3 revision 1.0/1.1/1.2 пока не получен, а 4PDA-зеркала отдают anti-bot HTML вместо `%PDF-`. Поэтому файл назван `Reconstructed_Page_Captures`, а не exact/original datasheet. Его назначение — сохранить техническое содержимое утраченных страниц и сделать provenance проверяемым в публичной библиотеке. Статус reconstructed не означает подтверждённое право на дальнейшее распространение исходного leaked документа.

### Проверка

- Тип: PDF 1.4, 3 страницы.
- Автор metadata: `Dimasick-git`.
- SHA-256: `e4051fcf2d56f6b90af76e66c1986f8a391d58895622bd75852671b40676e6f8`.
- Исходные user-supplied captures: `1.png`, `2.jpg`, `3.jpg`; страницы встроены в PDF без OCR-перерисовки.

### Provenance

- [RetroReversing — Nintendo Switch Game Card Leak](https://www.retroreversing.com/switch-game-card-data-sheets)
- [Switchbrew — Lotus3](https://switchbrew.org/wiki/Lotus3)
- [4PDA post with the Lotus3 attachment inventory](https://4pda.to/forum/index.php?showtopic=900987&view=findpost&p=127302333)

Техническая атрибуция к Lotus3/BridgeASIC основана на совпадении архитектуры: eMMC JEDEC host side, 8-bit Nintendo custom memory bus, Cortex-M3, OTP/ROM/SRAM, T1/T2 security и CSP48 pinout. Точный document title, part number и revision на присланных страницах не видны.
