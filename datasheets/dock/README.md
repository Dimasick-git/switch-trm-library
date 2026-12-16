# Док-станция Nintendo Switch — справочники питания

Это внешние datasheet family references для деталей, найденных в публичных teardown и BOM-анализах. Наличие документа не доказывает, что конкретная ревизия док-станции содержит тот же компонент.

- [TI TPS62150](TI_TPS62150_OLED_Dock_Buck_Datasheet.pdf) — официальный synchronous buck, 3–17 В, 1 А. В публичных разборках OLED-дока указан `TPS62150`. SHA-256: `b146908d5c5505666c9fe7d49b74edabafc6b0bbf53a3558d45f0f1eda4c9dba`.
- [TI TPS62130A](TI_TPS62130A_OLED_Dock_Buck_Reference.pdf) — официальный family reference для synchronous buck, 3–17 В, 3 А. В некоторых teardown текстах встречается `TLV62130A`; это не основание объединять две маркировки в одну exact-деталь. SHA-256: `f9b1af285622c0cf1a5991f9641a6e64c5e6d899e52cc0b1632808742019579f`.

Контекст взят из [ChargerLAB OLED dock teardown](https://www.chargerlab.com/teardown-of-original-nintendo-switch-oled-charging-dock) и [SwitchBrew Dock](https://switchbrew.org/wiki/Dock). Перед применением сверяйте exact board/revision и top marking микросхемы.
