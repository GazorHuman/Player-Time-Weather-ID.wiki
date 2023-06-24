**Catatan: Permissions adalah fitur eksperimental dan tidak dijamin bekerja dengan semua plugin Permissions. Lihat juga Masalah yang Diketahui di bawah ini. Jika Anda mengalami masalah apa pun dengan mereka, silakan membuat issue di [Author Repository](https://github.com/JadedDragoon/Player-Time-Weather/issues).**

_Permissions telah ditambahkan pada versi 0.5.0_b1 keatas_

_Player Time & Weather secara resmi mendukung plugin [LuckPerms](https://luckperms.net/)._

## Desain Permissions Plugin

Player Time & Weather dimaksudkan untuk tidak memerlukan konfigurasi apa pun untuk mendapatkan pengaturan yang berfungs. Ini termasuk tidak perlu mengizinkan permission. Karena alasan ini, semua izin diizinkan secara default melalui permission `ptw.*`. Setiap operator server yang menginginkan kontrol yang lebih baik harus menolak permission `ptw.*` secara global dan kemudian secara individual mengizinkan kembali izin perintah tertentu dalam konteks yang diinginkan.

Permission `ptw.status` diperlukan agar command apa pun dari plugin dapat berfungsi.

## Permissions List

| permission      | commands                          |
|:----------------|:---------------------------------:|
| ptw.*           | _semua_ (lihat [Masalah Permission](https://github.com/GazorHuman/Player-Time-Weather-ID/wiki/Permissions#Masalah-Permission))        |
| ptw.status      | /ptw & /ptw status _(dibutuhkan)_ |
| ptw.tset        | /ptw tset                         |
| ptw.rtset       | /ptw rtset                        |
| ptw.wset        | /ptw wset                         |
| ptw.sync        | /ptw sync                         |
| ptw.tsync       | /ptw tsync                        |
| ptw.wsync       | /ptw wsync                        |


## Masalah Permission
* *Untuk Plugin* *bPermissions* & *GroupManager*
  * Permission global `ptw.*` tidak berfungsi sebagaimana mestinya. Ini menonaktifkan semua perintah seperti yang diharapkan tetapi kemudian tidak dapat ditimpa untuk mengizinkan perintah satu per satu. Saya tidak tahu apakah ini adalah masalah dengan plugin ini atau masalah dengan SuperPerms yang mendasarinya di bukkit/spigot. 
  * **Solusi**: meniadakan izin perintah tertentu secara global... kemudian mengizinkannya kembali dalam konteks tertentu sesuai kebutuhan