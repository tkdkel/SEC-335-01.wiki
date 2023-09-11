# Port Scanning 2
### Setting up Windows
1. Change the password for champuser
2. Get the IP address with `ipconfig`
3. Ping from Kali to Windows, which won't work.
4. Ping from Windows to Kali, which will work. 
5. Run Wireshark on eth0 using a capture filter for your Windows host IP address

![image](https://github.com/tkdkel/SEC-335-01/assets/71239751/6caf5370-e735-4b76-9f7c-dc7de5d732d4)

Filtered does not necessarily mean open.  It could be open but "filtered" by a firewall.  In the example, Nmap actually doesn't know. TCP/9999 is not active on our windows 10 host at all.  In fact, the only reason the host is reported up at all is that layer 2 connectivity is allowed in the form of ARP.  We can do ARP because there is no layer 3 device separating kali and windows.

### Remote Desktop
1. Enable Remote Desktop in Windows by opening Settings then going to System
2. Test to see if Remote Desktop is working: `sudo nmap 10.0.17.98 -p3389`
3. On your Kali machine, update your install packages: `sudo apt-get update`
4. Install Remmina: `sudo apt-get -y install remmina`
5. Open the application and add the connection by entering the username, password, and server (IP of Windows machine)

![image](https://github.com/tkdkel/SEC-335-01/assets/71239751/8d3f7630-c714-4a8b-b3d0-deac038e35fe)

### Version Detection
Nmap can go the extra mile and attempt to get specific version information on a system. You can try a couple of techniques against the RDP port.
1. Run the previous Nmap command, but add on -sV: `sudo nmap -sV 10.0.17.98 -p 3398`

![image](https://github.com/tkdkel/SEC-335-01/assets/71239751/28a9bc91-1dd5-43fd-ad3a-342b16213c89)

2. Replace -sV with -A to attempt to derive more information on the host and exposed service
> Note: OS detection isn't very accurate
3. Run another nmap scan against Windows only against tcp ports 1-6000: `sudo nmap 10.0.17.98 -p 1-6000`
4. In Network and Sharing Center, turn on network discovery and file and printer sharing
5. Rescan the ports from step 3
6. Run a scan on only the ports from the previous scan: `sudo nmap -A 10.0.17.98 -p 135,139,445,3389`
7. Increase the output by running OS Detection, Version Detection, Script Scanning and traceroute against the exposed ports from your previous scan: `sudo nmap -A -O -sV 10.0.17.98 --traceroute -p 135,139,445,3389

![image](https://github.com/tkdkel/SEC-335-01/assets/71239751/4e31bca4-ceb0-4c69-b9e8-e410786d7d86)

# Reflection
The lab didn't give me any issues. The only part that I got slightly stuck on was setting up Remmina, but it wasn't too hard for me to get through. 