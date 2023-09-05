# Active Recon/Scanning
### Scanning Goals
* Looking for specific systems and apps to target
* Finding live hosts
  * ICMP and TCP/UDP network scans
* Finding open ports on live hosts
  * TCP/UDP port scans
* Gather info about firewalls and IDs/IPs
  * Examining results and output from scanning tools

### Finding Live Hosts
* ICMP - Internet Control Messaging Protocol
  * Layer 4 - carried over IP at layer 3
  * Health and maintenance protocol
  * Not intended to carry user data, just system messages

### Ping Sweep
* Scanning method using ICMP to look for live hosts across entire networks
* Pros:
  * Simple and can be effective first pass to enumerate live hosts
* Cons:
  * Noisy and can be obvious to system defenders
  * Many network security devices block ICMP
  * Not all systems respond to an echo request

### TCP/UDP Scanning
* If ICMP is blocked you can use these
* Pros:
  * Can be more reliable and may be less noisy if targeting specific well-known TCP/UDP ports
* Cons:
  * Can be slow, especially if you are testing a lot of TCP/UDP ports
* NMAP is most widely used tool

### NMAP
* Can potentially determine:
  * Computers that are active on target network
  * Listening ports
  * What service is running on  ports
  * OS
  * User credentials
* Scanning Options: What type of scan (TCP,
ICMP, UDP, and other options)
* Timing: How aggressive should the scan be –
bandwidth, IPS all factors
* Targets: IP, Network, or list of target with the –
iL switch
* Output Options: Formatting of results
![image](https://github.com/tkdkel/SEC-335-01/assets/71239751/c1cbc9b7-a0ed-4584-868b-22d34a3a29c2)

### NMAP Default Scans
* Nmap does discovery with
  * An ICMP echo request,
  * A TCP SYN packet to port 443,
  * A TCP ACK packet to port 80,
  * An ICMP timestamp request.
* Then performs a 1,000 port scan
  * NMAP has an option to do host discovery without a full port scan
* `-sn` will only send pings and a few tcp packets to try and determine if a host is
available
* `-sS` Syn Scan
* `-T3` Normal timing
* Standard output (to monitor)
* Simple port mapping to a list of services
  * nmap-services

### SYN Scan
* `-sS` SYN Scan
* Default scan option used when no scan option is defined
* Can be intentionally initiated when the -sS option is set
* This scan initiates a TCP connection with the target but never completes the three-way handshake
* AKA SYN Scan: It sends a SYN but does not send the final ACK

### TCP Connect
* `–sT` TCP Connect Scan
* The TCP connect scan can often be used to gather more information about the target than the stealth scan as a full TCP connection is made with the targeted host.
* Completes the 3-way handshake

### UDP Scan
* `–sU` UDP Scan (You need to be root)
* Unlike scanning TCP ports, UDP scans expect to receive replies back from systems that have the tested ports closed
* If the packet sent elicits a response from the target, then the port being probed is open
* If no response is received, then the port could be open or could be filtered by a device like a firewall
* Closed UDP ports can be identified by an ICMP response with a type 3 and code 3 response (port unreachable)
* Ports that are confirmed to be filtered will have an ICMP response
of type 3 with codes of 1, 2, 9, 10, or 13, indicating various unreachable errors

### Flag Scans
* Simple network security devices may block SYN packets
* NMAP ACK, FIN and XMAS scans are methods that set different flags in the TCP header to try and evade firewalls/IPSs
  * -sF FIN scan (sets the FIN flag)
  * -s A
* Based on the RFC implementation of TCP
  * Closed ports should respond with RST packets
  * Open ports won’t respond at all
  * Can help map firewall rules
![image](https://github.com/tkdkel/SEC-335-01/assets/71239751/7f311026-87c9-49d5-bffc-961cf938494f)
 ### Port Options
* Use the `–p` switch
* `-p` <port ranges> (Only scan specific ports)
  * Individual port numbers
  * Ranges separated by a hyphen (e.g. 1-1023).
  * -p- is a shortcut to scan 1 through 65535
  * Commas can separate ports and ranges
* When scanning a combination of protocols T: for TCP, U: for UDP, S: for SCTP, or P: for IP Protocol.
* The qualifier lasts until you specify another qualifier.
* For example, the argument -p U:53,111,137,T:21-25,80,139,8080 would scan UDP ports 53, 111,and 137, as well as the listed TCP ports.

### ARP Ping-Host Discovery
* On the local subnet– nmap will do “arp pings”
* ARP converts IP addresses to MAC addresses with layer 2 broadcasts
* E.g. “Who has 192.168.3.159”
  * “I do – and my MAC is 00:24:d7:18:ba:48”
* So if system responds – that IP is up.
* Only works on same subnet – ARP broadcast cannot cross router
* `--disable-arp-ping` if you don’t want this to happen

### Port Scan with Only NMAP
* For efficiency – it may be advisable to separate host discovery and port
scans
* To perform port scans without discovery
  * Use the –Pn (no ping – aka no host discovery) option
  * -sL (use the list of targets instead of discovery)



