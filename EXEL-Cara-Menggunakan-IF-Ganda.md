kali ini kita akan membahas cara menghitung menggunakan Rumus IF Ganda. Jadi IF ganda ini adalah fungsi rumus if exel yang di gabung kan ke dalam rumus if lain nya. Kasus itu sering di sebut dengan rumus If ganda, rumus If bertingkat, atau rumus if bercabang. Dalam istilah lain juga sering disebut Nested IF Function.

    Cara menggunakan rumus fungsi if yaitu dengan memasukan kedalam rumus fungsi if lain nya ke dalam argumen kondisi terpenuhi dan argumen kondisi tidak terpenuhi atau kedua nya sekaligus atau di sebut juga value true dan value false. 

Langsung saja kita coba cara penggunaan rumus fungsi Rumus IF value true dan value false dengan tabel data di bawah:

![](https://1.bp.blogspot.com/-RjALNjmmwj0/YDNXN9HhdCI/AAAAAAAALNs/0HPIxkwLY6EQvcPzNdLrlv8BQ4K5vf3cACLcBGAsYHQ/s1342/Screenshot_1.png)

IF Value True 

1. Masukan rumus fungsi If pada sel K5 seperti di bawah 
* Apabila formula if J5 lebih dari sama dengan 78 maka akan berlaku formula if ke 2 apabila nilai dari J5 kurang dari 78 maka hasil nya Value false yaitu "Kurang" 
* Pada formula ke 2 apabila nilai J5 lebih dari sama dengan 80 maka value true "Baik" apabila kurang dari 80 maka akan keluar value false yaitu"Cukup"

Di sini saya menjelaskan sedikit rumus nya = IF (J5>=78,IF(J5>=80,"Baik","Cukup"),"Kurang")

![](https://1.bp.blogspot.com/-WI0ggu3XcH4/YDSggBZlVBI/AAAAAAAALOI/YjhwO4KlYEw0KYTPn8tGAcdTaRryn5JUACLcBGAsYHQ/s1235/Screenshot_2.1.png)

2. Jika sudah tinggal di copy atau drag ke bawah seperti dibawah ini. Ini hasil dari kita menggunakan rumus if ganda dan ini hasilnya.

![](https://1.bp.blogspot.com/-WR7FR838qkI/YDSg098oWPI/AAAAAAAALOQ/pxT9CN76BAcPDniHO3k387V8u6EWzafQgCLcBGAsYHQ/s1235/Screenshot_3.1.png)

IF Value False

1. Masukan rumus fungsi If pada sel K5 seperti di bawah. 

Di sini saya menjelaskan sedikit rumus nya =IF(J5>=80,"Baik",IF(J5>=78,"Cukup","Kurang") 

* Jadi apabila nilai dari sel J5 itu lebih dari sama dengan 80 maka value true berlaku "Baik" tetapi apabila nilai dari sel J5 kurang dari sama dengan 80 maka berlaku formula yang ke 2
* Dan apabila nilai dari sel J5 itu lebih dari sama dengan 78 maka value true nilai nya "cukup" apabila kurang maka value false nilainya "Kurang".

![](https://1.bp.blogspot.com/-aQt98Mq3LLQ/YDNXRnxHXiI/AAAAAAAALNw/JWr3xUcps3QpbgM37wp2KoT3Vg5SYiYHACLcBGAsYHQ/s1338/Screenshot_2.png)

2. Jika sudah tinggal di copy atau drag ke bawah seperti dibawah ini. Ini hasil dari kita menggunakan rumus if ganda dan ini hasilnya.

![](https://1.bp.blogspot.com/-JQi1TS_ru0U/YDNXWKh10dI/AAAAAAAALN0/CpzyWwOgXaIUTg56Qw0CRQ0Z8QhF-6WDgCLcBGAsYHQ/s1341/Screenshot_3.png)