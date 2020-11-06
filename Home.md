1. Membuat User, yaitu dengan cara memasukan perintah /sbin/useradd namauser ini untuk debian 10, kalau untuk debian 9 cukup dengan perintah useradd namauser
Contoh :  /sbin/useradd computer.

 ![]( https://1.bp.blogspot.com/-k8p2szZVoHc/X6Qk_PJBgkI/AAAAAAAAKAY/vNZ4osfb1Jki-bzLBCsnyHdEsk76oQxDQCLcBGAsYHQ/s400/Screenshot_1.png)

2. Membuat Group, yaitu dengan cara memasukan perintah/sbin/groupadd namagroup ini juga berlaku pada debian 10 saja, jika menggunakan debian 9 cukup dengan perintah groupadd namagroup.
Contoh : /sbin/groupadd laptop

 

3. Membuat Folder atau direktori, yaitu dengan cara memasukan perintah mkdir.
Contoh : mkdir direktur_teknologi 

 

4. Setelah selesai lalu masukan folder sebagai home direktori dari yang sudah kita buat di atas dengan perintah /sbin/usermod –a namauser –d namafolder –G namagroup
Ingat!!! penggunaan /sbin/ hanya pada debian 10 
Contoh : /sbin/usermod –a computer –d direktur_teknologi –G laptop 

 

5. Nah kemudian setelah melakukan konfigurasi lalu selanjutnya kita cek dengan menggunakan perintah cat /etc/group
Contoh : cat /etc/group

 

Hasil dari konfigurasi di atas :

 
