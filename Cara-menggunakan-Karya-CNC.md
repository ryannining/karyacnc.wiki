# Proses memindahkan objek ke karyacnc

Karya cnc bisa dibuka di website <a href="http://www.tokosenterled.com/cnc" target=new/>KaryaCNC Online</a> , atau setiap pembelian WEMOS D1 CNC control maka didalam flash wemos sudah disertakan, sehingga untuk memakainya tinggal membuka browser dan bisa mengontrol mesinnya juga.

Untuk memakai software ini dibutuhkan corel. Semua objek gambar di corel bisa diubah ke GCODE. Yaitu dengan cara copy (Ctrl+C) objek yang akan dipakai di corel

<img src="https://user-images.githubusercontent.com/11457832/40887363-153089cc-6772-11e8-9b2a-4ef76f8369c9.png" width=300>

Setelah objek dikopi , maka buka software karyacnc di www.tokosenterled.com/cnc dan klik di halaman (bukan di kolom input) dan tekan Ctrl+C

<img src="https://user-images.githubusercontent.com/11457832/40887387-54abf14a-6772-11e8-848f-d1bd6e0512a4.png" width=500>

Tampak bahwa hanya objek angka 0 yang dipilih di corel yang dijadikan Gcode. Dibagian bawah preview terdapat ukuran objek. Ukuran objek ini dari corel juga memperhitungkan tebal outline. Berguna untuk mesin CNC, dimana kita atur outlinenya adalah diameter tools.

## Mengatur resolusi DPI
Apabila kita akan memproses objek yang kecil, memang hasilnya kurang bagus, misalkan objek dengan tinggi 5mm seperti ini

![image](https://user-images.githubusercontent.com/11457832/40887435-ffb24a30-6772-11e8-8dea-12d64d23cd02.png)

Menjadi seperti ini

![image](https://user-images.githubusercontent.com/11457832/40887444-12519f38-6773-11e8-9149-64c4827dcdbe.png)

Cara memperbaiki kualitasnya adalah dengan menskala gambar di corel, misal menjadi 10x, kemudian sebelum di Paste ke karyaCNC, ubah DPI menjadi 72 dikali skala yang dipakai (jadi 720). Perlu diperhatikan, nilai outline harus diskala juga, karena corel tidak otomatis membesarkan outline saat kita merubah skala objek.

hasilnya adalah seperti ini

![image](https://user-images.githubusercontent.com/11457832/40887463-735fbaa8-6773-11e8-8503-4913e6d7130b.png)

## Merubah setting Gcode yang dihasilkan

Mesin Laser dan CNC misalnya memiliki perbedaan di adanya sumbu Z di cnc. Untuk menghasilkan gcode sesuai kebutuhan maka di bagian kiri ada setting yang bisa diubah.

![image](https://user-images.githubusercontent.com/11457832/40887511-12640636-6774-11e8-9aac-a74993f60297.png)

Retrace smoothness - mengatur efek penghalusan pada saat gambar dipaste.

* **DPI** - mengatur skala hasil gcode
* **Machine** - jenis mesin yang digunakan
* **Material** - Database material (membantu set nilai2 setting otomatis, termasuk perkiraan harga bahan dan jasa)
* **Tools off** - Gcode saat tools dimatikan
* **Tools on** - Gcode yang dijalankan saat mulai memakai tools (beda antara laser dan CNC). Untuk cnc ada parameter khusus **cncz** yang akan diganti oleh software nantinya sesuai posisi z yang sedang diproses
* **Travel** - Kecepatan pada saat tidak menyalakan tools
* **Feed** - Kecepatan saat tools nyala
* **Repeat** - Berapa kali pengulangan. Untuk CNC setiap pengulangan, nilai posisi Z akan diturunkan sejumlah kedalaman yang diinginkan dibagi diulang berapa kali.
* **Z Down** - Kedalaman total pemakanan tools CNC
* **Tab cutout** - Berapa tinggi bagian bantu yang menjaga supaya objek tidak lepas/terpotong trus terpental.

* **Flipx** - membalik gambar
* **Rotate** - memutar gambar 90derajat
 
## Hasil GCODE

Hasil Gcode bisa digunakan dengan mengkopi dan memakainya di software lain seperti Repetier Host, dll. Yang perlu diperhatikan saat memakai software lain , aktifkan mode Ping-pong pada komunikasinya.

Ada 3 jenis GCODE yang dihasilkan

* Preview - menggerakkan mesin mengitari area yang akan dipakai, bermanfaat untuk melihat apakah area yang dipakai cukup.
* Init - ini ga penting si :smile: 
* **GCODE** - ini yang paling penting.

Untuk melihat simulasi hasil gcode ada tombol link ke website yang menyediakan simulasi, cukup copy dan paste hasil GCODE ke web tersebut dan klik PLOT.

