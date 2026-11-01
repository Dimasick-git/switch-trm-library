# Arm IP в составе Tegra X1: TRM

В этом каталоге лежат открытые технические документы Arm на IP-блоки и архитектуры, которые входят в SoC Tegra X1 (T210). Все файлы скачаны с официального сервера `documentation-service.arm.com`. На страницах документов напечатано `public technical document`, служебная пометка `document status` в каждом файле тоже `public technical document`. Содержимое не изменялось. Распространять их можно на условиях из document notice каждого документа.

## Процессорные ядра и контроллер прерываний

- [ARM_Cortex-A57_MPCore_TRM_DDI0488H_r1p3.pdf](ARM_Cortex-A57_MPCore_TRM_DDI0488H_r1p3.pdf) — Cortex-A57 MPCore Processor TRM, ARM DDI 0488H, ревизия ядра r1p3, Feb. 2016, 577 страниц. [Страница Arm](https://developer.arm.com/documentation/ddi0488/h/).
- [ARM_Cortex-A57_MPCore_Errata_ARM-EPM-049219_v23.pdf](ARM_Cortex-A57_MPCore_Errata_ARM-EPM-049219_v23.pdf) — Cortex-A57 MPCore Software Developers Errata Notice, ARM-EPM-049219 v23, 88 страниц; покрывает ревизии r0 и r1. [PDF Arm](https://documentation-service.arm.com/static/625e962e64e3265f7c90b37d).
- [ARM_CoreLink_GIC-400_TRM_DDI0471B_r0p1.pdf](ARM_CoreLink_GIC-400_TRM_DDI0471B_r0p1.pdf) — CoreLink GIC-400 Generic Interrupt Controller TRM, ARM DDI 0471B, r0p1, 59 страниц. [Страница Arm](https://developer.arm.com/documentation/ddi0471/b/).
- [ARM_GIC_Architecture_Specification_v2_IHI0048B_b.pdf](ARM_GIC_Architecture_Specification_v2_IHI0048B_b.pdf) — ARM Generic Interrupt Controller Architecture Specification v2.0, ARM IHI 0048B.b, 214 страниц. GIC-400 реализует архитектуру GICv2: в TRM описана реализация, а здесь — модель прерываний и регистры дистрибьютора и CPU interface. [Страница Arm](https://developer.arm.com/documentation/ihi0048/bb/).
- [ARM_Cortex-A53_MPCore_TRM_DDI0500J_r0p4.pdf](ARM_Cortex-A53_MPCore_TRM_DDI0500J_r0p4.pdf) — Cortex-A53 MPCore Processor TRM, Arm DDI 0500J, r0p4, 623 страницы. [Страница Arm](https://developer.arm.com/documentation/ddi0500/j/).

## Power management interface

- [ARM_Power_State_Coordination_Interface_PDD_DEN0022D.pdf](ARM_Power_State_Coordination_Interface_PDD_DEN0022D.pdf) — ARM Power State Coordination Interface (PSCI) Platform Design Document, `ARM DEN 0022D`, revision D, PSCI 1.1, 105 страниц. Это software ABI между ОС/гипервизором/secure firmware и power-management firmware для CPU idle, CPU hotplug, secondary boot, shutdown, reset и suspend. Документ не описывает NVIDIA-specific registers, rails или Nintendo implementation; он добавлен как стандартный интерфейсный reference для power-management анализа Tegra X1.

## CoreSight и Design for Debugging (DFD)

Глава 42 Tegra X1 TRM (`Design for Debugging`) описывает отладочную подсистему SoC и в разделе `42.1 Related Documentation` прямо перечисляет документы Arm, без которых регистры и протокол трассировки не читаются. Раздел `42.1.1 Tegra X1 DFD Components` уточняет, что блоки DFD в Tegra X1 «contained in the CoreSight SOC-400 block», а регистровая карта DFD в главе 42 ссылается на эти же документы. Поэтому здесь лежат все четыре документа из этого списка; в самом TRM для них указаны ссылки на старый Infocenter, которых уже нет, поэтому файлы взяты со страниц Arm и с `documentation-service.arm.com`.

- [ARM_CoreSight_SoC-400_TRM_DDI0480D_r2p1.pdf](ARM_CoreSight_SoC-400_TRM_DDI0480D_r2p1.pdf) — CoreSight SoC Technical Reference Manual, ARM DDI 0480D (ID010213), ревизия r2p1, 424 страницы. Основной документ по подсистеме: ROM tables, ETB/ETF/ETR, TPIU, CTI, ATB, регистры компонентов. [Страница Arm](https://developer.arm.com/documentation/ddi0480/d/).
- [ARM_CoreSight_TMC_TRM_DDI0461B_r0p1.pdf](ARM_CoreSight_TMC_TRM_DDI0461B_r0p1.pdf) — CoreSight Trace Memory Controller TRM, ARM DDI 0461B (ID010111), r0p1, 116 страниц. Описывает TMC — общий блок для режимов ETB, ETF и ETR, то есть буфер и FIFO трассировки. [Страница Arm](https://developer.arm.com/documentation/ddi0461/b/).
- [ARM_CoreSight_STM_TRM_DDI0444B_r0p1.pdf](ARM_CoreSight_STM_TRM_DDI0444B_r0p1.pdf) — CoreSight System Trace Macrocell TRM, ARM DDI 0444B (ID010111), r0p1, 86 страниц; системный трассировочный макроклет и его регистры. [Страница Arm](https://developer.arm.com/documentation/ddi0444/b/).
- [ARM_CoreSight_PFT_Architecture_Spec_IHI0035B.pdf](ARM_CoreSight_PFT_Architecture_Spec_IHI0035B.pdf) — CoreSight Program Flow Trace Architecture Specification, PFTv1.0 и PFTv1.1, ARM IHI 0035B (ID060811), 252 страницы; формат потока трассы, который формируют ETM и PTM. [Страница Arm](https://developer.arm.com/documentation/ihi0035/b/).

Пятый документ из списка 42.1 — ARM Architecture Reference Manual ARMv8, `DDI 0487A`. Он здесь не хранится: это общая архитектурная спецификация на несколько тысяч страниц, а не документ по блоку Tegra X1. Актуальная редакция доступна на [странице Arm](https://developer.arm.com/documentation/ddi0487/latest/).

Блоки CoreSight в Tegra X1 тактируются и сбрасываются через `CLK_ENB_CSITE`/`SWR_CSITE_RST` и `PRESETDBG`, а адреса компонентов и таблицы ROM приведены в главе 42 самого TRM. Документы Arm описывают стандартные компоненты, а не изменения NVIDIA: адреса, привязку ATID и набор реализованных компонентов задаёт Tegra X1 TRM из [`../tegra-x1/`](../tegra-x1/).

## Связь с Tegra X1

В mainline Linux в [`tegra210.dtsi`](https://github.com/torvalds/linux/blob/master/arch/arm64/boot/dts/nvidia/tegra210.dtsi) контроллер прерываний описан как `arm,gic-400`, а процессорные ядра как четыре `arm,cortex-a57`. По [whitepaper NVIDIA](../../datasheets/tegra/NVIDIA_Tegra_X1_Whitepaper_v1.0.pdf) в Tegra X1 есть ещё кластер из четырёх Cortex-A53 с общим L2 512 KB. TRM Cortex-A53 добавлен как описание блока SoC; используются ли эти ядра в Switch, здесь не утверждается. Точная ревизия ядер Cortex-A57 в Nintendo `ODNX02-A2` и `ODNX10-A1` (rXpY) в открытых источниках не подтверждена. TRM r1p3 — последняя редакция для линейки r1; отличия между ревизиями и errata смотрите в Errata Notice.

Документы Arm описывают стандартные блоки, а не изменения NVIDIA или Nintendo. Регистровую карту SoC, адреса и интеграцию блоков описывает Tegra X1 TRM из [`../tegra-x1/`](../tegra-x1/).
