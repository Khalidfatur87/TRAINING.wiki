Fungsi dari rumus ini adalah agar kita dapat dengan mudah mengambil beberapa karakter huruf pada text. Kita dapat mengambil bagian karakter huruf dari berbagai arah, dari arah kanan, dari arah kiri, dan juga bisa dari tengah karakter huruf itu sendiri. Contoh nya anda ingin memisahkan karakter huruf pada nama anda dari depan, tengah, maupun belakang.

Keterangan:

* Rumus Left   : Rumus Excel untuk mengambil karakter huruf dari kiri.
* Rumus Right : Rumus Excel untuk mengambil karakter huruf dari kanan.
* Rumus Mid   : Rumus Excel untuk mengambil karakter huruf dari tengah.
* Spasi juga dihitung pada saat pengambilan jumlah karakter huruf pada kata begitu pula dengan karakter lain yang tidak terlihat.

Berikut adalah cara penggunaan rumus Left, Mid, dan Right pada Ms Excel:

**RUMUS LEFT (KIRI)**

![](https://1.bp.blogspot.com/-km7NXhjkvOo/YDj1ynZkW3I/AAAAAAAALTE/hmvRIRZCThAtozpdQhSSim_RQPY5mNtmgCLcBGAsYHQ/s543/Screenshot_1.png)

Pada gambar di atas itu adalah penggunan rumus Left pada Ms Excel. Berikut penjelasannya:

Agar mempermudah dalam penjelasan di situ sudah ada bantuan Text yang merupakan arahan untuk rumus left.

* Saat menggunakan fungsi left untuk mengambil karakter pada text pastikan argumen karakter lebih besar dari pada nol(0) atau bernilai positif. Jika tidak maka akan terjadi kesalahan #VALUE! perhatikan soal no 1,2,dan 3.
* Apabila jumlah karakter atau jenis huruf tidak di tulis atau di kosongkan maka akan di asumsikan jadi 1 yaitu awalan kata dari sebelah kiri. Contoh seperti no 4.
* Jika jumlah karakter atau jenis huruf lebih besar dari jumlah kata maka Fungsi Left akan mengambil semua kata. Contoh seperti no 5. 

**RUMUS RIGHT (KANAN)**

![](https://1.bp.blogspot.com/-ArfVXP3se1I/YDj6ETIQxiI/AAAAAAAALTM/xTPZxqLMqioPINAYIBNwz4NxKxRf4aF2QCLcBGAsYHQ/s564/Screenshot_2.png)

Pada gambar diatas adalah penggunaan rumus Right pada Ms Excel. Berikut penjelasan nya:

* Argument pada jumlah karakter fungsi right harus lebih besar atau sama dengan  nol(0).
* Apabila di berinilai nol(0) maka akan menghasilkan text kosong contoh pada no 3.
* Argument jumlah karakter juga tidak boleh di kosongkan jika tidak akan di asumsikan satu atau di ambil huruf awal pada kata. Contoh pada no 4.
* Apabila argument jumlah karakter huruf melebihi dari jumlah kata maka Fungsi Right akan mengambil semua kata. Contoh pada no 5.

**RUMUS MID (TENGAH)**

![](https://1.bp.blogspot.com/-HhQ3CJPaYag/YDj83xO9hoI/AAAAAAAALTU/x93YZVfktCU8HVy-ogQBgqyARgl92WfkACLcBGAsYHQ/s549/Screenshot_3.png)

Pada gambar di atas adalah penggunaan rumus Mid pada Ms Excel. Berikut penjelasan nya:

Fungsi Mid ini juga bisa sebagai berfungsi sebagai rumus Left dan Right namun pada awalan pengambilan karakter huruf bisa dapat kita tentukan sendiri.

* Apabila jumlah karakter huruf lebih besar dari jumlah karakter huruf pada kata maka akan di asumsikan kosong. Contoh seperti no 3.
* Apabila awal karakter huruf lebih kecil dari jumlah karakter  huruf pada kata, namun Awalkarakter ditambah jumlah karakter huruf selanjutnya lebih besar dari jumlah karakter huruf pada kata maka akan di ambil huruf awal pada kata yang kita pilih sampai akhir kata. Contoh pada no 4.
* Apabila jumlah karakter huruf pada kata lebih kecil dari 1, Maka fungsi Mid akan terjadi kesalahan #VALUE!. Contoh pada no 5.
* Apabila jumlah karakter huruf negatif maka akan terjadi kesalahan #VALUE!. Contoh pada no 6. 
