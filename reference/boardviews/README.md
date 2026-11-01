# Boardview и PCB references

Файлы в этом каталоге — внешние boardview/PCB-слои. Они не являются Nintendo service manuals или электрическими схемами. Формат `.pcb` предназначен для сторонних ремонтных просмотрщиков; содержимое не запускается как программа.

## Доступные модели

- `HAC-CPU-10`
- `HAC-CPU-20`
- `HAC-EMMC01 SUB`
- `HAD-CPU-10`
- `HDH-CPU-02`
- `HEG-CPU-01`

Для каждого файла указаны модель платы, размер и SHA-256. Совпадающие копии не добавляются.

## Switch Lite

Отдельный reverse-engineered boardview Switch Lite описан на [Internet Archive](https://archive.org/details/switch-lite-logic-board-boardview) и [usoldering.com](https://usoldering.com/switch-lite/). В каталоге он учитывается как внешний reference; неполная загрузка не используется как рабочий архив.

## Ограничения

Boardview помогает сверять net names, компоненты и расположение элементов, но не заменяет официальную схему, BOM или datasheet. Для точного ремонта необходимо сверять модель платы и ревизию консоли.
