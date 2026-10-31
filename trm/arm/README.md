# Arm IP в составе Tegra X1: TRM

В этом каталоге лежат открытые технические документы Arm на IP-блоки, которые входят в SoC Tegra X1 (T210). Все файлы скачаны с официального сервера `documentation-service.arm.com`. В метаданных Arm у них стоит `isConfidential: false`, а внутри документов напечатано `Non-Confidential`. Содержимое не изменялось. Распространять их можно на условиях из Proprietary Notice каждого документа.

- [ARM_Cortex-A57_MPCore_TRM_DDI0488H_r1p3.pdf](ARM_Cortex-A57_MPCore_TRM_DDI0488H_r1p3.pdf) — Cortex-A57 MPCore Processor TRM, ARM DDI 0488H, ревизия ядра r1p3, Feb. 2016, 577 страниц. [Страница Arm](https://developer.arm.com/documentation/ddi0488/h/).
- [ARM_Cortex-A57_MPCore_Errata_ARM-EPM-049219_v23.pdf](ARM_Cortex-A57_MPCore_Errata_ARM-EPM-049219_v23.pdf) — Cortex-A57 MPCore Software Developers Errata Notice, ARM-EPM-049219 v23, 88 страниц; покрывает ревизии r0 и r1. [PDF Arm](https://documentation-service.arm.com/static/625e962e64e3265f7c90b37d).
- [ARM_CoreLink_GIC-400_TRM_DDI0471B_r0p1.pdf](ARM_CoreLink_GIC-400_TRM_DDI0471B_r0p1.pdf) — CoreLink GIC-400 Generic Interrupt Controller TRM, ARM DDI 0471B, r0p1, 59 страниц. [Страница Arm](https://developer.arm.com/documentation/ddi0471/b/).

## Связь с Tegra X1

В mainline Linux в [`tegra210.dtsi`](https://github.com/torvalds/linux/blob/master/arch/arm64/boot/dts/nvidia/tegra210.dtsi) контроллер прерываний описан как `arm,gic-400`, а процессорные ядра как четыре `arm,cortex-a57`. Точная ревизия ядер Cortex-A57 в Nintendo `ODNX02-A2` и `ODNX10-A1` (rXpY) в открытых источниках не подтверждена. TRM r1p3 — последняя редакция для линейки r1; отличия между ревизиями и errata смотрите в Errata Notice.

Эти документы описывают стандартные блоки Arm, а не изменения NVIDIA или Nintendo. Регистровую карту SoC, адреса и интеграцию блоков описывает Tegra X1 TRM из [`../tegra-x1/`](../tegra-x1/).
