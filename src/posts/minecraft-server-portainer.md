---
title: Cara Membuat Server Minecraft di Portainer dengan playit.gg
excerpt: Panduan deploy server Minecraft Java dengan Fabric di Portainer, memasang mod dari Modrinth, menghubungkan voice chat lewat playit.gg, dan membuat backup otomatis.
date: 2026-12-15
tags: [minecraft, docker, portainer, self-hosting]
cover: /blog/minecraft-server-portainer/minecraft-server-tutorial.svg
---

Seorang teman minta dibuatkan server Minecraft supaya kami bisa mabar dari rumah masing-masing. Saya punya akses ke server Linux dan lagi belajar DevOps, jadi sekalian saya coba deploy lewat Portainer.

Awalnya saya pakai Vanilla, lalu pindah ke **Minecraft Java Edition dengan Fabric** setelah menambah mod. Sekarang ada tiga container di Portainer. Satu menjalankan Minecraft, satu mengurus backup, dan satu lagi menjalankan agent playit.gg. Agent membuat koneksi keluar ke playit.gg dan meneruskan trafik game ke `127.0.0.1:25565` serta voice chat ke `127.0.0.1:24454/udp`. Jadi teman bisa masuk tanpa perlu port forwarding di router. [Cara kerja playit.gg](https://playit.gg/)

## 1. Siapkan host Linux

Pastikan Docker Engine berjalan dan host terdaftar di Portainer sebagai **Docker Standalone**. Jalankan perintah ini di mesin yang akan menjalankan Minecraft, meski Portainer ada di mesin lain.

```bash
docker version
free -h
sudo mkdir -p /srv/minecraft /srv/minecraft-backups
```

Lihat kolom `available` dari `free -h`. Kalau cukup, mulai dengan heap Java 4 GB. Sisakan RAM untuk sistem, Docker, dan kebutuhan Java di luar heap. World, mod, dan konfigurasi tersimpan di `/srv/minecraft`. Arsipnya masuk ke `/srv/minecraft-backups`.

Gunakan **Docker Engine 28.0.0 atau lebih baru** untuk konfigurasi ini. Pada versi yang lebih lama, perangkat dalam segmen jaringan yang sama masih bisa menjangkau port Docker yang dipublikasikan ke localhost. [Dokumentasi port publishing Docker](https://docs.docker.com/engine/network/port-publishing/)

## 2. Buat agent playit.gg

Masuk ke akun playit.gg, buka **Agents → Add agent**, lalu pilih **Docker**. Beri nama agent, misalnya `minecraft-rumah`, dan salin `SECRET_KEY` yang ditampilkan. Agent akan terlihat online setelah containernya berjalan. [Pembuatan agent Docker](https://playit.gg/account/setup/wizard/new-account/docker/docker-name)

Nanti kunci ini dimasukkan ke **Environment variables** di Portainer. Jauhkan dari Git, screenshot, dan pesan yang dibagikan.

## 3. Buat stack Fabric di Portainer

Di environment Docker tadi, buka **Stacks → Add stack**, beri nama `minecraft`, lalu pilih **Web editor**. Gunakan `EULA: "TRUE"` setelah membaca dan menyetujui Minecraft EULA. Kalau sudah punya world, salin `/srv/minecraft` sebelum mengganti loader, versi Minecraft, atau mode autentikasi. Ganti mode autentikasi bisa mengubah UUID yang mengaitkan pemain dengan inventaris dan progresnya. [Minecraft EULA](https://www.minecraft.net/en-us/eula) · [Dokumentasi EasyAuth](https://github.com/NikitaCartes/EasyAuth)

```yaml
services:
  minecraft:
    image: itzg/minecraft-server:java25
    container_name: minecraft
    ports:
      - "127.0.0.1:25565:25565"
      - "127.0.0.1:24454:24454/udp"
    environment:
      EULA: "TRUE"
      TYPE: "FABRIC"
      MODRINTH_PROJECTS: |-
        fabric-api
        fabric-language-kotlin
        polymer
        skinsrestorer
        easyauth
        ledger
        styled-chat
        lithium
        ferrite-core
        chunky
        spark
        veinminer
        fallingtree
        essential-commands
        clickvillagers
        grind-enchantments
        simple-magnet
        serverside-carryon
        getspawners
        simple-voice-chat:beta
      VERSION: "${MC_VERSION}"
      MEMORY: "${MC_MEMORY}"
      TZ: "Asia/Jakarta"
      ONLINE_MODE: "FALSE"
      ENABLE_WHITELIST: "TRUE"
      ENFORCE_WHITELIST: "TRUE"
      WHITELIST: "${MC_WHITELIST}"
      OPS: "${MC_OPS:-}"
      DIFFICULTY: "${MC_DIFFICULTY}"
      MAX_PLAYERS: "${MC_MAX_PLAYERS}"
      RCON_PASSWORD: "${RCON_PASSWORD:?Isi RCON_PASSWORD di Portainer}"
    volumes:
      - /srv/minecraft:/data
    tty: true
    stdin_open: true
    restart: unless-stopped

  backup:
    image: itzg/mc-backup
    container_name: minecraft-backup
    restart: unless-stopped
    depends_on:
      minecraft:
        condition: service_healthy
    environment:
      TZ: "Asia/Jakarta"
      RCON_HOST: minecraft
      RCON_PASSWORD: "${RCON_PASSWORD:?Isi RCON_PASSWORD di Portainer}"
      BACKUP_INTERVAL: "6h"
      INITIAL_DELAY: "5m"
      PRUNE_BACKUPS_DAYS: "7"
      PAUSE_IF_NO_PLAYERS: "true"
      TAR_COMPRESS_METHOD: "zstd"
      PRE_SAVE_ALL_SCRIPT: |
        rcon-cli --host "$$RCON_HOST" --port "$$RCON_PORT" --password "$$RCON_PASSWORD" \
          'tellraw @a {"text":"[Backup] Backup dimulai, mungkin lag sebentar...","color":"yellow"}'
      POST_BACKUP_SCRIPT: |
        if [ "$$1" = "0" ]; then
          MSG='{"text":"[Backup] Backup selesai! Dunia aman.","color":"green"}'
        else
          MSG='{"text":"[Backup] Backup GAGAL! Hubungi admin.","color":"red"}'
        fi
        rcon-cli --host "$$RCON_HOST" --port "$$RCON_PORT" --password "$$RCON_PASSWORD" "tellraw @a $$MSG"
    volumes:
      - /srv/minecraft:/data:ro
      - /srv/minecraft-backups:/backups

  playit:
    image: ghcr.io/playit-cloud/playit-agent:latest
    container_name: playit
    network_mode: host
    environment:
      SECRET_KEY: "${PLAYIT_SECRET:?Isi PLAYIT_SECRET di Portainer}"
    restart: unless-stopped
```

Isi **Environment variables** dengan nilai berikut. Kalau sudah punya berkas `.env` lokal, impor lewat **Load variables from .env file**. [Panduan stack Portainer](https://docs.portainer.io/user/docker/stacks/add)

| Variabel         | Nilai                                                                                                        |
| ---------------- | ------------------------------------------------------------------------------------------------------------ |
| `MC_VERSION`     | Versi Minecraft Java yang didukung semua mod pilihan. Mulai dengan memeriksa kompatibilitas terhadap `26.3`. |
| `MC_MEMORY`      | Contoh `4G` untuk heap Java.                                                                                 |
| `MC_WHITELIST`   | Nama pemain yang boleh masuk, dipisahkan koma. Contoh `nama1,nama2`.                                         |
| `MC_OPS`         | Biarkan kosong untuk instalasi baru. Admin bisa memakai RCON dari host.                                      |
| `MC_DIFFICULTY`  | Contoh `normal`.                                                                                             |
| `MC_MAX_PLAYERS` | Contoh `10`.                                                                                                 |
| `RCON_PASSWORD`  | Kata sandi acak yang kuat. Stack memakai nilai yang sama untuk Minecraft dan backup.                         |
| `PLAYIT_SECRET`  | Kunci agent dari langkah 2.                                                                                  |

Klik **Deploy the stack**, lalu buka **Containers → minecraft → Logs**. Setelah muncul `Done (...)! For help, type "help"`, cek apakah `minecraft-backup` sudah berjalan dan agent `playit` terlihat **online** di dashboard. Akses langsung ke port game dan suara dibatasi ke `127.0.0.1`. Agent menjangkau keduanya lewat `network_mode: host`. Container backup memakai RCON lewat jaringan Docker tanpa membuka port RCON di host. [Jaringan agent playit.gg](https://github.com/playit-cloud/playit-agent#docker) · [Pengaturan RCON itzg](https://docker-minecraft-server.readthedocs.io/en/latest/configuration/server-properties/#rcon)

<figure>
  <img src="/blog/minecraft-server-portainer/portainer-containers.webp" alt="Daftar container di Portainer dengan minecraft berstatus healthy serta minecraft-backup dan playit berstatus running" width="2246" height="674" loading="lazy" class="rounded-lg border border-border w-full" />
  <figcaption>Status ketiga container di Portainer setelah deploy.</figcaption>
</figure>

### Cara Fabric memasang mod

Saat startup, image itzg memilih rilis Modrinth yang cocok dengan Fabric dan versi Minecraft. Akhiran `:beta` pada `simple-voice-chat:beta` mengizinkan rilis beta. Catat versi mod yang berjalan sebelum upgrade karena versi itu bisa berubah saat redeploy. Kalau server gagal menyala setelah ditambah mod, cari nama proyeknya di log, lalu cek loader, versi game, dan dependensinya di tab **Versions** di Modrinth. [Panduan instalasi mod dari Modrinth](https://docker-minecraft-server.readthedocs.io/en/latest/mods-and-plugins/modrinth/)

| Kebutuhan              | Contoh dari stack ini                                                                                                     |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| API dan dependensi     | Fabric API, Fabric Language Kotlin, Polymer                                                                               |
| Login dan moderasi     | EasyAuth untuk login, Ledger untuk menelusuri perubahan blok dan melakukan rollback terarah.                              |
| Performa dan diagnosis | Lithium dan FerriteCore untuk optimasi, Chunky untuk menyiapkan chunk, serta spark untuk profiling.                       |
| Fitur mabar            | Styled Chat untuk tampilan chat, FallingTree untuk menebang pohon, dan Simple Voice Chat untuk ngobrol berdasarkan jarak. |

Cek keterangan **Client-side** dan **Server-side** pada halaman tiap mod saat menyiapkan profil pemain. Simple Voice Chat perlu dipasang di kedua sisi untuk menggunakan suara. [Dokumentasi Ledger](https://modrinth.com/mod/ledger) · [Panduan client Simple Voice Chat](https://playit.gg/support/svc-minecraft/)

## 4. Atur akses pemain sebelum membuka tunnel

Dengan `ONLINE_MODE: "FALSE"`, Minecraft melewati verifikasi profil Mojang. Whitelist membatasi nama atau UUID yang boleh masuk, dan EasyAuth memeriksa identitas pemain. Sebelum membagikan alamat, atur registrasi sesuai versi EasyAuth yang terpasang dan pastikan tiap pemain mendaftarkan namanya sendiri. Untuk login dengan kata sandi, pakai sandi khusus server ini dan matikan sesi otomatis berbasis IP karena koneksi lewat agent bisa terlihat datang dari alamat yang sama. [Dokumentasi EasyAuth](https://github.com/NikitaCartes/EasyAuth)

Untuk setup baru, biarkan `MC_OPS` kosong dan jalankan `docker exec minecraft rcon-cli` dari host untuk tugas admin. Kalau memakai data lama, cek `ops.json`. Operator yang sudah tersimpan tetap punya akses meski `MC_OPS` kosong. Cabut akses yang sudah tak diperlukan dengan `deop NAMA` dari konsol server. [Pengaturan operator itzg](https://docker-minecraft-server.readthedocs.io/en/latest/configuration/server-properties/#ops)

## 5. Hubungkan tunnel game dan voice chat

Buka **Tunnels → Add tunnel** di dashboard playit.gg dan buat kedua tunnel dengan agent yang sama.

| Tujuan            | Tipe tunnel           | Local IP    | Local Port |
| ----------------- | --------------------- | ----------- | ---------- |
| Koneksi game      | Minecraft Java        | `127.0.0.1` | `25565`    |
| Simple Voice Chat | MC: Simple Voice Chat | `127.0.0.1` | `24454`    |

Simpan tunnel dan catat alamat publik masing-masing.

<figure>
  <img src="/blog/minecraft-server-portainer/playit-tunnels.webp" alt="Dashboard playit.gg menampilkan tunnel UDP untuk Voice Chat dan tunnel Minecraft Java, dengan kedua alamat publik disensor" width="1538" height="1022" loading="lazy" class="rounded-lg border border-border w-full" />
  <figcaption>Di playit.gg, tunnel suara ada di bagian UDP dan tunnel game ada di bagian Minecraft Java.</figcaption>
</figure>

Jalankan versi `MC_VERSION` di Minecraft Launcher. Masukkan **alamat publik tunnel game** lewat **Multiplayer → Add Server → Server Address**. Coba dari jaringan lain, misalnya hotspot ponsel. Pastikan pemain undangan bisa login lewat EasyAuth, interaksi terkunci sebelum login, dan whitelist menolak pemain di luar daftar. [Panduan koneksi Minecraft Java dari playit.gg](https://playit.gg/support/how-to-setup-a-mc-server/)

<figure>
  <img src="/blog/minecraft-server-portainer/minecraft-edit-server.webp" alt="Layar Edit Server Info di Minecraft Java dengan alamat contoh playit.gg pada kolom Server Address" width="785" height="581" loading="lazy" class="rounded-lg border border-border w-full" />
  <figcaption>Isi Server Address dengan alamat tunnel game dari dashboard playit.gg, lalu klik Done.</figcaption>
</figure>

Simple Voice Chat membuat berkas konfigurasi saat startup pertama. Setelah berkasnya muncul, hentikan container `minecraft` dan edit `/srv/minecraft/config/voicechat/voicechat-server.properties`.

```properties
port=24454
bind_address=
voice_host=ALAMAT_PUBLIK_VOICE:PORT_PUBLIK_VOICE
```

Isi `voice_host` dengan alamat dan port publik tunnel voice chat. Biarkan `port=24454` sebagai tujuan UDP lokal agent. Nyalakan lagi Minecraft, lalu minta dua pemain dengan profil Fabric dan versi Simple Voice Chat yang cocok untuk mencoba ngobrol dari jarak dekat. [Panduan tunnel voice chat playit.gg](https://playit.gg/support/svc-minecraft/) · [Referensi konfigurasi Simple Voice Chat](https://dev.modrepo.de/minecraft/voicechat/wiki/server_config)

## 6. Kelola server dan cek masalah

Cek status container, log, whitelist aktif, dan pemain online dari terminal host.

```bash
docker ps --format '{{.Names}} {{.Ports}}'
docker logs --tail 80 minecraft
docker logs --tail 80 playit
docker logs --tail 80 minecraft-backup
docker exec minecraft rcon-cli whitelist list
docker exec minecraft rcon-cli list
```

| Gejala                                     | Yang perlu dicek                                                                                                                                                                                                                                                                                                            |
| ------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Minecraft berhenti sebelum muncul `Done`   | Cari kesalahan versi Java, mod yang tidak tersedia untuk `MC_VERSION`, atau dependensi Fabric yang kurang di log startup.                                                                                                                                                                                                   |
| Tunnel game online, tetapi koneksi ditolak | Pastikan Minecraft sudah siap dan tunnel game mengarah ke `127.0.0.1:25565`. Periksa juga kecocokan versi client.                                                                                                                                                                                                           |
| Pemain terdaftar tetap ditolak             | Cocokkan nama dan identitas pemain yang dipakai EasyAuth dengan daftar aktif. Jika sudah ada `whitelist.json`, periksa `whitelist list` setelah memperbarui stack. Perubahan `MC_WHITELIST` tidak selalu menggantikan daftar lama. Gunakan `whitelist add NAMA` atau `whitelist remove NAMA` dari RCON untuk mengoreksinya. |
| Bisa mabar, tetapi voice chat terputus     | Cek tunnel suara, port UDP lokal `24454`, alamat publik di `voice_host`, dan versi mod pada client.                                                                                                                                                                                                                         |
| Backup gagal terhubung ke RCON             | Pastikan kedua service memakai nilai `RCON_PASSWORD` yang sama dan cek log `minecraft-backup`.                                                                                                                                                                                                                              |

[Pengaturan whitelist itzg](https://docker-minecraft-server.readthedocs.io/en/latest/configuration/server-properties/#whitelist-players)

## 7. Backup otomatis dan uji pemulihan

Container `minecraft-backup` membaca `/srv/minecraft` lewat mount read-only. Backup pertama dijadwalkan 5 menit setelah Minecraft sehat, lalu setiap 6 jam. Arsip yang lebih tua dari 7 hari dapat dipangkas. Kalau server kosong saat dicek setelah backup, jadwal berikutnya menunggu pemain masuk lagi. Lewat RCON, container menyimpan world, menjeda penulisan saat membuat arsip, lalu mengaktifkannya kembali. Hook mengirim kabar ke chat sebelum dan sesudah backup. Di Compose, tulis `$$` agar shell container yang membaca variabel seperti `$RCON_HOST` saat hook berjalan. [Dokumentasi itzg/mc-backup](https://github.com/itzg/docker-mc-backup)

Sebelum update Minecraft atau mod, tunggu kalau backup terjadwal sedang berjalan. Setelah itu, buat backup manual, cek log, dan pastikan arsip baru muncul.

```bash
docker exec minecraft-backup backup now
sudo ls -lh /srv/minecraft-backups/
```

Pastikan host punya `zstd`, lalu uji arsip yang baru dibuat dengan mengekstraknya ke direktori terpisah.

```bash
uji_backup=$(mktemp -d)
sudo tar --zstd -xf /srv/minecraft-backups/world-YYYYMMDD-HHMMSS.tar.zst -C "$uji_backup"
sudo ls -lah "$uji_backup"
```

Cek folder world dan konfigurasi hasil ekstraksi. Backup default melewati berkas `.jar`, jadi simpan daftar versi atau salinan mod yang dibutuhkan untuk membangun kembali server. Taruh minimal satu salinan arsip di disk lain untuk berjaga-jaga kalau disk host rusak. [Pengaturan arsip itzg/mc-backup](https://github.com/itzg/docker-mc-backup#environment-variables)

Untuk restore, pilih arsip yang dibuat sebelum masalah terjadi. Hentikan `minecraft-backup`, lalu `minecraft`. Salin dulu folder data saat ini, lalu pulihkan bagian yang dibutuhkan dari hasil ekstraksi dengan kepemilikan dan izin berkas yang sama. Nyalakan Minecraft dan cek world sebelum menjalankan backup lagi. Kalau masalahnya bangunan yang dirusak, telusuri perubahan lewat Ledger dan pertimbangkan rollback sebatas perubahan itu. [Dokumentasi Ledger](https://modrinth.com/mod/ledger)
