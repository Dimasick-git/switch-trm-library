# NVIDIA Orin Series — cross-reference TRM

- [NVIDIA_Orin_Series_TRM_DP10508002_v1.2p.pdf](NVIDIA_Orin_Series_TRM_DP10508002_v1.2p.pdf) — `DP-10508-002_v1.2`, version 1.2, dated 29 September 2023, 8,783 pages. SHA-256: `632298549ff5ac6d67aa52e88cf93ebaf6cd3a5f165ea3b9ca914417134ea51d`.

This is the NVIDIA Orin Series System-on-Chip Technical Reference Manual. It is not a Tegra X1/Erista TRM and contains no direct references to Nintendo Switch, Erista, T210, or Tegra X1. It is retained as a separate NVIDIA cross-reference because its contents cover large public register descriptions for SMMU, BPMP, CCPLEX, Host Controller, MIPI CSI and Display Controller blocks that are useful for architecture comparison and terminology lookup.

Do not use Orin register offsets, reset values, clock IDs, power domains, CSI/DSI assumptions, or GPU descriptions as Switch specifications. Orin is a different SoC generation and product family. For Switch work, use the [Tegra X1 TRM](../tegra-x1/) and the [open Arm block manuals](../arm/) as the relevant references; this document supplements them only where a shared-IP comparison is explicitly needed.

The PDF is preserved as received from the user. Respect NVIDIA copyright and any applicable redistribution terms before sharing it outside this private research library.
