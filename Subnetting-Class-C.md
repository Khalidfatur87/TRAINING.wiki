•	Subnetting

1.	192.168.22.1/24
Jumlah Ip      = 2^(32-24) = 2^8  = 256
Seluruh host = 256-2 = 254
(Di kurang 2 karena dibagi untuk Network ID dan Broadcast ID)
Range Ip        = 192.168.22.0 – 192.168.22.255
Host min       = 192.168.22.1
Host max      = 192.168.22.254
Network       = 192.168.22.0
Broadcast     = 192.168.22.255
Subnetmask = 255.255.255.(256-n)
N=Jumlah Ip = 255.255.255.(256-256) = 255.255.255.0

2.	192.168.22.1/28
Jumlah Ip      = 2^(32-28) = 2^4  = 16
Seluruh host = 16-2 = 14 
(Di kurang 2 karena dibagi untuk Network ID dan Broadcast ID)
Range Ip        = 192.168.22.0 – 192.168.22.15
Host min       = 192.168.22.1
Host max      = 192.168.22.14
Network       = 192.168.22.0
Broadcast     = 192.168.22.15
Subnetmask = 255.255.255.(256-n)
N=Jumlah Ip = 255.255.255.(256-16) = 255.255.255.240



3.	192.168.23.1/26
Jumlah Ip      = 2^(32-26) = 2^6 = 64
Seluruh host = 64-2 = 62
(Di kurang 2 karena dibagi untuk Network ID dan Broadcast ID)
Range Ip        = 192.168.22.0 – 192.168.22.63
Host min       = 192.168.22.1
Host max      = 192.168.22.62
Network       = 192.168.22.0
Broadcast     = 192.168.22.63
Subnetmask = 255.255.255.(256-n)
N=Jumlah Ip = 255.255.255.(256-64) = 255.255.255.192

4.	172.16.0.1/25
Jumlah Ip      = 2^(32-25) = 2^7 = 128
Seluruh host = 128-2 = 126
(Di kurang 2 karena dibagi untuk Network ID dan Broadcast ID)
Range Ip        = 172.16.0.0 – 172.16.0.127
Host min       = 172.16.0.1
Host max      = 172.16.0.126
Network       = 172.16.0.0
Broadcast     = 172.16.0.127
Subnetmask = 255.255.255.(256-128)
N=Jumlah Ip = 255.255.255.(256-128) = 255.255.255.128

5.	172.16.1.1/27
Jumlah Ip      = 2^(32-27) = 2^5 = 32
Seluruh host = 32-2 = 30
(Di kurang 2 karena dibagi untuk Network ID dan Broadcast ID)
Range Ip        = 172.16.1.0 – 172.16.0.31
Host min       = 172.16.1.1
Host max      = 172.16.1.30
Network       = 172.16.1.0
Broadcast     = 172.16.1.31
Subnetmask = 255.255.255.(256-n)
N=Jumlah Ip = 255.255.255.(256-32) = 255.255.255.224
6.	172.16.2.1/26
Jumlah Ip      = 2^(32-26) = 2^6 = 64
Seluruh host = 64-2 = 62
(Di kurang 2 karena dibagi untuk Network ID dan Broadcast ID)
Range Ip        = 172.16.2.0 – 172.16.2.63
Host min       = 172.16.2.1
Host max      = 172.16.2.62
Network       = 172.16.2.0
Broadcast     = 172.16.2.63
Subnetmask = 255.255.255.(256-n)
N=Jumlah Ip = 255.255.255.(256-64) = 255.255.255.192

7.	192.168.20.1/28
Jumlah Ip      = 2^(32-28) = 2^4 = 16
Seluruh host = 16-2 = 14
(Di kurang 2 karena dibagi untuk Network ID dan Broadcast ID)
Range Ip        = 192.168.20.0 – 192.168.20.15
Host min       = 192.168.20.1
Host max      = 192.168.20.14
Network       = 192.168.20.0
Broadcast     = 192.168.10.15
Subnetmask = 255.255.255.(256-n)
N=Jumlah Ip = 255.255.255.(256-16) = 255.255.255.240



