_**Commands yang hanya bisa di jalankan oleh player di dalam game.**_

[Permissions Disini](https://github.com/GazorHuman/Player-Time-Weather-ID/wiki/Permissions).
***
### /ptw
**Deskripsi**: Command lain dari /ptw status. \
**Pengunaan**: `/ptw`
***
### /ptw status
**Deskripsi**: Melihat status Player Time & Weather dirimu yang sekarang. \
**Pengunaan**: `/ptw status`
***
### /ptw tset
**Deskripsi**: Mengubah time di world kamu. Time tidak berjalan. \
**Pengunaan**: `/ptw tset <time>`

`<time>` bisa menjadi:
- sebuah angka dari game ticks, antara `0` sampai `24000`
- bentuk time 24 jam, antara `00:00` sampai `24:00`
- bentuk peridoe time seperti `morning`, `day`, `noon`, or `night`

Untuk mengetahui lebih lanjut silahkan menuju [Time Values & Formats](https://github.com/GazorHuman/Player-Time-Weather-ID/wiki/Time-Values-&-Formats).
***
### /ptw rtset
**Deskripsi**: Mengubah time di world kamu. Time Berjalan. \
**Pengunaan**: `/ptw rtset <time-offset>`

`<time-offset>` memiliki format yang sama seperti `<time>` di `/ptw tset` tetapi nama event dan nilai waktu 24 jam akan mengatur waktu relatif sehingga hasilnya adalah waktu yang ditentukan sementara ticks server akan menyesuaikan waktu relatif dengan jumlah ticks yang ditentukan.
***
### /ptw tsync
**Deskripsi** Mengsingkronisasi atau Menyamakan world time yang kamu set dengan world time asli (server). \
**Pengunaan**: `/ptw tsync`
***
### /ptw wset
**Deskripsi**: Mengatur weather di world kamu.\
**Pengunaan**: `/ptw wset <CLEAR|DOWNFALL>`
***
### /ptw wsync
**Deskripsi**: Mengsingkronisasi atau Menyamakan world weather yang kamu set dengan world weather asli (server). \
**Pengunaan**: `/ptw wsync`
***
### /ptw sync
**Deskripsi**: Mengsingkronisasi atau Menyamakan kedua world time dan weather yang kamu set dengan yang asli (server). \
**Pengunaan**: `/ptw sync`