# DNS Enumeration
All of my code for this assignment can be found in my [Week3](https://github.com/tkdkel/SEC-335-01/tree/main/Week3) folder in this repository.
### Enumeration Using Bash
DNS can be a treasure trove of information for penetration testers.  Hostnames, naming conventions, hierarchical namespaces and of course, IP resolution can focus your attack efforts.  A misconfigured DNS server can also provide a great deal of information. The first part of the activity requires us to use the original port scanning script (portscanner.sh).

> Note: Make sure you create a Week 3 folder

1. Copy the code from portscanner.sh into a new file called portscanner2.sh
2. Revise your code to repeat the scan against 10.0.5.0/24, targeting the TCP port associated with DNS. Pass a network prefix like (10.0.5) and a port (53) and scan from .1 through .254 on the network for DNS. My code can be found in my Week3 folder, but is also pasted below:
```bash
#! /bin/bash

network=$1
port=$2

echo "host,port"
for host in $(seq 1 254); do
  target_host="$network.$host"
  timeout 0.1 bash -c "echo >/dev/tcp/$target_host/$port" 2>/dev/null &&
    echo "$(date '+%Y-%m-%d %H:%M:%S') - $target_host,$port"
done
```
3. Run your code on 10.0.5 on port 53 using: `sudo bash portscanner2.sh 10.0.5 53`

![image](https://github.com/tkdkel/SEC-335-01/assets/71239751/95278124-8406-4218-af6a-4e547a3dab15)

### Organizing Source Code
To make your GitHub Repository look better, the source code needs to be organized. 
1. Put the output of your port scanning script into a .txt: `bash portscanner2.sh 10.0.5 53 > dnsservers.txt`
   > Note: You have to be in root for this command to work (`sudo -i`).
After you're in root, go to your Week 3 directory with `cd ..` then `cd /home/champuser/SEC-335-01/Week3`

2. Use `git status` to check your connection to GitHub
3. To add and commit files use: `git add .` then `git commit -m "Week 3 DNS enumeration"`
4. Push to GitHub using `git push`
This should make your code show up on your GitHub page.

### DNS Reverse Lookup
You can ignore 10.0.5.2 (the firewall if it shows up in your scan) and settle in on the one other DNS server (10.0.5.22) that you've found. To reverse lookup, we can force nslookup to use a specific dns server to lookup a host.
1. Use a reverse lookup on the DNS server: `nslookup 10.0.5.21 10.0.5.22`
2. Write a script called dns-resolver.sh that takes a network prefix and a specific dns server in which to perform a lookup. My code can be found below and in my Week3 folder:
```
#!/bin/bash

network_prefix=$1
dns_server=$2

# Ensure both arguments are provided
if [ -z "$network_prefix" ] || [ -z "$dns_server" ]; then
    echo "Usage: $0 [network_prefix] [dns_server]"
    exit 1
fi

# Perform nslookup with a loop through .2 - .254
for i in $(seq 2 254); do
    host="$network_prefix.$i"
    result=$(nslookup $host $dns_server 2>&1)
    
    # Ignore results that contain "can't find"
    if ! echo "$result" | grep -q "can't find"; then
        echo "$result"
    fi
done
```
3. Make it an executable: `sudo chmod +x dns-resolver.sh`
4. Run the script on the network: `./dns-resolver.sh 10.0.5 10.0.5.22`

### Using NMAP
You can use NMAP to find your DNS servers. You can use the following options:
* `-Pn` to skip host discovery
* `sort -u > filename.txt` to send a grepable output to a text file
* `-p53` to scan for a single tcp port (port 53)
* `grep /"open"/` to only report open ports

1. Use the options above to run nmap and send the output to dns-servers2.txt: `sudo nmap -Pn -oG - -p53 10.0.5.0/24 | grep "/open/" | awk '{print $2}' | sort -u > dns-servers2.txt`
2. Use cat on the file to make sure it worked. Your output should look like the screenshot below.

![image](https://github.com/tkdkel/SEC-335-01/assets/71239751/671bd498-dff1-42ef-ad5c-8516f671a130)

### Reverse Lookup with NMAP
Instead of using `nslookup`, nmap can also be used to perform a reverse lookup. You can use the -sL option to do this. 
1. Perform a reverse lookup using nmap: `nmap -sL 10.0.5.0/24 --dns-servers 10.0.5.22 | grep 'Nmap scan report for' | awk '{if ($6) {print $6 " (" $5 ")"} }'`

![image](https://github.com/tkdkel/SEC-335-01/assets/71239751/a419b1c0-1710-4f6d-a094-44c9f5080619)

### Zone Transfer 
Refer to [this](https://digi.ninja/projects/zonetransferme.php) site for this part of the activity. This security researcher has kindly set up a weak DNS server that allows zone transfer. Using this, you can see what a zone transfer looks like.
1. Simulate a zone transfer: `dig @8.8.8.8 +short NS zonetransfer.me`
> Note: Make sure you're in sudo **before** running the `dig` command.
2. Attempt the zone transfer using the output from the previous command: 
```
dig axfr @nsztm2.digi.ninja zonetransfer.me > zt.txt
dig axfr @nsztm1.digi.ninja zonetransfer.me >> zt.txt
```
3. Parse zt.txt: `cat zt.txt | grep -E "([0-9]{1,3}\.){3}[0-9]{1,3}" | awk '{print $1 "," $5}' | grep -v ";"`

![image](https://github.com/tkdkel/SEC-335-01/assets/71239751/d96d7315-acb4-4508-bb86-29c77c812b5c)

# Reflection
### Issues
I struggled a lot with this activity for some reason. I had to have Mark sit down and walk me through a lot of the one-liners and scripts to get me to understand their format and what each option does. I kept making errors due to my poor reading comprehension, which kept messing up my code.
* I forgot to make a Week3 folder at first, so I had to go back, make a folder, then move everything and push it to GitHub
* I mixed up all of the different brackets ((), {}, []) multiple times throughout the activity. 
* I had a lot of issues trying to run the `dig` commands without being in sudo first. Even if I added sudo to the beginning of the command, it wouldn't work. I had to be in `sudo su`
* Powershell scripting made me want to cry :)

### What I learned
I learned:
* How to make a bash script that scans ports
* Various nmap options to help with parsing and scanning
* How to make a script to perform DNS lookups
* What zone transfer is and how to use it in a basic manner