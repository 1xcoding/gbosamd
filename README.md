# gbOS86 (gbosamd)

Googlebook OS (Android-десктоп `lapis` от Google) на обычном x86-ноутбуке. Грузится с флешки или ставится на внутренний NVMe/eMMC/SATA, работает Play Store. Это форк под AMD с упором на поддержку Ryzen APU/integrated graphics.

## Что есть сейчас

- UEFI-ядро `6.18.21-gbos-whl` (#64) с KernelSU и эмуляцией недостающих инструкций; грузится напрямую как `BOOTX64.EFI`.
- AMD/Ryzen iGPU: `amdgpu` (GCN SI/CIK, Vega, RDNA/RDNA2/RDNA3/RDNA3.5) + `radeon` fallback, RADV по умолчанию при наличии `vulkan.radv.so`, SwiftShader как CPU-fallback. Firmware в `usb/firmware/amdgpu/` покрывает семейства Ryzen APU: Raven/Raven2, Picasso, Renoir/Lucienne, Cezanne/Barcelo/Green Sardine, Van Gogh, Rembrandt/Yellow Carp, Mendocino, Phoenix/Hawk Point, Strix Point/Krackan/Strix Halo.
- На Intel — i915/xe из исходного проекта.
- Драйверы уже в репозитории: `usb/firmware/`, `usb/modules/`, `usb/patched/vulkan.*.so`. Скачивать их отдельно не нужно.
- Обновление без перепрошивки: несколько файлов копируются в уже существующую папку `gbos/` на флешке; `/data`, `/metadata`, приложения и настройки сохраняются (`AGENT_UPDATE_PACK.md`). Полная чистка по-прежнему требует ручного ввода серийника — обходов нет.
- `ACTION=update` в `gbos.cfg` на флешке делает обновление без вопроса Update/Reinstall. В репозитории эта строка закомментирована.
- Пункт меню 4 и `MODE=update` есть в `usb/stage0_init.sh`, но заработают только после пересборки EFI: `stage0_init.sh` зашит в `BOOTX64.EFI`.

## Требования и сборка

Нужны Linux или macOS, Docker (запущен), python3, curl, tar, xz и около 35 ГБ свободного места. Образы Google в репозитории не лежат: `build.sh` сам скачает публичный recovery-образ (~7.7 ГБ) и достанет из него только нужные разделы.

```sh
git clone https://github.com/1xcoding/gbosamd.git
cd gbosamd
./build.sh --dry-run                  # посмотреть, что будет скачано
./build.sh --standard                 # Live USB installer: dist/gbOS86-YYYYMMDD.img
```

Другие варианты:

```sh
./build.sh                            # интерактивное меню
./build.sh --auto                     # образ под железо этой машины
./build.sh --looper --data-size 64    # постоянная система на флешке, /data на 64 ГБ (разреженный файл)
```

Прошивка: `dist/gbOS86-*.img` через balenaEtcher/Rufus или:

```sh
sudo dd if=dist/gbOS86-*.img of=/dev/rdiskN bs=4m status=progress
```

`of=` проверьте дважды — это весь диск. Загрузитесь с флешки (F12, Secure Boot off).

## Обновление установленной системы

Не нужно ни `.img`, ни `dd`, ни новой флешки:

1. Скопируйте изменённые файлы из папки выдачи в **существующую** `gbos/` на флешке с заменой.
2. Безопасно извлеките флешку, загрузитесь с неё, выберите **2** (или **1 → Update**, если `ACTION=update` выключен).
3. `/data`, `/metadata`, приложения и настройки остаются. Старые установки без `system.manifest`/`.stamps` один раз получат полную проверенную копию.

Агент, который готовит такое обновление, обязан явно перечислить: что удалить (обычно ничего), откуда и куда скопировать каждый файл, что **не** копировать. Правила и пример — в `AGENT_UPDATE_PACK.md`.

## Ядро

`usb/out/BOOTX64.EFI` — собранное ядро. `stage0_init.sh` встроен в него при сборке, поэтому правка этого скрипта сама по себе ничего не меняет в меню загрузки. Пересборка:

```sh
sh kernel/build_kernel.sh
```

После неё новый EFI нужно записать в обе копии на флешке (`EFI/BOOT/BOOTX64.EFI` и `GBOS/EFI/BOOT/BOOTX64.EFI`) и выбрать Update.

## Проверки

```sh
sh -n usb/hook.sh usb/install.sh usb/stage0_init.sh usb/hwdetect.sh usb/apex_patch.sh
sh tools/test_install_dirs.sh
sh tools/test_sdw_link_skip.sh
sh tools/test_gpu_select.sh
```

## Структура

| Путь | Что там |
|---|---|
| `usb/` | загрузчик, `hook.sh`, `hwdetect.sh`, `install.sh`, конфиг, драйверы и прошивки |
| `kernel/` | исходники ядра, патчи, скрипты сборки, тесты в QEMU |
| `tools/` | сборка образа, патчи бинарников, тесты |
| `dist/` | готовые `.img` (не коммитятся) |
| `AGENT_UPDATE_PACK.md` | как готовить обновление копированием файлов |
| `HANDOFF.md` | хронология правок и проверок на железе |

## Ограничения

- AMD/RADV поддержка Ryzen iGPU широкая по конфигу/firmware, но не все устройства проверены на реальном железе; дискретные AMD GPU требуют отдельной проверки.
- Встроенный OTA Google не работает: новая сборка Google портируется вручную (`porting.md`).
- SELinux работает в permissive-режиме; устройство не следует считать безопасным.
- `usb/patched/` и `usb/libkm_compat.so` — изменённые проприетарные библиотеки Google. Образы Google в репозиторий не попадают. gbOS86 не связан с Google официально.
