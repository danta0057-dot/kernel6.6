# mt6768-kernel-6.6

Сборка ядра `android15-6.6-lts` для MT6768 через GitHub Actions.

- `.github/workflows/build.yml` — workflow сборки `Image.gz`.
- `configs/mt6768.fragment` — фрагмент конфига поверх `gki_defconfig` (ADB, pstore, базовые MTK-драйверы, Panfrost).
- `patches/` — папка для патчей (применяются автоматически, если есть `*.patch`).
