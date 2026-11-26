# Как готовить обновление «просто скопировать несколько файлов на флешку»

Это рабочий сценарий для агента. Пользователь **не хочет** собирать `.img` и писать флешку через `dd`:
он берёт готовую папку, копирует оттуда несколько файлов в существующую папку `gbos/` на флешке и загружается.

По умолчанию папка выдачи: **`/home/droid/gbos-update/`** (рядом с репозиторием).
Её содержимое после последнего рабочего обновления:

```
/home/droid/gbos-update/
├── README.txt            # короткая инструкция на русском
├── SHA256SUMS            # sha256sum README.txt gbos/* source-only/*
├── gbos/                 # ТОЛЬКО изменённые файлы, которые идут в `gbos/` на флешке
│   ├── hook.sh
│   ├── hwdetect.sh
│   ├── install.sh
│   └── gbos.cfg
└── source-only/          # изменённые файлы, которые НЕ копируются на флешку
    └── stage0_init.sh
```

## Правила (повторяют AGENTS.md, но важны здесь)

1. Сначала прочитать `AGENTS.md`, `README.md`, `HANDOFF.md`.
2. **Никогда** не обходить ввод серийника при полной очистке / dual-boot. Update-путь не должен получать доступ к
   `GBOS_DATA` / `GBOS_META` на запись.
3. Не скачивать firmware/образы без явного разрешения пользователя (что, откуда, сколько). Обычно всё нужное уже
   лежит в `usb/` и на флешке (`/home/droid/gbos/`).
4. Не добавлять в папку выдачи Google-образы (`*.img`), ключи, токены, адреса серверов и личные данные.
5. `gbos.cfg` в репозитории остаётся с закомментированным `#ACTION=update`. В папку выдачи кладётся версия с
   включённой строкой **только** если пользователь просил, чтобы обновление шло без вопроса.

## Порядок работы агента

1. **Понять задачу по логам.** Доказательства — `gbos/logs/boot-N/` на флешке (`kmsg.log`, `hwdetect.txt`,
   `stage0-dmesg.txt`, `install.log`). Не менять GPU/RADV/firmware/coldplug без измерения: на Ryzen 7 7735HS они
   уже работают оптимально.
2. **Править только в репозитории.** Все изменения — в `/home/droid/gbos-x86/usb/`. Минимальный diff; комментарий
   с датой и причиной рядом с правкой.
3. **Проверить синтаксис и тесты.**
   ```sh
   cd /home/droid/gbos-x86
   sh -n usb/hook.sh usb/install.sh usb/stage0_init.sh usb/hwdetect.sh usb/apex_patch.sh
   sh tools/test_install_dirs.sh
   sh tools/test_sdw_link_skip.sh
   sh tools/test_gpu_select.sh
   ```
   `test_system_update.sh` требует полный busybox; `test_boot_tuning.sh` / `test_deploy_stick.sh` в этой среде
   падают по причинам, не связанным с правками (см. HANDOFF 2026-11-26).
4. **Синхронизировать изменения на флешку.** Если смонтированный IOM флешки доступен по `/home/droid/gbos/`,
   скопировать туда те же файлы и сверить побайтово:
   ```sh
   for f in hook.sh hwdetect.sh install.sh gbos.cfg; do
     cp "usb/$f" "/home/droid/gbos/gbos/$f"
     cmp -s "usb/$f" "/home/droid/gbos/gbos/$f" || echo "MISMATCH: $f"
   done
   ```
   `stage0_init.sh` **не существует как файл на флешке** — он зашит в `BOOTX64.EFI`. Положите его в `source-only/`
   и честно скажите пользователю, что пункт меню / `MODE=update` заработает только после пересборки ядра.
5. **Собрать папку выдачи.**
   ```sh
   rm -rf /home/droid/gbos-update
   mkdir -p /home/droid/gbos-update/gbos /home/droid/gbos-update/source-only
   cp /home/droid/gbos/gbos/<изменённый файл> /home/droid/gbos-update/gbos/
   cp usb/stage0_init.sh /home/droid/gbos-update/source-only/   # только если он менялся
   # написать README.txt (что куда копировать, какую кнопку жать, что данные сохраняются)
   cd /home/droid/gbos-update
   sha256sum README.txt gbos/* source-only/* > SHA256SUMS
   sha256sum -c SHA256SUMS
   ```
   В `gbos/` класть **только изменённые файлы**, не весь payload. Если менялся `sysupdate.sh` или другой файл из
   `install.sh:$FILES`, добавить его в список копирования и в README.
6. **README.txt обязательно содержит:**
   - скопировать содержимое `gbos/` в существующую папку `gbos/` на флешке с заменой;
   - безопасно извлечь флешку, загрузиться, выбрать **2**; если включён `ACTION=update`, вопрос Update/Reinstall
     не задаётся и серийник не нужен;
   - `/data`, `/metadata`, приложения и настройки не удаляются; первое обновление старой установки будет полным;
   - полная чистка по-прежнему требует серийника; чтобы вернуть обычное меню, убрать `ACTION=update`;
   - `source-only/*` на флешку не копировать;
   - проверку `sha256sum -c SHA256SUMS`.
7. **Зафиксировать в репозитории.** Добавить датированную запись в `HANDOFF.md` (что изменилось, на каком железе
   проверено/не проверено), закоммитить изменения с
   `Co-Authored-By: Big Pickle <noreply@opencode.ai>`.
8. **После ответа пользователя** («обновился», «загрузилось» и т.п.) дописать в ту же запись HANDOFF результат с
   железа. Отсутствие ошибки в логе не равно успеху — проверять, что лог покрывает время загрузки.

## Что уже сделано 2026-11-26 (эталон для повторения)

- Убрали второй полный `gbos_hwdetect` из `hook.sh` (в `hwdetect.sh` добавлена метка `GBOS_HWDETECT_DONE`).
- Отключили SoundWire-прелоад на AMD в `gbos_load_soundwire_codecs` (`SOUNDWIRE_PRELOAD=1` возвращает старое поведение).
- Добавили update-only загрузку: `MODE=update` / пункт 4 в `stage0_init.sh`, `ACTION=update` в `install.sh`,
  полная проверка для установок без `system.manifest`/`.stamps`.
- В папку выдачи положили `hook.sh`, `hwdetect.sh`, `install.sh`, `gbos.cfg` (с `ACTION=update`) и
  `source-only/stage0_init.sh`. Пользователь подтвердил: обновление прошло успешно.
