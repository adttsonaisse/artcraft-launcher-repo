# artcraft-launcher-repo

Repository `pacman` custom untuk Arch Linux yang berisi paket **`artcraft-launcher-bin`** (Install, update and launch the Craft App Suite) dari [https://github.com/storytold/craft-launcher](https://github.com/storytold/craft-launcher).

Workflow GitHub Actions berjalan otomatis setiap 4 jam untuk mengecek versi stable terbaru upstream, memperbarui `PKGBUILD`, build `.pkg.tar.zst` di container `archlinux:base-devel`, dan menerbitkan ke tag tetap **`repo`**.

## Install

Tambahkan ke bagian bawah `/etc/pacman.conf`:

```ini
[artcraft-launcher-repo]
SigLevel = Optional TrustAll
Server = https://github.com/adttsonaisse/artcraft-launcher-repo/releases/download/repo
```

Lalu sinkronkan dan install:

```bash
sudo pacman -Syu artcraft-launcher-bin
```
