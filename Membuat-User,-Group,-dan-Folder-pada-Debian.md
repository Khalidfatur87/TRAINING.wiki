1. Membuat User, yaitu dengan cara memasukan perintah /sbin/useradd namauser ini untuk debian 10, kalau untuk debian 9 cukup dengan perintah useradd namauser
Contoh :  /sbin/useradd computer.

 ![]( https://1.bp.blogspot.com/-k8p2szZVoHc/X6Qk_PJBgkI/AAAAAAAAKAY/vNZ4osfb1Jki-bzLBCsnyHdEsk76oQxDQCLcBGAsYHQ/s400/Screenshot_1.png)

2. Membuat Group, yaitu dengan cara memasukan perintah/sbin/groupadd namagroup ini juga berlaku pada debian 10 saja, jika menggunakan debian 9 cukup dengan perintah groupadd namagroup.
Contoh : /sbin/groupadd laptop

![]( https://1.bp.blogspot.com/-LeH1PfKNFqM/X6QmUCBht8I/AAAAAAAAKAo/3KBCWsk_rcE-OhsKgh62CyXqQLw_wSJFQCLcBGAsYHQ/s387/Screenshot_2.png)

3. Membuat Folder atau direktori, yaitu dengan cara memasukan perintah mkdir.
Contoh : mkdir direktur_teknologi 

![]( https://1.bp.blogspot.com/-IRbs-pvBNW4/X6Qm-Tii0ZI/AAAAAAAAKAw/8R6qzYSofdAoTZLYo0weYRql3kxqSaO5QCLcBGAsYHQ/s407/Screenshot_3.png)

4. Setelah selesai lalu masukan folder sebagai home direktori dari yang sudah kita buat di atas dengan perintah /sbin/usermod –a namauser –d namafolder –G namagroup
Ingat!!! penggunaan /sbin/ hanya pada debian 10 
Contoh : /sbin/usermod –a computer –d direktur_teknologi –G laptop 

![]( https://1.bp.blogspot.com/-9ptwO1cXMVw/X6S26asYNdI/AAAAAAAAKBA/Te2eSpg5C7k6Maso4WnyT0TyuXEO_jWCACLcBGAsYHQ/s678/Screenshot_4.png)

5. Nah kemudian setelah melakukan konfigurasi lalu selanjutnya kita cek dengan menggunakan perintah cat /etc/group
Contoh : cat /etc/group

 ![]( https://1.bp.blogspot.com/-fdECKGgp7J4/X6S3WTQ1i0I/AAAAAAAAKBI/fuMhZVniegsgE0r83qkSz_NNeI03vFcSACLcBGAsYHQ/s337/Screenshot_6.png)

Hasil dari konfigurasi di atas :

![]( https://1.bp.blogspot.com/-kr_XUJd34TU/X6S3gxqx7WI/AAAAAAAAKBM/sO3dGBK1aJUy8nbV3fpEYt3BIl5mlFGcgCLcBGAsYHQ/s323/Screenshot_5.png)
