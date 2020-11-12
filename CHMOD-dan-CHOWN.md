* Chmod merupakan singkatan dari Change Mode (mengubah mode) perintah ini digunakan untuk mengubah hak akses atau permission file dan folder, ada tiga jenis hak akses yang biasanya dipakai pada chmod beserta simbol yaitu:
r = read/membaca
W = write/menulis 
X = execute/menjalankan

Nilai pada masing - masing simbol itu pun berbeda
0 = no permission
1 = --x = execute
2 = -w- = write
3 = -wx = write and execute 
4 = r-- = read
5 = r-x = read and execute
6 = rw- = read and write
7 = rwx = read, write, and execute

jika di jumlah total nya menjadi 7 **r+w+x**=7 (4+2+1=7)

Disini ada per mission **-rw-r-xr-x **berapakah nilai permission berikut: 
**-rw-r-xr-x** = 655 kenapa bisa 655 karena : **-rw** =6, **r-x**=5, **r-x**=5.

contoh 1 mengubah permission (chmod) dengan permission **655**
1. Cek folder yang telah kita buat terlebih dahulu 

![](https://1.bp.blogspot.com/-pU-ppC6u1Oc/X608hCtilvI/AAAAAAAAKE8/cAjXaBFJSqM6WmjpUwWR71vlMds5W5iVACLcBGAsYHQ/s541/Screenshot_1.png)

2. Lalu kita masuk ke folder yang ingin di ubah permission file nya, bisa kita lihat di gambar bahwa permission nya masih **644**

![](https://1.bp.blogspot.com/-vTq-5yiiDxk/X608r0MFInI/AAAAAAAAKFE/8bGJVS0cnJsYgMzkfQ9PGnOB0xOL1ofTQCLcBGAsYHQ/s503/Screenshot_3.png)

3. Kemudian kita ubah permissionnya menjadi **655** dengan perintah seperti gambar dibawah, di sini saya ubah semua permission pada file yang ada di folser itu dengan permission yang sama

![](https://1.bp.blogspot.com/-RiktmmrdB_A/X608uEraxyI/AAAAAAAAKFI/tEndeH1ATMQbhvn0zivs1eM75f_WoLSlwCLcBGAsYHQ/s572/Screenshot_4.png)

4. Jika sudah kita lihat lagi dengan mengecek permission yang telah kita buat tadi menjadi **655**

![](https://1.bp.blogspot.com/-htkoDaJWGAM/X6084t7iFDI/AAAAAAAAKFU/MZBD7-Kq7d4n4K8nBPAEiyiZUIQIS_OwACLcBGAsYHQ/s499/Screenshot_5.png)

contoh 2 mengubah permission (chmod) dengan permission **765**
1. Sama seperti tadi kita cek folder yang mau kita ubah permission pada file nya 

![](https://1.bp.blogspot.com/-pU-ppC6u1Oc/X608hCtilvI/AAAAAAAAKE8/cAjXaBFJSqM6WmjpUwWR71vlMds5W5iVACLcBGAsYHQ/s541/Screenshot_1.png)

2. Lalu kita masuk ke folder yang ingin di ubah permission file nya, bisa kita lihat di gambar bahwa permission nya masih **644**

![](https://1.bp.blogspot.com/-82kam0hoqVk/X6086nBo_BI/AAAAAAAAKFY/Z7cHL3rOLsEbHbEGNTjiy6QS8Q6Zf5EWgCLcBGAsYHQ/s468/Screenshot_6.png)

3. Kemudian kita ubah permissionnya menjadi **765** dengan perintah seperti gambar dibawah, di sini saya ubah semua permission pada file yang ada di folser itu dengan permission yang sama

![](https://1.bp.blogspot.com/-MniofnTS2zE/X6088ZsHi4I/AAAAAAAAKFg/NDz_6Mov6ack1v3fZIOV5RFIV81R-F0jgCLcBGAsYHQ/s546/Screenshot_7.png)

4. Jika sudah kita lihat lagi dengan mengecek permission yang telah kita buat tadi menjadi **765**

![](https://1.bp.blogspot.com/-kCTczNFvADY/X609JZbhPLI/AAAAAAAAKFs/PTTtWKiI4fYx44OQN6MyCEzrhKdx7qmNwCLcBGAsYHQ/s466/Screenshot_8.png)

Nah jika sudah tanda nya berhasil merubah permission nya 

Selanjutnya kita membahas chown apa itu chown
* Chown merupakan singkatan dari Change Owner yang artinya mengubah pemilik, chown merupakan perintah Linux yang berfungsi sebagai bisa menggubah kepemilikan suatu file atau folder ke user yang berbeda 

contoh :
1. Pertama kita cek dulu folder atau direktory yang sudah kita buat sebelumnya 

![](https://1.bp.blogspot.com/-B5VWvhsp1aI/X609OA2ebTI/AAAAAAAAKF0/UmHR6Xk0ZqUbIkb9-aXnQQranJEJxey6gCLcBGAsYHQ/s536/Screenshot_9.png)

2. Masuk kedalam folder yang kita inginkan

![](https://1.bp.blogspot.com/-1quWuWBc8DQ/X609QZV5FvI/AAAAAAAAKF4/GUhA_H_-K0MqkrNXzqAodKWUOy8f7JIAQCLcBGAsYHQ/s395/Screenshot_10.png)

3. Kemudian kita cek apakah folder atau direktory tersebut sudah memiliki user, disini user nya masih root 

![](https://1.bp.blogspot.com/-mzzUmKQ4p_A/X609Ssg5m1I/AAAAAAAAKF8/JJIHKLOyb_85GlFaxzJji4s3Ha5vxHHQgCLcBGAsYHQ/s466/Screenshot_11.png)

4. Setelah itu barulah kita mulai memasukan user nya dengan yang sudah dibuat sebelum nya, cara nya masukan perintah **chown -R nama user:nama user namafolder **

![](https://1.bp.blogspot.com/-_4bXljV8MjU/X609U7clWdI/AAAAAAAAKGA/Nkdby1HUDm8XDC0hsir9w7mSIDTuRi9OACLcBGAsYHQ/s802/Screenshot_12.png)

5. Jika sudah kita cek lagi apakah user nya sudah terganti atau belum

![](https://1.bp.blogspot.com/-FtvwNWpF-wQ/X609XDqnudI/AAAAAAAAKGE/dIv_o5DciwUqaEb4NuxZfNYoJM96qwb6ACLcBGAsYHQ/s460/Screenshot_13.png)

6. Selanjutnya kita coba mengakses file atau folder atau direktory tersebut dengan menggunakan user lain yang juga sudah kita buat sebelunnya 

![](https://1.bp.blogspot.com/-Ue259TBK7eg/X609w7mDXBI/AAAAAAAAKGc/__0TsF50E2Ag9PcD7HHLTLo7fB_56A2PwCLcBGAsYHQ/s466/Screenshot_14.png)

7. Lalu kita coba untuk mengedit salah satu file 

![](https://1.bp.blogspot.com/-km664tf-OEs/X6091CXNR0I/AAAAAAAAKGk/P1sFftRyxvIc94urvNNa63KXcvAg7uxAgCLcBGAsYHQ/s136/Screenshot_16.png)
![](https://1.bp.blogspot.com/-296BX22RjyE/X6093xFT1_I/AAAAAAAAKGo/dbq6Yh7YQu4Oz9rJpQpuKbkyahsaAAR4gCLcBGAsYHQ/s735/Screenshot_17.png)

jika sudah masuk akan ada bacaan [File "acne.txt" is unwritable] yang artinya tidak diberikan akses untuk menulis di dalam file tersebut  

![](https://1.bp.blogspot.com/-4vv6gkBnqVc/X6096FoJUDI/AAAAAAAAKGs/tN2_UJzsIjshHgfXlv_sR2pyihRCgBp3ACLcBGAsYHQ/s799/Screenshot_18.png)

kalo kita coba untuk mensave maka akan ada bacaan [ Error writing acne.txt: permission danied ] yang artinya izin di tolak 

![](https://1.bp.blogspot.com/-gbfE5Jq6rwE/X6098RluQkI/AAAAAAAAKGw/vjWi6zfU00AzZXtVeKsvLSxLaZC2O753QCLcBGAsYHQ/s799/Screenshot_19.png)