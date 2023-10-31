# Linux Permission Vulnerabilities
### suid Programs
First, we made a 'C' program that prints out the "effective user name" of the running process as opposed to the user who invoked that process. So if bob runs this program, bob would be printed out.  If it is run as sudo, root would be printed out.  If the suid bit is set, the owner of the file will be the effective user.  So if root owns the file and bob runs it, the effective user will be root.
This is the code, which is stored under the name `effective_user.c`:
```
# include <stdlib.h>
# include <pwd.h>
# include <stdio.h>
# include <unistd.h>

/*
SEC-335 Illustrate SUID Programs
* Based on: https://stackoverflow.com/questions/8953424/how-to-get-the-username-in-c-c-in-linux
* Make sure to run the following:
* sudo chown root:root nameofprogram
* sudo chmod u+s nameofprogram
*/
 
int main(int argc, char *argv[])
{
  struct passwd *pw;
  uid t uid;
 
  uid = geteuid ();
  pw = getpwuid (uid);
  if (pw)
    {
      puts (pw->pw_name);
      exit (EXIT_SUCCESS);
    }
  else
  {
    puts ("Error");
    exit (EXIT_FAILURE);
  }
}
```

We can use this file as both a normal and sudo user.
1. Make the file an executable: `gcc effective_user.c -o effective_user`
> NOTE: You need sudo for this command
2. Run the file as champuser: `./effective_user`
3. Run the file as sudo: `sudo ./effective_user`
4. Find the octal (numeric) permissions of the effective_user program: `ls -l effective_user`
5. Repeat on the passwd program: 
```
ls -l /usr/bin/passwd
stat /usr/bin/passwd
```

![image](https://github.com/tkdkel/SEC-335-01/assets/71239751/979865d1-2253-4e8e-b8f1-0769050718be)

> The octal code is not intuitive.  The /usr/bin/passwd program has the suid bit set which means that the program runs with the owner's permissions (root).  This makes sense because when a normal user changes their password the /etc/passwd and /etc/shadow files must be changed.  Note the leading 4 in the octal code.  This indicates a suid executable (the 'x' is implied).

Now we need to figure out how to change the ownership of the c program executable such that the file is owned by user: root and group: root. Once we've done that, add the suid bit to the program and execute the program as a normal user.

1. Change ownership of the program: 
```
sudo chown root:root effective_user
sudo chmod u+s effective_user
```

![image](https://github.com/tkdkel/SEC-335-01/assets/71239751/d344f1c8-c056-4572-bffa-c27c382a3502)

Hit the internet and find a means to search for suid programs across the Kali system. Do so as a normal user, as this is a privilege escalation technique we might use. We will need to deal with permissions errors by piping those to /dev/null. There is also a suid program that has been hidden on rocky (10.0.17.200), which we need to hunt down.

1. Find suid programs: `find / -perm -4000 2>/dev/null`
2. SSH into rocky: `ssh first.last@10.0.17.200`
3. Find the suid programs starting with "b": `find / -perm -4000 2>/dev/null | grep -P '/(?!.*/)b.*'`

![image](https://github.com/tkdkel/SEC-335-01/assets/71239751/c8fb5ea3-f225-4dd8-a3f8-cdf02537ae38)

### rwx Errors
Consider the following screenshot:

![image](https://github.com/tkdkel/SEC-335-01/assets/71239751/72917bc6-ec86-4b4f-8c51-3b0720403b0d)  

This user created a file under /etc/ that is world-writable. Were this file to be of any security relevance, this could be a problem. We are going to create such a file and figure out how to find it. 
1. Create a test file in /etc: `sudo nano /etc/test.txt`
2. Make it a word-writable file: `sudo chmod o+w /etc/test.txt`
3. Find it: `find /etc -writable -type f 2>/dev/null | grep -v "/proc/"`

![image](https://github.com/tkdkel/SEC-335-01/assets/71239751/c4af55fd-a373-4e52-8535-3b9f0eb3340d)

A world-writable file has been hidden on rocky, which we also need to hunt down. It will start with an 's'.
1. SSH into rocky again: `ssh first.last@10.0.17.200`
> NOTE: The following command is longer than it needs to be, but it works
2. Search for the file: `find / -perm -o+w 2>/dev/null | egrep -v "/proc/" | egrep -v "/sys/" | grep -P '/(?!.*/)s.*'`
> NOTE: Make sure to get rid of results from `/proc/` and `/sys/` since they give a lot of false positives. This is what `egrep -v` is for
3. There is a writable file called "Solitaire". Cat it: `cat /usr/share/games/solitaire`

![image](https://github.com/tkdkel/SEC-335-01/assets/71239751/edc43f1a-8715-4aa0-884f-e662a149baf5)

![image](https://github.com/tkdkel/SEC-335-01/assets/71239751/9dd79297-e85c-4e46-844d-9a6e22d3aab6)
