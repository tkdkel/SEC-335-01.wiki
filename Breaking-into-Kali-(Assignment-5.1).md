# Breaking into Kali

This assignment showed how to enter single-user mode so you can change the root password if you forget it. To start, I had to logout of Kali and reboot the system. As you reboot, hit space. This window will show up:

![image](https://github.com/tkdkel/SEC-335-01/assets/71239751/04d58411-8eee-4046-a4d9-2685487c859c)

1. Select the first option "Kali GNU/Linux"
2. Add `single init /bin/bash` at the end of the Linux line like the picture below:

![image](https://github.com/tkdkel/SEC-335-01/assets/71239751/d6813430-4ac4-4852-87e1-73f7a846e33e)

3. Press CTRL+x to enter a root prompt
4. Set the new password:
```
mount -rw -o remount /
passwd
```

![image](https://github.com/tkdkel/SEC-335-01/assets/71239751/f78c3eb5-a51c-4ef5-bf10-342451171dab)

5. Unmount:
```
sync
umount \
```
