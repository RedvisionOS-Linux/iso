# Redvision OS — ISO Builder

Репозиторий конфигурации `archiso` и автоматической сборки загрузочных образов **Redvision OS (x86_64)**.

## Скачивание и подготовка образа

Готовые образы публикуются в разделе **[Releases](https://https://github.com)**.

Если образ превышает лимит GitHub в 2 ГБ, он автоматически разбивается на части по 1.9 ГБ (`.iso.part.aa`, `.iso.part.ab`). Перед записью на флешку объедините их в один файл:

**Linux / macOS:**
```bash
cat redvision-os-*.iso.part.* > redvision-os.iso
```

**Windows (CMD):**
```cmd
copy /b redvision-os-*.iso.part.* redvision-os.iso
```

## Запись на флешку и запуск

* **Ventoy (рекомендуется):** скопируйте итоговый `redvision-os.iso` на флешку с Ventoy и загрузитесь в режиме **UEFI**.
* **Rufus / BalenaEtcher / `dd`:** запишите образ в режиме GPT (UEFI).

### Проверка в QEMU (KVM + UEFI)

```bash
qemu-img create -f qcow2 redvision-test.qcow2 25G
qemu-system-x86_64 -enable-kvm -cpu host -m 8192 -smp 8 \
  -bios /usr/share/edk2/x64/OVMF_CODE.4m.fd \
  -drive file=redvision-test.qcow2,format=qcow2,if=virtio \
  -cdrom redvision-os.iso \
  -vga virtio -display sdl,gl=on
```

## Системные требования

* **Процессор:** 64-битный x86_64 (рекомендуется 4+ ядра)
* **Оперативная память:** от 4 ГБ (рекомендуется 8 ГБ+)
* **Накопитель:** от 20 ГБ свободного места
* **Загрузка:** BIOS / UEFI (Secure Boot должен быть отключён)
