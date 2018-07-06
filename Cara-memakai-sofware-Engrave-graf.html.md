![Grafir](https://scontent-sit4-1.xx.fbcdn.net/v/t1.0-9/35884188_10156821827240101_6510400139826298880_n.jpg?_nc_cat=0&oh=b94d1d931569a24dfad5379264071f00&oe=5BE9204A)

Jalankan dengan double klik `graf.html`. Kemudian, sama seperti karyacnc, copy paste gambar ke sini, otomatis akan muncul GCODE sesuai pilihan jenis mesin.

## Laser

Untuk laser hanya support firmware karyakontroller, dimana data laser dikirim sebagai encoded text a-z. Untuk laser jenis lain bisa dicoba2 memakai mode CNC, ubah setting tools On dan Off sesuai cara mengaktifkan lasernya.

## CNC


## Settings

* Width - resolusi gambar ke mesin, makin tinggi makin halus, makin berat proses pembuatan gcodenya. maksimal 1000
* Dither - Grayscale (w.i.p), floyd, sierra, clustered.
* Gamma - 1 = normal, naik tambah terang, turun tambah gelap
* Ramdom - Efek titik random
* Invert - Membalik hitam dan putih

* Mesin - CNC, Laser
* DPI - menentukan ukuran di mesin (tampil di kolom bawahnya)

### LASER

* Speed - kecepatan
* Pixel shift - Supaya bolak balik rata
* Tools on/off - ?

### CNC
* Tools on - nilai `cncz` akan diganti sesuai posisi down
* Tools off - Naikkan head, makin kecil z, makin cepet keseluruhan proses, tapi resiko
* CNC Zdown - kedalaman turun
 
## 2 proses

Secara software, sama seperti karyacnc dalam menentukan ukuran hasil. Sehingga bisa dipadukan dengan software karyacnc untuk mendapatkan proses engrave dan cutting dalam 1 pengerjaan.

Jadi, gcode dari graf.html ini dicopy paste ke karyacnc dan jalankan, kemudian baru paste image yang dipakai untuk cutting ke karyacnc dan jalankan.

![2 proses](https://scontent-sit4-1.xx.fbcdn.net/v/t1.0-9/35971432_10156821849265101_7015488538649034752_n.jpg?_nc_cat=0&oh=bfa60d33dcf5c177a350be441c5e6c85&oe=5BB92402)