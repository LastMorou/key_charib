# Изменения для ZMK Studio

- ZMK Studio включается только в сборке `charybdis_right`.
- Правая половина остаётся Central; левая — Peripheral (согласно `Kconfig.defconfig`).
- `studio-rpc-usb-uart` подключён только к правой половине.
- В `system` layer первая позиция заменена на `&studio_unlock`.
- В метаданные shield добавлено `studio: true`.
- Матрица, GPIO, физическая раскладка и конфигурация PMW3610 не изменялись.

Для Windows подключайте USB к контроллеру правой (центральной) половины при работе с ZMK Studio.
Проверка полноценной сборкой Zephyr/west в этой среде не выполнялась.
