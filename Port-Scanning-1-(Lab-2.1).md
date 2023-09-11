# Port Scanning 1
This lab covered port scanning when we don't necessarily have all of the tools we're used to having. All of the files for this lab can be found in the [Week 2](https://github.com/tkdkel/SEC-335-01/tree/main/Week2) folder of this repository.

### Using /dev/tcp/ip/port
1. Open up wireshark on wg0 with a display filter on tcp port 80
2. Execute this echo: `bash -c "echo >/dev/tcp/10.0.5.21/80"`
3. Look at Wireshark to see the TCP handshake  

![image](https://github.com/tkdkel/SEC-335-01/assets/71239751/f660b1cf-8096-44d9-80c1-7eac79554d90)

### Single Host Single Port with Bash
You can extend the above by creating a list of targets, creating a list of popular TCP ports, and creating a bash script to scan the ports.
1. Create a list of targets. Mine can be found [here](https://github.com/tkdkel/SEC-335-01/blob/main/Week2/targets.txt), but it's also given below:
```
10.0.5.19
10.0.5.20
10.0.5.22
```
2. Create a list of commonly used ports. Mine can be found [here](https://github.com/tkdkel/SEC-335-01/blob/main/Week2/tcpports.txt), but can also be seen below:
```
80
22
443
```
> Note: I had to go back and add more targets and ports later because I wasn't getting a large enough output
3. Create a bash script that scans the IPs and ports. I took the base script provided in class and added an output to give the date and time of the scans. My script (portscanner.sh) can be found [here](https://github.com/tkdkel/SEC-335-01/blob/main/Week2/portscanner.sh), but can also be seen below:
```bash
#! /bin/bash

hostfile=$1
portfile=$2
echo "host,port"
for host in $(cat $hostfile); do
  for port in $(cat $portfile); do
    timeout .1 bash -c "echo >/dev/tcp/$host/$port" 2>/dev/null &&
      echo "$(date '+%Y-%m-%d %H:%M:%S') - $host,$port"
  done
done
```
4. Run your script with the following command: `sudo bash portscanner.sh targets.txt tcpports.txt`

![image](https://github.com/tkdkel/SEC-335-01/assets/71239751/af7b8c46-c871-4939-874b-7aab4d65cf0a)

### NMAP
A default NMAP scan can also be used to scan ports.
1. Begin a new wireshark session on wg0. You can filter the IP address to the one you are going to be establishing communication with (ip.addr==10.0.5.31)
2. Run a default scan against the IP above: `sudo nmap 10.0.5.31`
The default nmap scan begins by an ICMP echo request, a SYN to 80 and 443 and an ICMP timestamp request.  It then SYN scans 1000 popular ports. You can use the same command on other open ports to get a similar output.

![image](https://github.com/tkdkel/SEC-335-01/assets/71239751/eb077589-8d72-42f3-aebd-be826577810c)

### NMAP Single Port
1. Start a new Wireshark capture and set it to filter for port 3389 (tcp.port==3389)
2. Use NMAP to scan that specific port: `sudo nmap 10.0.5.31 -p 3389`
3. Start a new capture on Wireshark and run the same command **without** sudo
> Note: You do have to restart the Wireshark capture or keep it running from the first command. I forgot to do that at first  

There should be a noticeable difference between the scans run with and without sudo, including the number of results that show up in Wireshark and the IPs that are communicating.  

_With sudo:_  
![image](https://github.com/tkdkel/SEC-335-01/assets/71239751/c684c0ff-1193-497a-9ee5-59c2969f54c9)

_Without sudo:_  
![image](https://github.com/tkdkel/SEC-335-01/assets/71239751/94eb3676-ae85-4ad6-9ce2-a5b6d9b8ca6d)

### Limiting NMAP's Host Discovery
You can limit NMAP's host discovery by using certain arguments in the command.
1. Restart the Wireshark capture, but keep the filter
2. Add the -Pn flag to your previous command: `sudo nmap -Pn 10.0.5.31 -p 3389`

You should have a total of 3 packets and evidence of a simple SYN scan.

![image](https://github.com/tkdkel/SEC-335-01/assets/71239751/96eab95f-7ea5-4475-a5db-79c93d69ccb8)

