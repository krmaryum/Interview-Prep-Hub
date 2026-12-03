# Linux Interview 01 — Flashcards (40)

**Prepared by:** Muhammad Khalid Khan · **Subject:** Linux · Beginner → Intermediate → Advanced · Checked 30 Nov 2026

> **Disclaimer:** This file is made with the help of AI, so it might have some errors or mistakes. Please check with the original interview recording.

Interactive version (flip cards + quiz): [Linux-Interview01-Bhaskar-Flashcards.html](Linux-Interview01-Bhaskar-Flashcards.html)


## Beginner

### 1. Who created the Linux kernel?

*Linux kernel kis ne banaya?*

Options: **A.** Dennis Ritchie · **B.** Linus Torvalds · **C.** Richard Stallman · **D.** Stephen Bourne

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** B. Linus Torvalds

**Answer:** Linus Torvalds (1991), as a computer science student.

*Jawab:* Linus Torvalds (1991), computer science ke student hote hue.

</details>

### 2. What does GNU stand for?

*GNU ka matlab kya hai?*

Options: **A.** GNU Native Userspace · **B.** GNU's Not Unix · **C.** General New Unix · **D.** Global Network Utility

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** B. GNU's Not Unix

**Answer:** GNU's Not Unix — a recursive acronym; project started by Richard Stallman in 1983.

*Jawab:* GNU's Not Unix — recursive acronym; Richard Stallman ne 1983 mein shuru kiya.

</details>

### 3. Role of the kernel?

*Kernel ka kaam?*

Options: **A.** A backup tool · **B.** A text editor · **C.** A web browser · **D.** Mediator between apps and hardware

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** D. Mediator between apps and hardware

**Answer:** Core of the OS — mediator between applications and hardware.

*Jawab:* OS ka core — applications aur hardware ke darmiyan mediator.

</details>

### 4. What is a shell?

*Shell kya hai?*

Options: **A.** A boot loader · **B.** A file system · **C.** Command interpreter / user interface · **D.** Part of the kernel

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** C. Command interpreter / user interface

**Answer:** A command-language interpreter — the user interface to the OS.

*Jawab:* Command-language interpreter — OS ka user interface.

</details>

### 5. Bash stands for…

*Bash ka matlab…*

Options: **A.** Basic Shell · **B.** Binary Access Shell · **C.** Born Again Script Host · **D.** Bourne-Again SHell

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** D. Bourne-Again SHell

**Answer:** Bourne-Again SHell (written by Brian Fox for GNU).

*Jawab:* Bourne-Again SHell (Brian Fox ne GNU ke liye likha).

</details>

### 6. File that lists available shells?

*Mojood shells ki list kis file mein?*

Options: **A.** /bin/sh · **B.** /etc/passwd · **C.** /etc/profile · **D.** /etc/shells

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** D. /etc/shells

**Answer:** /etc/shells (check default with echo $SHELL).

*Jawab:* /etc/shells (default `echo $SHELL` se).

</details>

### 7. Three basic components of Linux?

*Linux ke teen bunyadi components?*

Options: **A.** BIOS, GRUB, kernel · **B.** CPU, RAM, disk · **C.** Kernel, system libraries, system utilities · **D.** Shell, GUI, browser

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** C. Kernel, system libraries, system utilities

**Answer:** Kernel, system libraries, system utilities.

*Jawab:* Kernel, system libraries, system utilities.

</details>

### 8. Numeric values of r, w, x?

*r, w, x ki numeric values?*

Options: **A.** 1, 2, 4 · **B.** 2, 4, 1 · **C.** 4, 2, 1 · **D.** 7, 5, 1

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** C. 4, 2, 1

**Answer:** r = 4, w = 2, x = 1.

*Jawab:* r = 4, w = 2, x = 1.

</details>

### 9. Files whose names start with a dot are…

*Dot se shuru hone wali files…*

Options: **A.** Deleted files · **B.** Device files · **C.** Executable files · **D.** Hidden files

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** D. Hidden files

**Answer:** Hidden files (often config files); see them with ls -a.

*Jawab:* Hidden files (aksar config files); `ls -a` se nazar aati hain.

</details>

### 10. Maximum file name length on ext4?

*ext4 par file ke naam ki zyada se zyada lambai?*

Options: **A.** 1024 · **B.** 128 · **C.** 255 · **D.** 4096

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** C. 255

**Answer:** 255 bytes (path up to 4096).

*Jawab:* 255 bytes (path 4096 tak).

</details>

### 11. Prompt symbol for root?

*Root ka prompt nishan?*

Options: **A.** # · **B.** $ · **C.** % · **D.** &gt;

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** A. #

**Answer:** # (normal users get $).

*Jawab:* # (aam users ka $).

</details>


## Intermediate

### 12. How do you recognise a daemon in ps -ef?

*ps -ef mein daemon kaise pehchanein?*

Options: **A.** It runs as nobody · **B.** Its name starts with k · **C.** PID is 0 · **D.** TTY is ? and name ends in d

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** D. TTY is ? and name ends in d

**Answer:** TTY shows ? (no controlling terminal); name often ends in d.

*Jawab:* TTY mein ? (koi terminal nahi); naam aksar d par khatam.

</details>

### 13. Default boot loader on modern Linux?

*Naye Linux ka default boot loader?*

Options: **A.** BIOS · **B.** GRUB 2 · **C.** LILO · **D.** NTLDR

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** B. GRUB 2

**Answer:** GRUB 2 (GRand Unified Bootloader); LILO is obsolete.

*Jawab:* GRUB 2 (GRand Unified Bootloader); LILO purana.

</details>

### 14. Show memory in human-readable form?

*Memory asaan parhne wali shakal mein?*

Options: **A.** df -h · **B.** du -sh · **C.** free -h · **D.** mem -a

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** C. free -h

**Answer:** free -h (or free -m / free -g).

*Jawab:* free -h (ya free -m / free -g).

</details>

### 15. vmstat 2 6 means…

*vmstat 2 6 ka matlab…*

Options: **A.** 2 CPUs, 6 disks · **B.** Every 2 s, 6 times · **C.** Every 6 s, 2 times · **D.** Last 2 to 6 minutes

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** B. Every 2 s, 6 times

**Answer:** Report every 2 seconds, 6 times, then stop.

*Jawab:* Har 2 second report, 6 dafa, phir band.

</details>

### 16. Live CPU usage every second, 3 times?

*Har second live CPU usage, 3 dafa?*

Options: **A.** du -c 1 · **B.** free -c 3 · **C.** ls -cpu · **D.** sar -u 1 3

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** D. sar -u 1 3

**Answer:** sar -u 1 3 (needs the sysstat package).

*Jawab:* sar -u 1 3 (sysstat package chahiye).

</details>

### 17. Red Hat swap recommendation for 2–8 GB RAM?

*2–8 GB RAM ke liye Red Hat swap recommendation?*

Options: **A.** Equal to RAM · **B.** Exactly 16 GB · **C.** No swap · **D.** Twice the RAM

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** A. Equal to RAM

**Answer:** Equal to the amount of RAM (2× is only for ≤2 GB).

*Jawab:* RAM ke barabar (2× sirf ≤2 GB ke liye).

</details>

### 18. Name of the first partition on the first SATA/SCSI disk?

*Pehli SATA/SCSI disk ki pehli partition ka naam?*

Options: **A.** /dev/disk1 · **B.** /dev/hda0 · **C.** /dev/sda1 · **D.** C:\

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** C. /dev/sda1

**Answer:** /dev/sda1 (old IDE: /dev/hda1).

*Jawab:* /dev/sda1 (purani IDE: /dev/hda1).

</details>

### 19. Linux name for COM1 (first serial port)?

*COM1 (pehle serial port) ka Linux naam?*

Options: **A.** /dev/com1 · **B.** /dev/fd0 · **C.** /dev/lp0 · **D.** /dev/ttyS0

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** D. /dev/ttyS0

**Answer:** /dev/ttyS0 (printer port: /dev/lp0).

*Jawab:* /dev/ttyS0 (printer port: /dev/lp0).

</details>

### 20. chmod 700 gives…

*chmod 700 kya deta hai?*

Options: **A.** Everyone rwx · **B.** Group rwx only · **C.** Owner read only · **D.** Owner rwx, group & others none

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** D. Owner rwx, group & others none

**Answer:** rwx for owner, nothing for group and others.

*Jawab:* Owner ko rwx, group aur others ko kuch nahi.

</details>

### 21. chmod modes — which is correct?

*chmod modes — kaun sa sahi hai?*

Options: **A.** Both use letters · **B.** Both use numbers · **C.** Symbolic letters, absolute numbers · **D.** Symbolic numbers, absolute letters

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** C. Symbolic letters, absolute numbers

**Answer:** Symbolic = letters (u+x); absolute = numbers (755).

*Jawab:* Symbolic = huroof (u+x); absolute = numbers (755).

</details>

### 22. Which link can point to a directory and cross file systems?

*Kaun sa link directory ki taraf aur file systems ke paar ja sakta hai?*

Options: **A.** Both · **B.** Hard link (ln) · **C.** Neither · **D.** Soft link (ln -s)

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** D. Soft link (ln -s)

**Answer:** Symbolic (soft) link — ln -s.

*Jawab:* Symbolic (soft) link — ln -s.

</details>

### 23. A hard link shares what with the original file?

*Hard link original file ke saath kya share karta hai?*

Options: **A.** Nothing · **B.** Only permissions · **C.** Only the name · **D.** The same inode

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** D. The same inode

**Answer:** The same inode (and data).

*Jawab:* Wahi inode (aur data).

</details>

### 24. Append output to a file without overwriting?

*File ko overwrite kiye baghair output jorna?*

Options: **A.** &gt; · **B.** &gt;&gt; · **C.** &lt; · **D.** |

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** B. &gt;&gt;

**Answer:** &gt;&gt; (&gt; overwrites).

*Jawab:* &gt;&gt; (&gt; overwrite karta hai).

</details>

### 25. Passing one command's output as another's input is…

*Ek command ka output doosri ka input banana…*

Options: **A.** A pipe (|) · **B.** A soft link · **C.** Command chaining (;) · **D.** Redirection (&gt;)

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** A. A pipe (|)

**Answer:** A pipe (|) — redirection is for files.

*Jawab:* Pipe (|) — redirection files ke liye hai.

</details>

### 26. grep option to show line numbers?

*Line numbers dikhane ka grep option?*

Options: **A.** -c · **B.** -l · **C.** -n · **D.** -v

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** C. -n

**Answer:** -n (-c counts, -i ignores case).

*Jawab:* -n (-c ginti, -i case ignore).

</details>

### 27. Force-kill a process with PID 1234?

*PID 1234 wale process ko zabardasti band?*

Options: **A.** kill -9 1234 · **B.** kill 0 · **C.** nice 1234 · **D.** stop 1234

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** A. kill -9 1234

**Answer:** kill -9 1234 (SIGKILL).

*Jawab:* kill -9 1234 (SIGKILL).

</details>

### 28. Run the next command only if the previous one succeeded?

*Agli command sirf tab chale jab pichli kamyab ho?*

Options: **A.** && · **B.** ; · **C.** | · **D.** ||

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** A. &&

**Answer:** && (; always runs, || runs on failure).

*Jawab:* && (; hamesha, || fail hone par).

</details>

### 29. Process state Z in ps aux means…

*ps aux mein state Z ka matlab…*

Options: **A.** Running · **B.** Sleeping · **C.** Stopped · **D.** Zombie

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** D. Zombie

**Answer:** Zombie (defunct) — finished, not yet reaped by parent.

*Jawab:* Zombie (defunct) — khatam, parent ne abhi nahi uthaya.

</details>

### 30. Total size of /boot?

*/boot ka kul size?*

Options: **A.** df -i /boot · **B.** du -sh /boot · **C.** free /boot · **D.** ls -s /boot

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** B. du -sh /boot

**Answer:** du -sh /boot (du = disk usage).

*Jawab:* du -sh /boot (du = disk usage).

</details>

### 31. What does an inode NOT store?

*Inode mein kya NAHI hota?*

Options: **A.** File name · **B.** File size · **C.** Owner · **D.** Permissions

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** A. File name

**Answer:** The file name (names are in directory entries).

*Jawab:* File ka naam (naam directory entries mein).

</details>


## Advanced

### 32. Correct order to shrink an ext4 LV?

*ext4 LV shrink karne ki sahi tarteeb?*

Options: **A.** lvreduce, resize2fs, e2fsck, mount · **B.** mount, lvreduce, umount · **C.** resize2fs while mounted only · **D.** umount, e2fsck, resize2fs, lvreduce, mount

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** D. umount, e2fsck, resize2fs, lvreduce, mount

**Answer:** umount → e2fsck -f → resize2fs → lvreduce → mount.

*Jawab:* umount → e2fsck -f → resize2fs → lvreduce → mount.

</details>

### 33. Can an XFS file system be shrunk?

*Kya XFS file system shrink ho sakta hai?*

Options: **A.** No, only grown · **B.** Only with lvreduce · **C.** Yes, online · **D.** Yes, with resize2fs

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** A. No, only grown

**Answer:** No — only grown (xfs_growfs); back up, recreate, restore.

*Jawab:* Nahi — sirf barhaya ja sakta hai (xfs_growfs); backup, dobara bana kar restore.

</details>

### 34. What does nohup do?

*nohup kya karta hai?*

Options: **A.** Keeps it running after logout · **B.** Kills it at logout · **C.** Raises its priority · **D.** Starts it at boot

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** A. Keeps it running after logout

**Answer:** Makes the process ignore SIGHUP so it keeps running after logout (add & for background).

*Jawab:* Process SIGHUP nazarandaz kare taa ke logout ke baad bhi chale (background ke liye &).

</details>

### 35. Daemon that records system events to /var/log?

*System events /var/log mein likhne wala daemon?*

Options: **A.** crond · **B.** kthreadd · **C.** rsyslogd · **D.** sshd

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** C. rsyslogd

**Answer:** rsyslogd/syslogd (plus systemd-journald → journalctl).

*Jawab:* rsyslogd/syslogd (saath systemd-journald → journalctl).

</details>

### 36. Nice value range and highest priority?

*Nice value ki range aur sab se zyada priority?*

Options: **A.** 0 to 100, 100 highest · **B.** 1 to 10, 1 highest · **C.** −19 to 20, 20 highest · **D.** −20 to 19, −20 highest

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** D. −20 to 19, −20 highest

**Answer:** −20 to 19; −20 is the highest priority (default 0).

*Jawab:* −20 se 19; −20 sab se zyada priority (default 0).

</details>

### 37. Change priority of an already-running process?

*Chalte process ki priority badalna?*

Options: **A.** kill · **B.** nice · **C.** renice · **D.** top -p

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** C. renice

**Answer:** renice -n &lt;value&gt; -p &lt;PID&gt;.

*Jawab:* renice -n &lt;value&gt; -p &lt;PID&gt;.

</details>

### 38. Where are password hashes stored?

*Password hashes kahan hote hain?*

Options: **A.** /etc/group · **B.** /etc/passwd · **C.** /etc/shadow · **D.** /root/.passwd

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** C. /etc/shadow

**Answer:** /etc/shadow (root only); /etc/passwd shows x.

*Jawab:* /etc/shadow (sirf root); /etc/passwd mein x.

</details>

### 39. Command that enables shadow passwords?

*Shadow passwords enable karne wali command?*

Options: **A.** chage · **B.** passwd -s · **C.** pwconv · **D.** shadow on

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** C. pwconv

**Answer:** pwconv (pwunconv reverses it).

*Jawab:* pwconv (pwunconv ulta karti hai).

</details>

### 40. First process started by the kernel on modern Linux?

*Naye Linux par kernel ka chalaya pehla process?*

Options: **A.** GRUB · **B.** bash · **C.** crond · **D.** systemd (PID 1)

<details><summary><b>Show answer / Jawab dekhein</b></summary>

**Correct option:** D. systemd (PID 1)

**Answer:** systemd (PID 1).

*Jawab:* systemd (PID 1).

</details>
