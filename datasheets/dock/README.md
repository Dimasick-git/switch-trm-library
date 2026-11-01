# Dock power datasheets

These are external manufacturer references for parts identified in public teardown BOMs. They are not proof that every dock revision populates the same device.

- [TI TPS62150](TI_TPS62150_OLED_Dock_Buck_Datasheet.pdf) — official 3–17 V, 1 A synchronous buck datasheet; public OLED-dock teardowns identify `TPS62150` in the HEG dock. SHA-256: `b146908d5c5505666c9fe7d49b74edabafc6b0bbf53a3558d45f0f1eda4c9dba`.
- [TI TPS62130A](TI_TPS62130A_OLED_Dock_Buck_Reference.pdf) — official 3–17 V, 3 A synchronous buck family reference. The teardown text often says `TLV62130A`, so this file is a comparison/reference and must not be silently normalized to the TLV-marked dock component. SHA-256: `f9b1af285622c0cf1a5991f9641a6e64c5e6d899e52cc0b1632808742019579f`.

Source context: [ChargerLAB OLED dock teardown](https://www.chargerlab.com/teardown-of-original-nintendo-switch-oled-charging-dock) and [SwitchBrew Dock](https://switchbrew.org/wiki/Dock). The exact board/revision and top marking should be checked before using either document for repair.
