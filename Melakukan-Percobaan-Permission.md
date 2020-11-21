1. Disini saya buat terlebih dahulu user dengan perintah _ $ useradd namauser _

![](https://1.bp.blogspot.com/-cXDYTNKLlmA/X7Xle5qQedI/AAAAAAAAKJ0/dZX5jIXb50cQKIC0WoP4Zb0myUgvVyyUQCLcBGAsYHQ/s335/Screenshot_8.png)

   Kemudian cek dengan perintah _ $ cat /etc/group_

![](https://1.bp.blogspot.com/-f8zpm13AOuw/X7Xlg_1M1UI/AAAAAAAAKJ4/tWrlHMdNEbobvnM2iVgrGmI1nOS0X01pQCLcBGAsYHQ/s325/Screenshot_9.png)

   kita lihat di sini bahwa user sudah terbuat 

![](https://1.bp.blogspot.com/-2KmZsKBzg1c/X7Xljh_E1LI/AAAAAAAAKJ8/bJwBtCoogOwLByuh2_VrTDov2E0cUbJ9QCLcBGAsYHQ/s129/Screenshot_10.png)

2. Selanjutnya buat groupnya dengan perintah _$ groupadd namagroup_ 
 
![](https://1.bp.blogspot.com/-UXxWCHDsVaA/X7XlmVEHLQI/AAAAAAAAKKA/p_CulqK5CRkY7_JZKGrAEa_pe2tF4fzXACLcBGAsYHQ/s435/Screenshot_11.png)

   Kemudian cek dengan perintah _$ cat /etc/group_

![](https://1.bp.blogspot.com/--FUrHko34VI/X7Xloyu3pnI/AAAAAAAAKKE/2wR2rRtggXEMGIenKL-0-lbn5xupwaAzACLcBGAsYHQ/s327/Screenshot_12.png)

   bisa kita lihat bahwa group sudah terbuat

![](https://1.bp.blogspot.com/-nK9Kj9gjHwU/X7XltAM9fzI/AAAAAAAAKKI/962YImPVbXYiz9j2ElrV4y2A6KtmxfMPACLcBGAsYHQ/s218/Screenshot_13.png)

3. Lalu kita buat folder nya dengan perintah _$ mkdir namafolder_

![](https://1.bp.blogspot.com/-86eAHBSrXzo/X7Xlw5UK9vI/AAAAAAAAKKQ/2Urkr83puTUEx3FEYNc-JH9nBwmUS2GngCLcBGAsYHQ/s453/Screenshot_14.png)

4. Setelah selesai lalu masukan folder sebagai home direktori dari yang sudah kita buat di atas dengan perintah _$ -a namauser -d namafolder -G namagroup_

![](https://1.bp.blogspot.com/-PMCJJa_JxnM/X7Xl0EmvP6I/AAAAAAAAKKU/ixnA8rc6oDYcKossMacknqO8PDuRso3IQCLcBGAsYHQ/s766/Screenshot_15.png)

5. Kemudian kita lakukan pengecekan dengan perintah _$ cat /etc/group_

![](https://1.bp.blogspot.com/-FUZ4RTbP8x4/X7aKhfQ9DVI/AAAAAAAAKKs/pmJV2H81hckb_Vgo1b6UQZsKyw_DMFGewCLcBGAsYHQ/s339/Screenshot_16.png)

   setelah itu akan muncul hasil konfigurasi nya 

![](https://1.bp.blogspot.com/-ub1mKc9vyn0/X7aKjw5hh_I/AAAAAAAAKKw/-gmU1b4Iweoluwn-fN9lfvjOweDulm-0QCLcBGAsYHQ/s488/Screenshot_17.png)

Selanjutnya membuat file pada tiap - tiap direktory yang sudah di buat 

1. Direktory Developer_dan_Programer, disini kita masuk ke direktory tersebut terlaebiah dahulu dengan perintah $ cd namadirektory, lalu dengan membuat filenya masukan perintah _$ touch namafile_

![](https://1.bp.blogspot.com/-_y6GHRf5sHI/X7aKm02sxcI/AAAAAAAAKK0/f_J-rRpfryAAws2cUqEJdA8qELhrzUQ6gCLcBGAsYHQ/s595/Screenshot_18.png)

   Kemudian cek dengan perintah _$ ls -lah_

![](https://1.bp.blogspot.com/-mxI2d2KKAOA/X7aKpa06Z7I/AAAAAAAAKK4/MNqXglkxNXAGVKkK0xaVl9Bs1PmQ4U_kwCLcBGAsYHQ/s507/Screenshot_19.png)

2. Direktory Network_Enggineer, sama seperti sebelumnya kita buat juga file di dalam direktori nya 

![](https://1.bp.blogspot.com/-HwqUxNPqFL4/X7aKsOKPCaI/AAAAAAAAKK8/4HmtB-G3RkYkGbhVP5-Vel-sPjrhLsvCgCLcBGAsYHQ/s513/Screenshot_20.png)

   Kemudian cek dengan perintah _$ ls -lah_ 

![](https://1.bp.blogspot.com/-D2BM2MXWSDU/X7aN2MH1dZI/AAAAAAAAKLs/Jhcx3qyIg9k-32STlkhItmM0YhP8GcOegCLcBGAsYHQ/s478/Screenshot_21.png)

Jika sudah barulah kita akan mencoba mengubah permission pada file 
* Disini kita akan mengubah permission pada file yang ada di direktory Network_Enggineer dengan perintah seperti dibawah, kita perhatikan permission sebelumnya dan lihat perbedaan 

sebelum

![](https://1.bp.blogspot.com/-ELPsrKL7Qgg/X7aKsaBiEnI/AAAAAAAAKLA/EyyMhYmU3T43UyFrahuJmVLmoeV9dPktACLcBGAsYHQ/s474/Screenshot_22.png)

sesudah

![](https://1.bp.blogspot.com/-L_E1Hn85Ij8/X7aKs__mOEI/AAAAAAAAKLI/dOrd3EEUQccTMo4-wmlY4xxzqkj8plMCQCLcBGAsYHQ/s635/Screenshot_23.png)  

* Disini saya juga akan menambahkan lokasi user untuk file dengan perintah _$ chown namauser nama file_ 

![](https://1.bp.blogspot.com/-e1EurWjZcuo/X7itThWKR_I/AAAAAAAAKMY/lFAvNij41GAilUGixSAH6QwE4nIPU4ZBwCLcBGAsYHQ/s599/Screenshot_24.png)

Jika sudah kita akan coba permission dengan mengedit di dalam file Nertwork1.txt dengan user root 

![](https://1.bp.blogspot.com/-fX325_VZNdk/X7itTlToy7I/AAAAAAAAKMc/QWu1jw7zgmIwEOOAwyp7yr25WraQ2ue_wCLcBGAsYHQ/s512/Screenshot_25.png)

![](https://1.bp.blogspot.com/-w3sqKMufmTw/X7itTckYeZI/AAAAAAAAKMU/4jqJ1kKSAEcPG7a96r_0vyOrFtqH2N2MwCLcBGAsYHQ/s799/Screenshot_26.png)

bisa kita lihat permission di sini berhasil atau berfungsi 

![](https://1.bp.blogspot.com/-dXXlf5GNQio/X7itUG6T-UI/AAAAAAAAKMg/0jdBOUS1qosXDX4Fn0DnjbFqfdMT1AFxgCLcBGAsYHQ/s497/Screenshot_27.png)

Kemudian kita coba untuk menambahkan user didalam file Nertwork1.txt 

![](https://1.bp.blogspot.com/-IKWNuunxTxQ/X7itUmJiueI/AAAAAAAAKMo/71F2IPzLlJ8O1ulGtIczxSnjGurSYmiUQCLcBGAsYHQ/s606/Screenshot_29.png)

Setelah itu kita juga coba mengubah permisiion file nya lagi dengan permission yang berbeda di sini saya memberikan akses kepada user tegar hanya bisa Read kita bisa lihat di permission yang telah di ubah 

![](https://1.bp.blogspot.com/-zp4d_tVubEs/X7itVHA1H2I/AAAAAAAAKMs/_rh5G3_XiGwmhZzuj0dI-eQtwrjCTfgQQCLcBGAsYHQ/s622/Screenshot_30.png)

Selanjutnya kita coba untuk mengedit file Nertwork1.txt dengan user tegar apakah bisa atau tidak?, masukan perintah _$ su namauser_

![](https://1.bp.blogspot.com/-c-C3CYTO__w/X7itVENmYxI/AAAAAAAAKMw/TptmDSV6eLwVnNhG5ko-EYcov3kbl2x4QCLcBGAsYHQ/s624/Screenshot_31.png)

Jika sudah masuk akan ada bacaan [File "Nertwork1.txt" is unwritable] yang artinya tidak diberikan akses untuk menulis di dalam file tersebut karena akses user tegar hanya Read 

![](https://1.bp.blogspot.com/-M46qI89AG0o/X7itVTcE0WI/AAAAAAAAKM0/Rd0XczaWqJM6Uw1Zdzbdl_7d7NdVBipHwCLcBGAsYHQ/s800/Screenshot_32.png)

coba kita tulis bebas apakah bisa di save, kalo kita coba untuk mensave maka akan ada bacaan [ Error writing Nertwork1.txt: permission danied ] yang artinya izin di tolak

![](https://1.bp.blogspot.com/-jtFcMAyToC8/X7itVxNQr7I/AAAAAAAAKM4/h31SBi7rz30Pa09myzKV4DzUtcaAf5P0ACLcBGAsYHQ/s801/Screenshot_33.png)

Kita coba untuk melihat isi file apakah bisa atau tidak?, disini ternyata kita bisa melihat isi file yg sudah di buat sebelum nya karna user yang kita gunakan (user tegar) hanya bisa Read

![](https://1.bp.blogspot.com/-qhdVlEXLAkU/X7itWHsbe4I/AAAAAAAAKM8/-t9-hS0e3rMGLyohiq-OX8qBxRcRRtWpQCLcBGAsYHQ/s225/Screenshot_34.png)


