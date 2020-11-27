### KONFIGURASI APACHE2 

***


1.  Pertama kita harus mengaktifkan interface kedua dengan perintah $ ifconfig enp0s8 up, kemudian kita ping ke domain google.

![](https://1.bp.blogspot.com/-sQJEKcHK_YQ/X8CkPPT--LI/AAAAAAAAKRQ/CRS3VwEwPTsYYSR7kINEtXDQ15z8MFsMgCLcBGAsYHQ/s641/Screenshot_a.png)

2. Selanjutnya kita buat direktorynya di dalam /var/www dahulu seperti di bawah.

![](https://1.bp.blogspot.com/-KmtVkUyhRZs/X8CmIeYw8iI/AAAAAAAAKRg/mCs4h_bFU5UzK7QFCnUNElwvZ3r4LD5UACLcBGAsYHQ/s543/Screenshot_7.png)

3. Jika sudah kita cek dengan perintah $ cd /var/www kemudian $ ls -lah apakah foldernya sudah ada atau belum lalu kita lihat permission nya apakah sudah 755 atau belum jika belum ubah terlebih dahulu.

![](https://1.bp.blogspot.com/-VcInlXapZXw/X8CnNSx1UFI/AAAAAAAAKRo/Px06yXo1l4sncq_eOWcFw6-E9XjyP-GpwCLcBGAsYHQ/s439/Screenshot_8.png)

4. Kemudian masuk ke dalam direktori yang /var/www/khalid.com/public_html

![](https://1.bp.blogspot.com/-9E1sjE_uDek/X8CoaAHBXSI/AAAAAAAAKSA/zWJS6-VqdqQORaiGQr4yODMoHJHDRgdbwCLcBGAsYHQ/s460/Screenshot_9.png)

5. Lalu kita buat file index nya, setelah itu masuk ke dalam file nya $ nano index.html

![](https://1.bp.blogspot.com/-I3Ioirizpeg/X8Cozcxa27I/AAAAAAAAKSQ/qYxP-r3hKuMDPLyK_KsUv_hNgw7TIJuCwCLcBGAsYHQ/s484/Screenshot_11.png)

6. Setelah masuk kita edit dengan menggunakan tag html seperti di bawah 

![](https://1.bp.blogspot.com/-8tYNLQMZc7Y/X8CpaY_ZqsI/AAAAAAAAKSg/p5b0Jan-zRA55L7uuVfNA2vVBteLgWbsACLcBGAsYHQ/s797/Screenshot_12.png)

7. Kemudian keluar dari folder khalid dengan perintah $ cd ..

![](https://1.bp.blogspot.com/-5U2HMtsU-1U/X8Cp-gAeYVI/AAAAAAAAKSw/sxVXYucV170LwrGMs7RHegDSE89da7AbgCLcBGAsYHQ/s405/Screenshot_13.png)

8. Masuk ke folder yang sudah kita buat juga tadi /var/www/fatur.com/public_html

![](https://1.bp.blogspot.com/-QWUf7s4Jcd0/X8Cqsza_TVI/AAAAAAAAKTA/3vXcLVfWC3Q-p3CVGJlE61EYXbhWc37_gCLcBGAsYHQ/s389/Screenshot_14.png)

9. Lalu kita edit seperti sebelumnya dengan tag html 

![](https://1.bp.blogspot.com/-Fy2xnOFqmgI/X8CrBNleEmI/AAAAAAAAKTM/cwbMfBLa7W4nErWZp530Z8PvJAZ0oUiJgCLcBGAsYHQ/s478/Screenshot_15.png)

![](https://1.bp.blogspot.com/-6lYvU7qWiG4/X8CrHwCPlmI/AAAAAAAAKTQ/wkKkmB2n_xMdJJNtjsV8OM9-MgPMlF7DgCLcBGAsYHQ/s793/Screenshot_16.png)

10. Masuk ke folder apache2 nya dengan perintah $ cd /etc/apache2 ke mudian cek folder lalu masuk ke sites-available 

![](https://1.bp.blogspot.com/-uU-MmHsJpl0/X8Cr5c3z7zI/AAAAAAAAKTc/RZVGyyDFuS4mQMW13tdiYt5cAJEal8ANwCLcBGAsYHQ/s612/Screenshot_17.png)

11. kemudian salin file 000-default.conf ke file yang sudah kita buat 

![](https://1.bp.blogspot.com/-_Z-z0Wn2s4A/X8CsRlrNcrI/AAAAAAAAKTk/OtmcVlxSjgIWFrn2JSTHo5LN74gJyFUQwCLcBGAsYHQ/s624/Screenshot_18.png)

12. Lalu masuk ke folder sites-available lalu buka file yang sudah kita buat

![](https://1.bp.blogspot.com/-JbIAoJXPhgg/X8Csue_gzrI/AAAAAAAAKTs/mqbtqYunTIEPtkWyV4hh2tnHnSyk3BmXgCLcBGAsYHQ/s507/Screenshot_19.png)

13. Kemudian ubah file tersebut seperti gambar di bawah ini, lalu save

![](https://1.bp.blogspot.com/-dtt7ksCkYfU/X8CtGdKE4RI/AAAAAAAAKT0/N76eoweRq90VU2-q3zsXmNYT45x1z2YMwCLcBGAsYHQ/s799/Screenshot_20.png)

14. Copy file yang telah di buat dengan perintah $ cp (file yang ingin di copy) (file yang ingin di tuju)

![](https://1.bp.blogspot.com/-8Id97QUePA4/X8CtmhjpKLI/AAAAAAAAKT8/lHpnIvmNt5kVJwA8biJaw0dbTjj9wythwCLcBGAsYHQ/s609/Screenshot_21.png)

15. Masuk ke dalam file yang kalian tuju tadi, lalu isi file tersebut seperti gambar di bawah 

![](https://1.bp.blogspot.com/-i5Gxw96L-Dc/X8CufdYRBvI/AAAAAAAAKUM/dlbXKqsfGkowK8F_f-sQGdjwMMdVMsRLQCLcBGAsYHQ/s505/Screenshot_b.png)

![](https://1.bp.blogspot.com/-34DiPm8JKqU/X8Ct5Jw6grI/AAAAAAAAKUE/xBo5ZO_dKYE0GLB18tjzDJDlHy1xHUcCgCLcBGAsYHQ/s797/Screenshot_22.png)

16. Kita cek apakah port 80 sudah berjalan atau belum dengan perintah $ netstat -tlpn bisa kta lihat di sini bahwa sudah LISTEN 

![](https://1.bp.blogspot.com/-V8Kf3wpmzy8/X8Cu-LBmfgI/AAAAAAAAKUY/tXQl8EgeZsAnzg47Rs1PFaiuIcjFhuTNQCLcBGAsYHQ/s782/Screenshot_23.png)

17. Kita katifkan virtual Hosts nya dengan perintah $ a2ensite nama_file 

![](https://1.bp.blogspot.com/-c3jAqGS5au4/X8Cv8QPU1FI/AAAAAAAAKUk/MDgEcAj6uT8NGY5D_XhhCj485rPcLOQKQCLcBGAsYHQ/s538/Screenshot_24.png)

18. Kemudian kita install lynx terlebih dahulu 

![](https://1.bp.blogspot.com/-wNlX1GOz82M/X8CwJh26FhI/AAAAAAAAKUo/81f0vFFVwowRA5W-8whRgPXUWlIScDqTACLcBGAsYHQ/s583/Screenshot_5.png)

![](https://1.bp.blogspot.com/-ALyoz0d6HUo/X8CwUS_CIOI/AAAAAAAAKU0/d3eTiozF1YMSUIZ4DTbhBllutA7YclJ4ACLcBGAsYHQ/s797/Screenshot_6.png)

19. Kita masukan dahulu ip pada nama domain yang sudah kita buat agar lebih terarah

![](https://1.bp.blogspot.com/-gxXLQoszEss/X8CxDF4LpoI/AAAAAAAAKVI/C67InNUlBREdTEdCtaBvGxoRt1b1hqn9QCLcBGAsYHQ/s801/Screenshot_27.png)

20. Lalu kita reload apache2 nya dengan perintah $ systemctl realod apache2 

![](https://1.bp.blogspot.com/-C8cFifCh-q4/X8CwqU2WVZI/AAAAAAAAKVA/3rhrlkRAxIgJ4EkAsDXZxXJZXVGE8tZQQCLcBGAsYHQ/s540/Screenshot_25.png)

Percobaan pada lynx 

1. Masuk ke lynx kalian seperti di bawah 

![](https://1.bp.blogspot.com/-aV8vXwG4Pgc/X8CxRGj9IMI/AAAAAAAAKVQ/FojjsP8HGBksRsTaZgnATZNEJkuXMerHQCLcBGAsYHQ/s461/Screenshot_28.png)

2. Maka tampilannya akan sesuai dengan yang sudah kita buat pada index nya 

![](https://1.bp.blogspot.com/-lZnc39iD5l0/X8Cx6qjH5vI/AAAAAAAAKVc/XizS3-wcjY4rqRHkIksiXq-67nzNjtuLQCLcBGAsYHQ/s798/Screenshot_29.png)

3. Kita cek juga yang ke2 sama seperti sebelum nya 

![](https://1.bp.blogspot.com/-CBMyrU20i1U/X8CyROJbLLI/AAAAAAAAKVk/ao9AuXobI_Qw__BmqcPByvO_VCNlA7nLQCLcBGAsYHQ/s468/Screenshot_30.png)

![](https://1.bp.blogspot.com/-JxahQMkY3Y4/X8CyVzz3JXI/AAAAAAAAKVo/Sfhhd6__tEE6zFBpXD15E0KOE2ficBtxwCLcBGAsYHQ/s801/Screenshot_31.png)
