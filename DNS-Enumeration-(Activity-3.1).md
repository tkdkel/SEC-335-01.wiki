# DNS Enumeration
### Enumeration Using Bash
DNS can be a treasure trove of information for penetration testers.  Hostnames, naming conventions, hierarchical namespaces and of course, IP resolution can focus your attack efforts.  A misconfigured DNS server can also provide a great deal of information. The first part of the activity requires us to use the original port scanning script (portscanner.sh).

> Note: Make sure you create a Week 3 folder

1. Copy the code from portscanner.sh into a new file called portscanner2.sh
2. Revise your code to repeat the scan against 10.0.5.0/24, targeting the TCP port associated with DNS. Pass a network prefix like (10.0.5) and a port (53) and scan from .1 through .254 on the network for DNS. My code can be found here, but is also pasted below:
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