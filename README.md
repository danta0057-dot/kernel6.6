# mt6768-kernel-6.6

Сборка ядра `android15-6.6-lts` для MT6768 через GitHub Actions.

- `.github/workflows/build.yml` — workflow сборки `Image.gz`.
- `configs/mt6768.fragment` — фрагмент конфига поверх `gki_defconfig` (ADB, pstore, базовые MTK-драйверы, Panfrost).
- `patches/` — папка для патчей (применяются автоматически, если есть `*.patch`).

## План / Техдолг (убрать временные решения)

- [ ] Убрать `clk_ignore_unused pd_ignore_unused` из `configs/mt6768.fragment` — проставить `CLK_IS_CRITICAL` нужным клокам в `clk-mt6768.c` и подтянуть драйверы-потребители.
- [ ] Убрать принудительный `dr_mode = "peripheral"` в `dtb` после портирования `mt6370-tcpc` / `extcon-mtk-usb`.
- [ ] Включить обратно `ThinLTO` после завершения bring-up.
- [ ] Вынести драйверы из ядра в `.ko` модули (`vendor_boot`).
