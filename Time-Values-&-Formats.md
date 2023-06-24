Minecraft menggunakan tick game untuk melacak waktu secara internal, tetapi ini bukan konsep yang ramah pengguna. Secara singkat, satu tick di Minecraft adalah 0,277-diulang 7 detik dalam game. Ini sama dengan 1000 tick per jam dalam game dan 24.000 tick per hari dalam game. Selanjutnya, 0 tick menunjukkan awal siang hari (pukul 6:00 dalam game), bukan tengah malam seperti yang diperkirakan. Anda dapat membaca lebih lanjut tentang hal ini [di sini] (https://minecraft.gamepedia.com/Day-night_cycle).

Untuk menyederhanakan hal ini bagi pengguna, Waktu & Cuaca Pemain menerima format Jam: Menit 24-jam serta "nama event" yang sesuai dengan event dalam game tertentu. Hal ini dijelaskan dalam dokumen ini.

## Dengan Nilai Waktu Konvensional
Player Time & Weather dapat menerima nilai waktu konvensional dalam format 24 jam. Jadi, `8:30` adalah delapan jam dan tiga puluh menit setelah tengah malam dan `10:00` hanya sepuluh jam dan nol menit setelah tengah malam. Di balik layar PT&W menghitung jumlah total menit sejak tengah malam, mengalikannya dengan jumlah tick dalam satu menit dalam game 16,66 - berulang-6, dan membulatkannya menjadi jumlah tick sebelum meneruskan hasilnya ke API Bukkit.

## Dengan Nama Event
Minecraft memiliki beberapa event tertentu yang terjadi pada waktu tertentu sepanjang hari. Mengingat event-event ini berdasarkan nama sering kali lebih mudah daripada mengingat jumlah tick counts atau nilai waktu. Karena alasan ini, beberapa commands menerima nama-nama event berikut ini:

|   Name   | Nilai Waktu Konvensional | Waktu dalam Minecraft Ticks |
|:--------:|------------------------:|------------------------:|
| sunrise  |                   05:00 |                   23000 |
| morning  |                   06:00 |                       0 |
| day      |                   07:00 |                    1000 |
| noon     |                   12:00 |                    6000 |
| sunset   |                   18:00 |                   12000 |
| night    |                   19:00 |                   13000 |
| midnight |                   00:00 |                   18000 |

## Waktu Relatif
Command `/ptw rtset` juga menggunakan format waktu ini, namun berperilaku sedikit berbeda dari `/ptw tset`. Jika Anda memberikan `rtset` sebuah nama event atau waktu berformat 24 jam, Player Time & Weather akan mengatur waktu relatif Anda sedemikian rupa sehingga _outcome_ adalah waktu yang ditentukan. Namun, jika Anda memberikan sejumlah tick, ia akan memajukan waktu relatif Anda dengan jumlah tick yang ditentukan, apa pun hasilnya. Dalam kedua kasus tersebut, setelah waktu nyata Anda diubah, waktu akan terus maju bersama dengan waktu asli... mempertahankan penyesuaian relatif di antara keduanya.