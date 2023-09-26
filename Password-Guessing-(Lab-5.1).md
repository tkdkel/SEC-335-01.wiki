# Password Guessing
### Getting Started
Remember, that trick of using a specific DNS server (the one on shire), to lookup a hostname or reverse lookup an IP address?  The host we are interested in has the IP of 10.0.5.21.  You can use nslookup or another comment to determine the actual hostname of the system as provided by DNS, like in Activity 3.1.
1. Use nslookup to get the hostname of the system via DNS: `nslookup 10.0.5.21 10.0.5.22`  

This command shows the hostname of bios.shire.org.

![image](https://github.com/tkdkel/SEC-335-01/assets/71239751/de2c2e4e-013a-4abe-91da-41310628ef13)

### Hacking the Shire Staff
Password-guessing tools use wordlists/dictionaries to test combinations of usernames and passwords. Many files are available to download but crawling websites is a useful way to gather words/usernames that may be uniquely associated with a particular organization. The Custom Wordlist Generator (cewl) included in Kali, crawls websites and creates a custom wordlist.
1. Use cewl to create a custom wordlist for the shire bio pages of Frodo, Pippin, Bilbo and Samwise from http://10.0.5.21/bios: `sudo cewl -d 1 http://10.0.5.21/bios/name | egrep '^[A-Z]' >> name.txt`
> Note: Passwords will only contain proper nouns so you can use `egrep` to specifically filter for words that start with a capital letter

After getting the text files, I cut down the list by eliminating words that wouldn't be a password (and, from, the, etc.). From the remaining words, I chose 5 per user that would be more likely to be a password based on the character's biography. After this, I used rsmangler to create "mangled" words from the lists I made. The requirements were:
* Password sizes will range from 9-12 characters (use min/max)
* Ideally, you should have a list under 1,500 entries
* The linux "wc" command (aka word count) can show you how many lines are in a file

1. Mangle the words in the text file: `rsmangler --file name-small.txt -m 9 -x 12 --output name-mangled.txt`
2. `nano` the new mangled text file and add a line after the final word

### Password Guessing
Using what you learned during the reconnaissance modules, run a scan to determine any listening tcp services to include the service versions. The target is 10.0.5.21. I started by running an nmap scan on the top 100 ports like I did in activity 4.1.
1. Run an nmap scan on the top 100 ports: `sudo nmap -A --top-ports 100 10.0.5.21`

![image](https://github.com/tkdkel/SEC-335-01/assets/71239751/d03af07d-f131-4d4d-9c01-2b36c3ba0ec5)

This showed that the server is running on TCP port 22 with OpenSSH 8.0. Next, I used the `dirb` command, which is a Web Content Scanner. It looks for existing (and/or hidden) Web Objects. It basically works by launching a dictionary based attack against a web server and analyzing the responses (Kali Linux Tools).
1. Install dirb: `sudo apt install dirb`
2. Run dirb against the server with recursion turned off: `sudo dirb http://10.0.5.21/ -r`

![image](https://github.com/tkdkel/SEC-335-01/assets/71239751/ff70438c-6688-414f-a9ec-aa98d82b1bb1)

This shows the directories, one of which is the admin directory. If you visit the site (http://10.0.5.21/admin), it will prompt you for a username and password. This is where we can use hydra. 

### Cracking the Password
The usernames for our http password protected case will be just the first names for our characters. Such as samwise, pippen, bilbo and frodo. Start with one of the group member's output lists from rsmangler to try and guess passwords on the target server.  
> Note: Hydra will give you a false positive if you fail to terminate the protected directory with a /  Make sure to test positives with a browser navigating to the the actual site.

1. Run hydra against the server using the list of passwords: `sudo hydra -l name -P name-mangled.txt -s 80 -f http-post://10.0.5.21/admin/`
2. Go to http://10.0.5.21/admin and log in using the user and passwords you got

![image](https://github.com/tkdkel/SEC-335-01/assets/71239751/1c00f559-830d-4a24-846d-34eee9cc82ec)

### Brute Forcing System Accounts
Brute-forcing web logins can be much faster than some other services.  SSH, for example, will often tear-down sessions after 3 failed logins which can slow down password guessing attacks. The target server also has SSH login accounts for the same staff members though their names are formatted first.lastname. You can run hydra with SSH to get the logins.
> Note: Pippin is a nickname, not a first name, so it wouldn't be used

1. Use Hydra to try to get the SSH passwords: `sudo hydra -l first.last -P first-mangled.txt 10.0.5.21 -t 4 ssh`

This will take a while to run, so go get some coffee or something in the mean time.
> Note: I had to redo a lot of my short lists and re-mangle them since mine weren't correct. 

![image](https://github.com/tkdkel/SEC-335-01/assets/71239751/b6bea116-1a3c-4e3d-99f8-fa5c99758cf0)
