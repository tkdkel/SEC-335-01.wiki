# Host Discovery
In this activity, we enumerated the hosts in the target network `10.0.5.0/24` using various techniques, beginning with "living-off-the-land techniques" and then adding tools to the mix.
> There are live systems on 10.0.5.2,21,22,and 23
1. Use Wireshark on Kali to begin capture on the eth0
2. Manually ping 10.0.5.21 and make sure to capture the ICMP echo request and reply
![image](https://github.com/tkdkel/SEC-335-01/assets/71239751/cd9e7547-4040-410d-855a-ddf595184458)
3. Create a one liner to ping ip's in the range of 10.0.5.2 - 10.0.5.50 that outputs a list of "up ip addresses" into a file called sweep.txt: 
```
for ip in $(seq 2 50); do ping 10.0.5.$ip -c 1 -W 1 | grep icmp_seq | grep -E "10.0.5.[0-9]|10.0.5.[0-9][0-9]" -o; done > sweep.txt
```
![image](https://github.com/tkdkel/SEC-335-01/assets/71239751/5941dc53-1468-4aa6-ad79-114ff648e067)  
4. Do the same thing using fping, but put it into sweep2.txt: 
```
for ip in $(seq 2 50); do fping 10.0.5.$ip -t 100 | grep alive | grep -E "10.0.5.[0-9]|10.0.5.[0-9][0-9]" -o; done > sweep2.txt
```
![image](https://github.com/tkdkel/SEC-335-01/assets/71239751/b6f62857-502e-45ba-9ea1-952e1437e5b5)  

### NMAP
You can use [this](https://nmap.org/book/man-host-discovery.html) as a reference for NMAP host discovery.
1. Use nmap's -sn switch to scan 10.0.5.21: `nmap -sn 10.0.5.21`
2. Look under the ICMP filter on Wireshark and the nmap scan should show up. 

3. Do the same as you did with fping and ping, but do it with nmap:
```
for ip in $(seq 2 50); do sudo nmap -sn -vv -n 10.0.5.$ip | grep -E "10.0.5.[0-9]|10.0.5.[0-9][0-9]" -o; done > sweep3.txt
```
![image](https://github.com/tkdkel/SEC-335-01/assets/71239751/344ba281-b7a7-44bd-94e3-78a63f708891)  

### Reflection
* I struggled a lot with getting the one-liners to work to begin with
* I tried to run a bash script instead and it confused me more, so I went back to one-liners. I don't really like bash scripts
* Once I got the first line of code down, I was generally fine
* Adding `-vv` and `-n` scanned everything twice when using NMAP