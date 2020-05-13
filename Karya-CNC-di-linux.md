Untuk Linux, sama persis dengan windows, install google chrome. Dan jalankan sama persis, hanya saja software editor gambarnya diganti dengan Inkscape.

Prosesnya sama, copy paste, cuman mungkin perlu dicek DPI standar inkscape sepertinya bukan 72, tapi 96. Tapi ya dicek dan disesuaikan.

Di beberapa instalasi kami temukan harus setting ini dulu:

`sudo nano /etc/udev/rules.d/60-extra-acl.rules`

Ketik
`KERNEL=="ttyUSB[0-9]*", TAG+="udev-acl", TAG+="uaccess"`

Simpan
