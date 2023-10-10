# Password Cracking
### Cracking Linux Passwords with JtR and Hashcat
We've exhausted our password guessing tricks and now we need to see what we can do to derive passwords from hashes that we have recovered from an exploited system. There are several tools we can use.
1. Install seclists: `sudo apt install seclists`

Peregrin has a bit more privilege on bios.shire.local than the other users. Leverage that account to become root on 10.0.5.21. Once you do this, you can dump entries from files to the terminal.
1. SSH into the user: `ssh -l peregrin.took 10.0.5.21`
2. Elevate to sudo: `sudo -i`
3. Dump the last 3 entries in /etc/passwd and /etc/shadow:
```
tail -n 3 /etc/passwd
tail -n 3 /etc/shadow
```

Looking at this shows that the hashing being used is [salt hashing](https://auth0.com/blog/adding-salt-to-hashing-a-better-way-to-store-passwords/). The $6 in galadriel's entry indicates a SHA-512 hash. You can unshadow /etc/passwd and /etc/shadow using the unshadow utility.
1. Copy the contents of both files into text files in champuser
2. Unshadow the files: `unshadow passwd.txt shadow.txt > unshadow.txt`
> NOTE: Unshadow prints the output to the terminal. You need to use > to put the output into a file
3. Use JtR to crack the passwords: `john --wordlist=/usr/share/wordlists/rockyou.txt unshadow.txt`
> NOTE: Rockyou.txt needs to be unzipped using `gzip -d /usr/share/wordlists/rockyou.txt.gz`




