### KONFIGURASI APACHE2 

***


1.  Pertama kita harus mengaktifkan interface kedua dengan perintah $ ifconfig enp0s8 up, kemudian kita ping ke domain google.

![](https://1.bp.blogspot.com/-sQJEKcHK_YQ/X8CkPPT--LI/AAAAAAAAKRQ/CRS3VwEwPTsYYSR7kINEtXDQ15z8MFsMgCLcBGAsYHQ/s641/Screenshot_a.png)

2. Selanjutnya kita buat direktorynya di dalam /var/www dahulu seperti di bawah.

![](https://1.bp.blogspot.com/-KmtVkUyhRZs/X8CmIeYw8iI/AAAAAAAAKRg/mCs4h_bFU5UzK7QFCnUNElwvZ3r4LD5UACLcBGAsYHQ/s543/Screenshot_7.png)

3. Jika sudah kita cek dengan perintah $ cd /var/www kemudian $ ls -lah apakah foldernya sudah ada atau belum lalu kita lihat permission nya apakah sudah 755 atau belum jika belum ubah terlebih dahulu.

![](https://1.bp.blogspot.com/-VcInlXapZXw/X8CnNSx1UFI/AAAAAAAAKRo/Px06yXo1l4sncq_eOWcFw6-E9XjyP-GpwCLcBGAsYHQ/s439/Screenshot_8.png)

4. Kemudian masuk ke dalam direktori yang /var/www/khalid.com/public_html

![](https://1.bp.blogspot.com/-ZEMfOQw2NOQ/X8CnxSNVyAI/AAAAAAAAKR0/DismB9aYRgUGy8WJSsgl3yNfPcCu_8ZzwCLcBGAsYHQ/s439/Screenshot_8.png)

5. Lalu kita buat file index nya, setelah itu masuk ke dalam file nya $ nano index.html





6. Setelah masuk kita edit dengan menggunakan tag html seperti di bawah 



7. Kemudian keluar dari folder khalid dengan perintah $ cd ..



8. Masuk ke folder yang sudah kita buat juga tadi /var/www/fatur.com/public_html



9. Lalu kita edit seperti sebelumnya dengan tag html 





10. Masuk ke folder apache2 nya dengan perintah $ cd /etc/apache2 ke mudian cek folder lalu masuk ke sites-available 



11. kemudian salin file 000-default.conf ke file yang sudah kita buat 



12. Lalu masuk ke folder sites-available lalu buka file yang sudah kita buat



13. Kemudian ubah file tersebut seperti gambar di bawah ini, lalu save



14. Copy file yang telah di buat dengan perintah $ cp (file yang ingin di copy) (file yang ingin di tuju)



15. Masuk ke dalam file yang kalian tuju tadi, lalu isi file tersebut seperti gambar di bawah 





16. Kita cek apakah port 80 sudah berjalan atau belum dengan perintah $ netstat -tlpn bisa kta lihat di sini bahwa sudah LISTEN 



17. Kita katifkan virtual Hosts nya dengan perintah $ a2ensite nama_file 



18. Kemudian kita install lynx terlebih dahulu 





19. Kita masukan dahulu ip pada nama domain yang sudah kita buat agar lebih terarah



20. Lalu kita reload apache2 nya dengan perintah $ systemctl realod apache2 



Percobaan pada lynx 

1. Masuk ke lynx kalian seperti di bawah 



2. Maka tampilannya akan sesuai dengan yang sudah kita buat pada index nya 



3. Kita cek juga yang ke2 sama seperti sebelum nya 




