# Port Scanning 1
This lab covered port scanning when we don't necessarily have all of the tools we're used to having. 
1. Open up wireshark on wg0 with a display filter on tcp port 80
2. Execute this echo: `bash -c "echo >/dev/tcp/10.0.5.21/80"`
3. Look at Wireshark to see the TCP handshake

### Single Host Single Port with Bash
You can extend the above by creating a list of targets, creating a list of popular TCP ports, and creating a bash script to scan the ports.