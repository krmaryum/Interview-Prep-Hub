# Linux — Interview 01 Notes (Roman Urdu)

| | |
|---|---|
| **Prepared by** | Muhammad Khalid Khan |
| **Subject** | Linux administration (interview preparation) |
| **Mode** | Single interview — validated with current official docs |
| **Video** | Edureka — Linux Interview Questions webinar — speaker: Bhaskar Reddy (Edureka; 14+ years in Linux/Unix, storage, virtualisation) — link: Not provided |
| **Date checked** | 30 Nov 2026 |

> **Disclaimer:** This file is made with the help of AI, so it might have some errors or mistakes. Please check with the original interview recording.

## Interview at a glance (ek nazar mein)

| Item | Details |
|---|---|
| **Speaker** | Bhaskar Reddy (Edureka) — IT mein 14+ saal; Linux/Unix administration, storage management, virtualization (HA, fault tolerance) |
| **Interviewer** | Koi nahi — webinar jis mein Linux server par live practical demos (PuTTY), saath audience ke sawal (Prakash) |
| **Channel** | Edureka (YouTube webinar) |
| **Date / length** | Transcript mein nahi bataya gaya |
| **Original sawal** | 48 sawal (kuch dohraye gaye, saath audience ke sawal) |
| **Is file mein** | 51 sawal (dohraye gaye mila diye; 8 current practice se add kiye) |
| **Har level ke sawal** | Beginner 19 · Intermediate 25 · Advanced 7 |
| **Validation natija** | Verified 18 · Updated 21 · Wrong in video 4 · Added 8 |
| **Main topics** | Linux vs Unix, GNU, kernel, shell/Bash, daemons, boot loader, memory/CPU stats, swap, LVM shrink, device naming, permissions, soft/hard links, redirection, grep, processes, nice/renice, inode, shadow passwords |

### Is file ko kaise parhein

- Sawal **Beginner → Intermediate → Advanced** tarteeb mein hain. Har sawal ke saath level aur video mein original sawal number (jaise *Video Q7*) hai, taa ke recording mein dhoond saken.
- **[Verified]** = aaj bhi durust · **[Updated]** = purana/deprecated, durust kiya · **[Wrong in video]** = sahi jawab diya · **[Added - not in video]** = ahem sawal jo video mein nahi tha.
- Har tabdeeli **Validation table** mein, har ghalat suna gaya lafz **Corrections table** mein. Transcript ke sponsor ads hata diye gaye.

## Overview Table (jaiza)

(Also saved as image: `Linux-Interview01-Bhaskar-Table.png`)

| No. | Level | Question / Topic | Key points | Commands / Examples | Status |
|---|---|---|---|---|---|
| 1 | Beginner | Linux kya hai, aur iske fawaid kya hain? | Free, open-source Unix-like OS built on the Linux kernel (Linus Torvalds, 1991); stable, secure, everywhere on servers | `uname -a` | Updated |
| 2 | Beginner | Linux Unix se kaise mukhtalif hai? | Linux = free Unix clone (POSIX-like), community-developed; Unix = commercial flavours (Solaris, AIX, HP-UX, macOS) | `-` | Verified |
| 3 | Beginner | GNU project ki ahmiyat kya hai? | Launched 1983 by Richard Stallman; free Unix-like OS; GPL; GNU's Not Unix; GNU tools + Linux kernel = GNU/Linux | `bash --version` | Verified |
| 4 | Beginner | Linux kernel kya hai? | Core of the OS; mediator between applications (user space) and hardware; process, memory, devices, IPC | `uname -r` | Updated |
| 5 | Beginner | Shell kya hai, aur Bash shell kya hai? | Shell = command-language interpreter / user interface to the kernel; Bash = Bourne-Again SHell, default on most Linux | `echo $SHELL; cat /etc/shells` | Wrong in video |
| 6 | Beginner | Linux ke open source hone ke kya fawaid hain? Kya har Linux distribution free hai? | Free code to read/modify, many distros, security through many eyes; enterprise distros charge for subscriptions/support | `cat /etc/os-release` | Updated |
| 7 | Beginner | Linux operating system ke bunyadi components kya hain? | Kernel + system libraries + system utilities (+ shell and applications) | `ldd /bin/ls` | Updated |
| 8 | Beginner | Root user ki functionality samjhayen. | Superuser (UID 0) with all rights; change ownership, bind ports &lt; 1024; prompt | `id root` | Verified |
| 9 | Beginner | CLI aur GUI kya hain? | CLI = typed text commands (one command can do many steps); GUI = icons and windows | `-` | Verified |
| 10 | Beginner | Linux mein files aur directories ki bunyadi permissions kya hain? | Read (4), write (2), execute (1) for user, group, others | `ls -l` | Verified |
| 11 | Beginner | Kis qism ki files ke shuru mein dot (.) hota hai? | Hidden files/directories (often config files, e.g. .bashrc, .cache); see with ls -a | `ls -a` | Verified |
| 12 | Beginner | Naam ke baghair (empty) directory kis cheez ko zahir karti hai? | The nameless base of the file system — root "/" — where other directories, files, drives, devices attach | `ls /` | Verified |
| 13 | Beginner | Folders aur files kaise banayen, aur file ka content dekhne ke kya tareeqe hain? | mkdir for directories; touch/cat/editors for files; view with cat, less, more, head, tail, vi/vim, nano | `mkdir -p dir1/dir2; touch f.txt` | Verified |
| 14 | Beginner | Environment variables kya hain? | Global settings that control shell and program behaviour (PATH, HOME, SHELL); env/printenv; export | `env; echo $PATH` | Verified |
| 15 | Beginner | CLI mein Tab key ka kya kaam hai? | Auto-completes commands, file and directory names; double Tab lists possibilities | `ca<Tab><Tab>` | Verified |
| 16 | Beginner | Command line ya config file / script mein comments kaise likhte hain? | Start the line (or the rest of a line) with | `# this is a comment` | Verified |
| 17 | Beginner | Linux mein file ke naam aur path ki zyada se zyada lambai kitni hai? | File name 255 bytes (ext3/ext4/XFS); full path 4096 bytes | `getconf NAME_MAX / ; getconf PATH_MAX /` | Verified |
| 18 | Beginner | Linux Filesystem Hierarchy Standard (ahem directories) kya hai? | One root "/" with standard directories — /etc, /var, /home, /usr, /boot, /tmp, /dev, /proc | `ls /` | Added - not in video |
| 19 | Beginner | Linux mein software packages kaise install aur manage karte hain? | RHEL family → dnf/rpm (.rpm); Debian/Ubuntu → apt/dpkg (.deb) | `sudo dnf install httpd / sudo apt install nginx` | Added - not in video |
| 20 | Intermediate | Daemons kya hain? Daemon aam process se kaise mukhtalif hai? | Background service processes, no controlling terminal (TTY "?"), usually start at boot, names often end in "d" | `ps -ef \| grep 'd$'` | Updated |
| 21 | Intermediate | LILO kya hai? Aaj is ki jagah kya use hota hai? | LInux LOader — old boot loader (/etc/lilo.conf); replaced by GRUB 2 (GRand Unified Bootloader) | `grub2-mkconfig -o /boot/grub2/grub.cfg` | Updated |
| 22 | Intermediate | Linux admin ke tor par memory aur CPU statistics kaise check karte hain? | free -m/-g/-h, /proc/meminfo, vmstat, sar -u / -r (sysstat), top; monitoring tools with thresholds | `free -h; vmstat 2 6; sar -u 1 3` | Updated |
| 23 | Intermediate | Swap space kya hai, aur swap ka aam size kitna hota hai? | Disk area used when RAM is full (inactive pages moved out); size depends on RAM/workload — not simply 2x RAM | `swapon --show; free -h` | Updated |
| 24 | Intermediate | Partitions kaise access karte hain, aur Linux mein hard drives aur floppy drives ke naam kaise hote hain? | /dev/sda, sdb (SCSI/SATA/SAS/USB), partitions sda1…; old IDE /dev/hda; NVMe /dev/nvme0n1p1; floppy /dev/fd0 | `lsblk; fdisk -l` | Updated |
| 25 | Intermediate | Linux mein serial (communication) ports aur printer ports ke naam kaise hote hain? | Serial /dev/ttyS0, ttyS1 (Windows COM1, COM2); USB serial /dev/ttyUSB0; printer /dev/lp0 (USB /dev/usb/lp0) | `ls -l /dev/ttyS*; ls /dev/lp*` | Updated |
| 26 | Intermediate | Linux mein permissions aur ownership kaise badalte hain? | chmod in symbolic (u+x, g-w, o=r) or numeric/absolute (755, 644, 700) mode; chown/chgrp for owner/group | `chmod 755 script.sh; chown user:group file` | Wrong in video |
| 27 | Intermediate | Symbolic (soft) links kya hain? | Pointer/shortcut to a path (ln -s); different inode; works for dirs and across file systems; breaks if target is deleted | `ln -s /etc/sysconfig/network-scripts/ifcfg-enp0s3 /ifcfg` | Updated |
| 28 | Intermediate | Hard links kya hain, aur soft links se kaise mukhtalif hain? | Another directory entry (name) for the same inode; same data; files only; same file system; survives deleting the original | `ln file1 file1-hard; ls -li` | Verified |
| 29 | Intermediate | Linux mein redirection kya hai? (aur pipe se kaise mukhtalif hai?) | &gt; send output to a file (overwrite), &gt;&gt; append, &lt; input from file, 2&gt; errors; \| pipe passes output to another command | `w > log; cat file1 file2 > file3` | Wrong in video |
| 30 | Intermediate | grep kya hai? | Search text/patterns in files; -n line numbers, -c count, -i ignore case, -r recursive, -v invert | `grep -n sd testing` | Verified |
| 31 | Intermediate | Chalte hue process ko kaise khatam karein? | kill PID (SIGTERM), kill -9 PID (SIGKILL); pkill/killall by name; kill 0 = current process group | `kill 1234; kill -9 1234; pkill httpd` | Updated |
| 32 | Intermediate | Kya ek hi command line mein kai commands chala sakte hain? Kaise? | Command chaining — ; (always), && (if previous succeeded), \|\| (if previous failed) | `mkdir dir1; cd dir1; touch j k l` | Updated |
| 33 | Intermediate | Saari .txt files unki permissions ke saath dikhane ki command likhein. | ls -al \*.txt (wildcard \*) | `ls -al *.txt` | Verified |
| 34 | Intermediate | Aisi command likhein jo "edureka" string wali saari .txt files dhoonde. | find / -name "\*.txt" \| xargs grep -i edureka — or find -exec / grep -ril --include | `grep -ril --include='*.txt' edureka /` | Updated |
| 35 | Intermediate | Process ka status kaise maloom karein? (process states) | ps aux STAT column — R running, S sleep, D uninterruptible, Z zombie, T stopped; &lt;, N, L, s, + flags | `ps aux` | Updated |
| 36 | Intermediate | Folder ka size nikalne ki command kya hai? | du -sh &lt;dir&gt; (disk usage); df -h for whole file systems | `du -sh /boot` | Verified |
| 37 | Intermediate | Terminal se root ke tor par login kaise karein? | su - (root password) or sudo -i / sudo su - (your password, if in sudoers); prompt $ → | `su -; sudo -i` | Verified |
| 38 | Intermediate | Virtual desktop kya hai? | Desktop environment hosted on a remote server (VDI); in Linux desktops also = multiple workspaces | `-` | Updated |
| 39 | Intermediate | Partial backup kya hai? Linux mein backup ke kaun se tools hain? | Backup of selected files/folders only, not the whole system; tar, cpio, dump/restore, rsync | `tar -czf etc-backup.tar.gz /etc` | Verified |
| 40 | Intermediate | Inode kya hai? | Metadata record of a file (size, permissions, owner, group, links, timestamps, block pointers) — not the name or data | `ls -i file; stat file; df -i` | Updated |
| 41 | Intermediate | systemd (systemctl) se services kaise manage karte hain? | systemctl start/stop/restart/status/enable/disable; journalctl -u for logs | `systemctl status sshd` | Added - not in video |
| 42 | Intermediate | cron se jobs schedule kaise karte hain? | crontab -e; five time fields (min hour day month weekday) + command; at for one-time jobs | `crontab -e` | Added - not in video |
| 43 | Intermediate | Kaun se ports listen kar rahe hain aur network connections kaise check karte hain? | ss -tulnp (modern replacement for netstat); ip a; ping; curl | `ss -tulnp` | Added - not in video |
| 44 | Intermediate | top kya dikhata hai, aur load average kya hai? | Live view of CPU, memory, processes; load average = runnable + waiting processes over 1, 5, 15 minutes | `top; uptime` | Added - not in video |
| 45 | Advanced | LVM logical volume ka size kam (shrink) kaise karte hain? | umount → e2fsck -f → resize2fs → lvreduce → mount (or lvreduce -r); ext4 only — XFS cannot shrink | `lvreduce -r -L 3G /dev/vg/lv` | Updated |
| 46 | Advanced | Linux program ko background mein kaise chalayen (aur logout ke baad ya server start par chalta rahe)? | & for background; nohup cmd & ignores SIGHUP so it survives logout; for start at boot use a systemd service (or cron @reboot) | `nohup ./app.sh > app.log 2>&1 &` | Wrong in video |
| 47 | Advanced | Linux system par events (logs) kaun sa daemon track karta hai? | syslogd / rsyslogd (writes /var/log/\*); today also systemd-journald (journalctl) | `journalctl -xe; tail -f /var/log/messages` | Updated |
| 48 | Advanced | CPU-intensive job ko kam CPU time dene ki command kaun si hai? (nice aur renice) | nice starts a process with a priority; renice changes a running one; range -20 (highest) to 19 (lowest), default 0 | `nice -n 10 cmd; renice -n 5 -p PID` | Updated |
| 49 | Advanced | Shadow passwords kya hain aur kaise enable hote hain? | /etc/passwd (world-readable user info, password = x) + /etc/shadow (root-only password hashes and ageing); enable with pwconv | `pwconv; ls -l /etc/passwd /etc/shadow` | Updated |
| 50 | Advanced | Linux ka boot process samjhayen. | BIOS/UEFI → boot loader (GRUB 2) → kernel + initramfs → systemd (PID 1) → targets/services → login | `systemd-analyze blame` | Added - not in video |
| 51 | Advanced | SELinux kya hai? | Mandatory access control in the kernel (RHEL); modes enforcing / permissive / disabled; labels/contexts | `getenforce; ls -Z` | Added - not in video |

## Hissa 1 — Beginner

### Q1. [Beginner] Linux kya hai, aur iske fawaid kya hain?

*Source: Video Q1 · Status: **[Updated]***

**Pehle, operating system kya hai?** Jab aap computer on kar ke parhte, likhte, browse karte ya video chalate hain to koi cheez hardware ko yeh kaam karwati hai — jaise processor ko batana ke MP3 chalani hai. Yeh **operating system** hai, aur uska dil **kernel** hai: woh program jo hardware aur software ko aapas mein baat karwata hai.

**Linux** ek operating system (asal mein **kernel**) hai jo **Linus Torvalds** ("father of Linux") ne computer science ke student hote hue banaya. Woh Unix par kaam karte the — jo us waqt proprietary software tha — aur aisa system chahte the jo users ki tajaweez qabool kare, is liye unhon ne naya kernel **shuru se (from scratch)** likha (1991 mein release).

**Fawaid:**

| Faida | Wazahat |
|---|---|
| Free | Windows ki tarah saikron dollar nahi dene parte |
| Open source | Koi bhi source code parh aur badal sakta hai |
| Bohot software | Lakhon programs aur applications, zyada tar free |
| Secure | Duniya bhar ki community security behtar karti rehti hai; har upgrade ke saath mazboot |
| Stable aur bharosemand | Servers ke liye pehli pasand; Linux server saalon tak baghair reboot chal sakta hai |
| Har jagah | Amazon, Facebook (Meta), Google ke servers Linux par |

> **Corrections:** transcript mein hai ke Linus ne "Linux kernel le kar shuru se develop kiya" — unhon ne Linux kernel shuru se **likha** (Unix aur MINIX se mutasir ho kar). "Antivirus ki zaroorat nahi" wali baat mubalgha hai: Linux bohot secure hai, magar servers ko phir bhi patching, firewall, SELinux/AppArmor aur bohot si companies mein malware scanning (jaise ClamAV, EDR tools) chahiye.

### Q2. [Beginner] Linux Unix se kaise mukhtalif hai?

*Source: Video Q2 · Status: **[Verified]***

Linux ek **Unix clone** hai. Kernel ki official README kehti hai ke Linux ek Unix clone hai jo Linus Torvalds ne internet ke hackers ki madad se shuru se likha. **POSIX** standard (Portable Operating System Interface) ke mutabiq Linux Unix jaisa hi kaam karta hai.

| Pehlu | Linux | Unix |
|---|---|---|
| **Qeemat** | Free download aur distribute (magazines, books…); paid versions bhi hain magar aam taur par Windows se sasti | Mukhtalif flavours, har vendor ki apni qeemat |
| **Development & distribution** | Open-source development — code aur features communities mein share; bohot se vendors distribute karte hain | Kai flavours, asal mein AT&T se, saath commercial vendors aur non-profits |
| **Banane wale** | Kernel community banati hai, nigrani Linus Torvalds | Solaris (Oracle, pehle Sun), AIX (IBM), HP-UX (Hewlett Packard), macOS (Apple, Unix-certified) |

Aur bhi farq hain (licensing, hardware support, file systems…); interview ke liye yeh teen kaafi hain.

### Q3. [Beginner] GNU project ki ahmiyat kya hai?

*Source: Video Q3 (+ audience question on POSIX) · Status: **[Verified]***

- **September 1983 mein Richard M. Stallman** ne shuru kiya taa ke **mukammal operating system free software** ke tor par bane — open source aur sab ke liye muft. Is se **free software movement** shuru hui.
- Asal licence: **GNU GPL** (General Public License).
- **GNU** ek **recursive acronym hai: "GNU's Not Unix"**.
- 1980s mein Unix bohot mashhoor tha, is liye GNU ko **Unix-compatible** banaya gaya taa ke log asaani se is par aa saken.
- **GNU utilities** (bash, gcc, coreutils…) aur **Linux kernel** mil kar mukammal free OS bane — jise aksar **GNU/Linux** kehte hain.

**Audience sawal — kya GNU POSIX-compatible hai?** Haan; Linux aur Unix systems zyada tar POSIX standards follow karte hain.

### Q4. [Beginner] Linux kernel kya hai?

*Source: Video Q4 · Status: **[Updated]***

Kernel **operating system ka core (dil)** hai. Yeh sab se neeche ka asaani se badla ja sakne wala software hai jo hardware se baat karta hai. Yeh **user mode** mein chalne wali saari applications ko physical hardware (CPU, memory, devices) se jorta hai aur processes ko **inter-process communication (IPC)** se maloomat badalne deta hai.

Technical tor par yeh **user ki commands ko hardware ki zuban mein** — aur hardware ke jawab wapas — **tarjuma** karta hai. Tabqon ki tarah sochein: **upar applications → beech mein kernel → neeche hardware**; kernel **darmiyani (mediator)** hai.

Asal kaam: process management, memory management, device drivers, file systems, networking, system calls.

> **Update:** speaker ne kaha kernel mein "13 million se zyada lines" hain — yeh taqreeban 2010 ka number tha. Aaj source tree taqreeban **41–42 million lines** hai (Linux 7.4, November 2026), ab bhi duniya ke sab se bare open-source projects mein se ek.

### Q5. [Beginner] Shell kya hai, aur Bash shell kya hai?

*Source: Video Q5 (+ audience question) · Status: **[Wrong in video]***

**Shell** system se baat karne ka user program / mahaul hai — OS ka **user interface**. Yeh **command-language interpreter** hai jo standard input (keyboard) ya file se parhi gayi commands chalata hai. Shell **kernel ka hissa nahi**, magar programs chalane ke liye kernel use karta hai (files, directories banana waghera).

*Interpreter vs compiler:* interpreter commands parhte hi ek ek kar ke chalata hai; compiler pehle poora program tarjuma karta hai.

**Shells ki qismein:** Bourne shell (`sh`), **Bash**, Korn shell (`ksh`), C shell (`csh`/`tcsh`), public-domain Korn shell (`pdksh`), Z shell (`zsh`).

**Bash = "Bourne-Again SHell"**, zyada tar Linux distributions ka default shell aur GNU project ka shell. Default kyun — kaam ke features:

- **Command aliasing** — jaise `alias c=clear`, phir `c` likh kar screen saaf.
- **Tab** key se **command/file-name completion**.
- **Command history** — **↑ / ↓** arrow keys se purani commands wapas.

Supported shells **`/etc/shells`** mein; apna default shell **`echo $SHELL`** se (jaise `/bin/bash`).

> **Video mein ghalat:** speaker ne kaha Bash ka naam "Stephen Born, iske author" par hai. Asal mein **Stephen Bourne ne asal Bourne shell (`sh`) likha**; **Bash Brian Fox ne** GNU project ke liye likha (1989), aur naam "Bourne again" par mazaq hai. Saath, aliases sirf Bash mein **nahi** — `ksh`, `csh` aur `zsh` mein bhi hain.

```bash
alias c=clear        # create an alias
c                    # now clears the screen
cat /etc/shells      # shells available
echo $SHELL          # default shell, e.g. /bin/bash
```

### Q6. [Beginner] Linux ke open source hone ke kya fawaid hain? Kya har Linux distribution free hai?

*Source: Video Q8 (+ audience questions) · Status: **[Updated]***

Linux pehli open-source technologies mein se tha; bohot se programmers ne aisa software diya jo har user ke liye khula hai — aap **source code download kar ke badal** sakte hain. Kuch licences redistribution par pabandi lagate hain (jaise code badal sakte hain magar bech nahi sakte).

**Asal fawaid:**

- **Bohot choice** — kai distributions: Debian, Fedora, Ubuntu, Mint… free download.
- **Security** — source sab ke liye khula hai, is liye security experts ("white-hat hackers") khamiyan dhoond kar theek karte hain.

**Audience sawal — kya har distro free hai?** Zyada tar free hain. **Enterprise** distributions jaise **Red Hat Enterprise Linux (RHEL)** ke liye aap **subscription** dete hain — updates, certified builds aur **support** ke liye — Windows jaise licence ke liye nahi. Speaker ne basic support ke liye taqreeban **$369 saalana** bataya.

> **Update:** RHEL subscription ke tor par bikta hai (qeemat edition aur support level par munhasir — Red Hat ki site dekhein); **free Red Hat Developer subscription** zaati istemal mein 16 systems tak cover karti hai. Free RHEL-compatible mutabadil: **Rocky Linux** aur **AlmaLinux**.

### Q7. [Beginner] Linux operating system ke bunyadi components kya hain?

*Source: Video Q9 · Status: **[Updated]***

| Component | Kaam |
|---|---|
| **Kernel** | Asal hissa, OS ki saari bari sargarmiyon ka zimmedar; modules se bana; seedha hardware se baat karta hai aur programs se hardware ki low-level tafseel chhupata hai |
| **System libraries** | Khaas functions/programs jin ke zariye applications aur system utilities kernel ke features use karte hain; yeh kernel-level rights ke baghair OS ka zyada tar kaam karte hain. Windows ki **.dll** files jaise; Linux mein shared libraries (`.so`) **`/lib`, `/usr/lib`** mein (jaise `glibc`) |
| **System utilities** | Programs jo khaas management kaam karte hain (jaise `ls`, `cp`, `ps`, `useradd`) |

Bohot se jawab upar **shell** (user interface) aur **applications** bhi shamil karte hain.

> **Note:** speaker ne teen components ke naam liye magar sirf pehle do samjhaye; "system utilities" yahan mukammal kiya gaya.

### Q8. [Beginner] Root user ki functionality samjhayen.

*Source: Video Q12 · Status: **[Verified]***

Computing mein **superuser** system administration ka khaas account hai — Unix-like systems par **root**, Windows par **Administrator** (kahin admin/supervisor bhi).

Root (UID 0) ke paas **saari files aur programs par tamam rights aur permissions** hain. Yeh woh kaam kar sakta hai jo aam user nahi — jaise **file ownership badalna** aur **1024 se neeche ke network ports par bind karna**. Linux install hote hi root account default ban jata hai; root ka prompt **`#`**, aam users ka **`$`**.

Aaj ki best practice: seedha root se login na karein; admin kaam ke liye **`sudo`** use karein.

### Q9. [Beginner] CLI aur GUI kya hain?

*Source: Video Q13 (+ audience question) · Status: **[Verified]***

| CLI (Command Line Interface) | GUI (Graphical User Interface) |
|---|---|
| Console / text-based; user commands type kar ke software ya devices chalata hai | Graphical; user icons, windows aur menus se kaam karta hai |
| **Ek command se kai steps** ho jate hain (aur script bhi) | Naye logon ke liye asaan, magar dohraye jane wale kaam mein bohot clicks |

Linux zyada tar **command-oriented** OS hai — servers par aam taur par GUI nahi hota — magar agar graphical mode install ho to us mein bhi folders waghera bana sakte hain.

### Q10. [Beginner] Linux mein files aur directories ki bunyadi permissions kya hain?

*Source: Video Q20 · Status: **[Verified]***

Teen permissions, teen tabqon ke liye — **user (owner), group, others**:

| Permission | File par | Directory par | Value |
|---|---|---|---|
| **Read (r)** | File parhna | Andar ki list dekhna | 4 |
| **Write (w)** | File badalna | Andar files banana/mitana | 2 |
| **Execute (x)** | File ko program ki tarah chalana | Andar jana (`cd`) aur files dhoondna | 1 |

Inhein mila sakte hain: `rwx`, `rw-`, `r-x`… Administrator zaroorat ke mutabiq badalta hai.

### Q11. [Beginner] Kis qism ki files ke shuru mein dot (.) hota hai?

*Source: Video Q25 · Status: **[Verified]***

Jis file ya directory ka naam **dot (`.`) se shuru** ho woh **hidden** hoti hai (jaise `.bashrc`, `.cache`). `ls` unhein nahi dikhata; **`ls -a`** use karein. Bohot si **configuration files** hoti hain jin mein ahem settings hain — jaise `.bashrc` mein user ke aliases.

> **Correction:** transcript mein "cat -rc" → **`cat .bashrc`**.

### Q12. [Beginner] Naam ke baghair (empty) directory kis cheez ko zahir karti hai?

*Source: Video Q27 · Status: **[Verified]***

Khali directory naam **Linux file system ki be-naam bunyad** hai — **root directory `/`**. Baqi har directory, file, drive aur device isi ke neeche juri (mount) hoti hai.

### Q13. [Beginner] Folders aur files kaise banayen, aur file ka content dekhne ke kya tareeqe hain?

*Source: Video Q28, Q29 · Status: **[Verified]***

- **Directory (folder):** `mkdir` (`mkdir -p a/b/c` parent directories bhi bana deta hai).
- **Files:** `touch file` (khali), `cat > file` (text likhein, Ctrl+D se khatam), `echo "text" > file`, ya editors — line/screen editors (`vi`, `vim`, `nano`, `pico`) ya graphical (`gedit`, `nedit`).
- **Content dekhna:** `cat`, `less`, `more`, `head`, `tail` (logs follow karne ke liye `tail -f`), ya `vi`/`vim`/`nano`/`gedit` mein kholein.

> **Correction:** transcript mein "pco" → **pico**.

```bash
mkdir project
touch notes.txt
cat > hello.txt      # type text, then Ctrl+D
less /var/log/messages
tail -f /var/log/messages
```

### Q14. [Beginner] Environment variables kya hain?

*Source: Video Q30 · Status: **[Verified]***

Environment variables **global settings hain jo shell** aur programs/processes ka **rawaiya control** karti hain. Yeh shell se shuru hone wale processes tak maloomat (jaise software kahan install hai) pohanchati hain. **Shell variables** sirf usi shell mein rehte hain jahan set hon; **export** kiye gaye variables child processes ke liye environment variables ban jate hain.

Qismein: **system variables** (OS set karta hai) aur **user-defined variables**.

| Misaal | Matlab |
|---|---|
| `PATH` | Commands/executables kin directories mein dhoonde jayen |
| `HOME` | Home directory (root ke liye `/root`) |
| `SHELL` | Default shell |

Commands: `env` / `printenv` (list), `echo $VAR`, `export VAR=value`; hamesha ke liye `~/.bashrc` ya `/etc/profile` mein.

### Q15. [Beginner] CLI mein Tab key ka kya kaam hai?

*Source: Video Q31 · Status: **[Verified]***

Bash ka feature: kuch huroof likh kar **Tab** dabayen to **command, file ya directory ka naam khud mukammal** ho jata hai. Misaal: `cat ana<Tab>` → `cat anaconda-ks.cfg`. Agar kai matches hon to do dafa Tab dabane se **saare mumkin options ki list** aati hai — jaise speaker ke system par `c<Tab><Tab>` ne "c" se shuru hone wali 162 commands dikhayin; `ca<Tab><Tab>` `cat`, `cal`… dikhata hai.

> **Correction:** "anaconda-case.cfg" → **`anaconda-ks.cfg`** (installer ki banai Kickstart file); "calendar" → command **`cal`** hai.

### Q16. [Beginner] Command line ya config file / script mein comments kaise likhte hain?

*Source: Video Q35 · Status: **[Verified]***

Comment text se pehle **hash `#`** lagayen. Us line mein `#` ke baad sab nazarandaz hota hai. Koi bhi configuration file dekhein (jaise `/etc/profile`) — `#` se shuru hone wali lines **commented** hain, baqi **uncommented** (chalne wali).

> **Correction:** transcript mein "/etc/grep.conf" wazeh nahi; `/etc/profile` (jo bhi bataya gaya) achi misaal hai.

### Q17. [Beginner] Linux mein file ke naam aur path ki zyada se zyada lambai kitni hai?

*Source: Video Q24 · Status: **[Verified]***

- **File ka naam:** zyada tar file systems (ext3, ext4, XFS) par **255 characters** tak (darasal 255 **bytes**).
- **Poora path:** **4096** characters (bytes) tak.

`getconf NAME_MAX /` aur `getconf PATH_MAX /` se check karein.

### Q18. [Beginner] Linux Filesystem Hierarchy Standard (ahem directories) kya hai?

*Source: Added (not in video) · Status: **[Added - not in video]***

**Ek hi root `/`** hota hai; har cheez (doosri disks aur logical volumes samet) isi ke neeche mount hoti hai — jaisa speaker ne audience ko bataya, naye logical volume ka apna alag root nahi hota.

| Directory | Kya hota hai |
|---|---|
| `/bin`, `/sbin` | Zaroori user / admin commands (ab aksar `/usr` ke links) |
| `/boot` | Kernel aur boot loader files |
| `/dev` | Device files (`/dev/sda`, `/dev/null`) |
| `/etc` | System configuration files |
| `/home` | Users ki home directories (root ke liye `/root`) |
| `/lib`, `/usr/lib` | Shared libraries, kernel modules |
| `/proc`, `/sys` | Kernel aur processes ki maloomat wali virtual files |
| `/tmp` | Aarzi files |
| `/usr` | Install kiye gaye programs aur data |
| `/var` | Badalta data — logs (`/var/log`), spool, caches |
| `/mnt`, `/media` | Aarzi / removable media ke mount points |
| `/opt` | Optional third-party software |

### Q19. [Beginner] Linux mein software packages kaise install aur manage karte hain?

*Source: Added (not in video) · Status: **[Added - not in video]***

| Family | High-level tool | Low-level tool | Package |
|---|---|---|---|
| RHEL, Rocky, AlmaLinux, Fedora | **`dnf`** (purana: `yum`) | `rpm` | `.rpm` |
| Debian, Ubuntu, Mint | **`apt`** | `dpkg` | `.deb` |

High-level tools **repositories** se packages download karte hain aur dependencies khud hal karte hain.

```bash
# RHEL family
sudo dnf install httpd
sudo dnf update
rpm -qa | grep httpd
# Debian / Ubuntu
sudo apt update && sudo apt install nginx
dpkg -l | grep nginx
```


## Hissa 2 — Intermediate

### Q20. [Intermediate] Daemons kya hain? Daemon aam process se kaise mukhtalif hai?

*Source: Video Q6 · Status: **[Updated]***

**Daemon** ek **service process hai jo background mein chalta hai**, aam taur par OS boot hote hi shuru hota hai, aur aise kaam deta hai jo bunyadi OS mein shayad na hon. Iska kaam **service requests sunna aur un par amal karna** hai; request poori kar ke agli ka intezar karta hai.

- Daemon ka **koi controlling terminal nahi** hota — `ps -ef` mein uske **TTY column mein `?`** hota hai. Yani isay system ne shuru kiya, kisi user ne terminal se nahi.
- Daemons ke naam aksar **"d" par khatam** hote hain: `sshd`, `crond`, `httpd`, `rsyslogd`, `systemd`, `kthreadd`.
- Aam misaal: **mail daemon** background mein nayi mail check karta hai aur aap ko batata hai.
- Daemons der tak chalte hain, aksar root ke hote hain, aur koi mufeed kaam karte hain.

**Daemon vs process:** har daemon ek process hai, magar aam process aksar user shuru karta hai aur terminal se jura hota hai; daemon terminal se alag background service ki tarah chalta hai.

> **Correction:** "kthreadd.d" → **`kthreadd`**; "male demon" → **mail daemon**. Aaj daemons **systemd** manage karta hai (`systemctl status sshd`).

### Q21. [Intermediate] LILO kya hai? Aaj is ki jagah kya use hota hai?

*Source: Video Q7 · Status: **[Updated]***

**LILO = LInux LOader**, Linux ka purana **boot loader** (bootstrap program). Yeh **Linux kernel dhoond kar memory mein load** karta (saath zaroori files) **aur start** karta hai. Yeh doosre operating systems bhi boot kar sakta hai aur **`/etc/lilo.conf`** se customise hota hai.

**LILO ab use nahi hota.** Aaj default boot loader **GRUB 2** (**GRand Unified Bootloader**, version 2) hai. UEFI systems par firmware GRUB 2 (ya kabhi systemd-boot) chalata hai.

> **Correction:** speaker ne kaha LILO "PC BIOS ko main memory mein load karta hai". Ulta hai: **BIOS/firmware boot loader ko load karta hai**, aur boot loader kernel ko. Saath "GRAD unified boot loader" → **GRand Unified Bootloader**.

### Q22. [Intermediate] Linux admin ke tor par memory aur CPU statistics kaise check karte hain?

*Source: Video Q10, Q14, Q41 (+ audience question on monitoring) · Status: **[Updated]***

Interview mein theory aur **practical** dono sawal aate hain, is liye yeh commands practice karein.

**Memory:**

- **`free -m`** (megabytes), **`free -g`** (gigabytes), **`free -h`** (asaan parhne wala). Speaker ka demo: ~9,838 MB total, 651 MB used, 8,714 MB free.
- **`cat /proc/meminfo`** — memory ki poori tafseel (total, free, available…).

**Virtual memory:**

- **`vmstat`** processes, memory, swap, I/O, system (interrupts) aur CPU activity dikhata hai. `vmstat -a` active/inactive memory bhi.
- **`vmstat 2 6`** — har 2 second, 6 dafa, phir ruk jata hai. **`vmstat -t 1 5`** — waqt (timestamp) ke saath.

**CPU:**

- **`sar`** (System Activity Report) — har admin rozana ki activity dekhne ke liye use karta hai. **`sar -u`** aaj ka jama kiya CPU usage; **`sar -u 1 3`** live (har 1 s, 3 dafa). **`sar -r 1 3`** memory free/used aur % used.
- Saath `top` / `htop`, `mpstat`, `uptime` (load average).

**Audience sawal — monitoring tools:** network ka har system **Nagios** jaise monitoring tool se dekha jata hai. Aap **thresholds** set karte hain (jaise CPU 80% se upar ho to sab ko alert). Nagios server markazi hota hai; clients par **NRPE** (Nagios Remote Plugin Executor) chalta hai jo report bhejta hai.

> **Updates:** `sar` ke liye **`sysstat`** package install aur uski collection service on honi chahiye. "free -g … megabytes mein" zuban ki ghalti thi — `-g` gigabytes hai; "free -n" → **`free -m`**. NRPE ab deprecated hai, **NCPA** recommended; naye stacks **Prometheus + Grafana** ya Zabbix bhi use karte hain. (Transcript mein "Kloon" [unclear] hai.)

```bash
free -h
cat /proc/meminfo | head
vmstat 2 6
vmstat -t 1 5
sar -u 1 3        # CPU
sar -r 1 3        # memory
```

### Q23. [Intermediate] Swap space kya hai, aur swap ka aam size kitna hota hai?

*Source: Video Q15 · Status: **[Updated]***

**Swap** disk ki woh jagah hai jo **physical RAM bhar jane par** use hoti hai: na-istemal memory pages RAM se swap mein chale jate hain. Kam RAM wali machines ki madad karta hai, magar **zyada RAM ka badal nahi** — disk RAM se bohot dheemi hai.

**Speaker ka (purana) usool:** swap = **2 × RAM**, ya kam az kam RAM ke barabar; swap zyada tar desktops/laptops ke liye, zyada RAM wale servers ke liye nahi.

**Red Hat ki current guidance (kam az kam):**

| RAM | Recommended swap | Hibernation chahiye to |
|---|---|---|
| ≤ 2 GB | 2 × RAM | 3 × RAM |
| 2–8 GB | = RAM | 2 × RAM |
| 8–64 GB | kam az kam 4 GB | 1.5 × RAM |
| > 64 GB | kam az kam 4 GB | hibernation recommended nahi |

> **Update:** "RAM ka dugna" wala usool purana hai. Red Hat ab kehta hai sahi size **system ke memory workload** par munhasir hai, sirf RAM par nahi. Servers aam taur par hifazat ke liye chhota swap rakhte hain; kuch platforms (jaise bohot se Kubernetes nodes) swap band rakhte hain.

### Q24. [Intermediate] Partitions kaise access karte hain, aur Linux mein hard drives aur floppy drives ke naam kaise hote hain?

*Source: Video Q16, Q17 · Status: **[Updated]***

Disks aur partitions ki list **`fdisk -l`** (ya **`lsblk`**) se. Devices **`/dev`** ke neeche hote hain:

| Device type | Naam | Partitions |
|---|---|---|
| SCSI / SATA / SAS / USB disks | `/dev/sda`, `/dev/sdb`, … | `/dev/sda1`, `/dev/sda2`, … |
| Purani IDE (PATA) disks | `/dev/hda`, `/dev/hdb` | `/dev/hda1` … |
| NVMe SSDs | `/dev/nvme0n1` | `/dev/nvme0n1p1` … |
| Virtual (KVM virtio) disks | `/dev/vda` | `/dev/vda1` … |
| Floppy drives | `/dev/fd0`, `/dev/fd1` | — |

Speaker ke system par do disks thin, `/dev/sda` aur `/dev/sdb`, aur partitions `sda1` … `sda13`. Floppy ab koi use nahi karta, magar sawal ab bhi aata hai.

> **Correction:** speaker ne pehle kaha IDE disks `/dev/sda` hain — IDE disks **`/dev/hda`** hain (IDE ke liye H, SCSI/SAS ke liye S). "sdeb" → **sdb**. Naye kernels SATA/IDE disks ko bhi `sd*` dikhate hain; NVMe aur virtio naam yahan add kiye kyun ke aaj aam hain.

### Q25. [Intermediate] Linux mein serial (communication) ports aur printer ports ke naam kaise hote hain?

*Source: Video Q18, Q19 · Status: **[Updated]***

| Port | Linux naam | Windows mein |
|---|---|---|
| Serial / communication ports | **`/dev/ttyS0`**, `/dev/ttyS1`, … | COM1, COM2 |
| USB-serial adapters | `/dev/ttyUSB0` | — |
| Parallel printer ports | **`/dev/lp0`**, `/dev/lp1`, `/dev/lp2` | LPT1… |
| USB printers | `/dev/usb/lp0` | — |

> **Correction:** transcript mein "/dev/td5s0" hai — yeh **`/dev/ttyS0`** hai (`ls -l /dev/ttyS*`).

### Q26. [Intermediate] Linux mein permissions aur ownership kaise badalte hain?

*Source: Video Q21 (+ audience question on chmod 700) · Status: **[Wrong in video]***

**`chmod`** files aur directories ki permissions badalta hai, do modes mein:

| Mode | Kya use hota hai | Misaalein |
|---|---|---|
| **Symbolic** | Huroof: kis ke liye = **u**ser, **g**roup, **o**thers, **a**ll; operator **+** dena, **−** wapas lena, **=** bilkul yahi set; permission **r w x** | `chmod u+x file`, `chmod g-w file`, `chmod o=r file` |
| **Absolute (numeric/octal)** | Numbers: **r = 4, w = 2, x = 1**, har class ke liye jama | `chmod 755 file`, `chmod 644 file` |

**Audience misaal — `chmod 700`:** owner ke liye 7 (4+2+1 = rwx), group ke liye 0 (kuch nahi), others ke liye 0 (kuch nahi).

**Ownership:** **`chown`** owner badalta hai (aur group: `chown user:group file`); **`chgrp`** group badalta hai. Directories ke andar tak `-R` lagayen.

> **Video mein ghalat:** speaker ne pehle kaha "symbolic mode numbers aur absolute mode characters use karta hai". Ulta hai — **symbolic = huroof (r, w, x)**, **absolute = numbers (755, 644)** — jaisa unhon ne baad mein sahi kaha.

```bash
chmod u+x deploy.sh        # add execute for owner
chmod 644 notes.txt        # rw-r--r--
chmod 700 private/         # rwx------
chown -R alice:devs /srv/app
chgrp devs report.txt
```

### Q27. [Intermediate] Symbolic (soft) links kya hain?

*Source: Video Q22 · Status: **[Updated]***

Linux mein do qism ke links hain: **symbolic (soft)** aur **hard**. Symbolic link **Windows shortcut** jaisa hai — ek khaas file jo **doosri file ke path ki taraf ishara** karti hai, taa ke kai directories mein jaye baghair jaldi pohanch saken. **Is mein data nahi hota**; data target file mein rehta hai.

**Demo:** NIC ki config file `/etc/sysconfig/network-scripts/ifcfg-enp0s3` ka path lamba hai. Shortcut banayen: `ln -s <woh path> /ifcfg`. Ab `cat /ifcfg` wahi content dikhata hai; `ls -l /ifcfg` dikhata hai ke yeh target ki **taraf ishara** karta hai.

**Khoobiyan:**

- Target se **alag inode number**, apni (`lrwxrwxrwx`) permissions aur apna chhota size (path ki lambai).
- **Files aur directories** dono ki taraf ishara kar sakta hai.
- **File systems/partitions ke paar** ja sakta hai.
- Target delete ya move ho jaye to link **toot jata hai** (dangling link).

> **Correction:** speaker ne kaha dono files ka "content ek jaisa" hai — link parhne par target ka content dikhta hai, magar link khud sirf target ka path rakhta hai. "ifcfg-emp0s3" → **ifcfg-enp0s3**. Note: RHEL 9+ par network settings `ifcfg` files ki bajaye NetworkManager `/etc/NetworkManager/system-connections/` mein rakhta hai.

```bash
ln -s /etc/sysconfig/network-scripts/ifcfg-enp0s3 /ifcfg
ls -l /ifcfg      # lrwxrwxrwx ... /ifcfg -> /etc/sysconfig/...
cat /ifcfg
```

### Q28. [Intermediate] Hard links kya hain, aur soft links se kaise mukhtalif hain?

*Source: Video Q23 · Status: **[Verified]***

**Hard link** file system par **ek directory entry hai jo kisi naam ko file (inode) se jorti hai**. Har file ka kam az kam ek hard link hota hai (asal naam); hard link **usi inode aur usi data** ka ek aur naam bana deta hai.

| | Soft (symbolic) link | Hard link |
|---|---|---|
| Command | `ln -s target link` | `ln target link` |
| Inode | Alag | Original ke **barabar (same)** |
| Directories | Haan | **Nahi — sirf files** |
| File systems/partitions ke paar | Haan | **Nahi — sirf usi file system mein** |
| Original delete ho | Link toot jata hai | Data hard link se ab bhi milta hai |

### Q29. [Intermediate] Linux mein redirection kya hai? (aur pipe se kaise mukhtalif hai?)

*Source: Video Q32 · Status: **[Wrong in video]***

**Redirection** command ka input ya output screen/keyboard ki bajaye **file mein ya file se** bhejta hai.

**Misaal:** `w` dikhata hai kaun login hai, uptime, load average, terminals, login time, idle, JCPU/PCPU aur har user kya chala raha hai. Yeh report manager ko bhejni ho to save karein: **`w > log`**, phir `cat log`.

| Nishan | Matlab |
|---|---|
| `>` | Output file mein likho (**overwrite**) |
| `>>` | Output file ke aakhir mein **jor do (append)** |
| `<` | Input file se lo |
| `2>` | Error messages redirect |
| `&>` | Output aur errors dono redirect |

`cat file1 file2 > file3` file1 aur file2 ka content file3 mein daalta hai (file3 pehle se ho to overwrite; jorne ke liye `>>`).

> **Video mein ghalat:** speaker ne redirection ki definition "ek operation ka output doosre operation ka input" batayi. Yeh **pipe (`|`)** hai, jaise `ps aux | grep sshd`. Redirection (`>`, `>>`, `<`) command ko **file** se jorta hai.

```bash
w > log                     # save report
cat file1 file2 > file3     # overwrite file3
echo "done" >> file3        # append
sort < names.txt            # input from file
find / -name x 2>/dev/null  # hide errors
ps aux | grep sshd          # pipe (not redirection)
```

### Q30. [Intermediate] grep kya hai?

*Source: Video Q33 · Status: **[Verified]***

`grep` **text file mein koi string (lafz) ya pattern dhoondta** hai aur milne wali lines dikhata hai. Options ke zariye **pattern (regular-expression) search** bhi karta hai.

| Misaal | Natija |
|---|---|
| `grep sd testing` | `testing` file ki woh lines jin mein "sd" ho |
| `grep -n sd testing` | Line numbers ke saath (speaker: line 17) |
| `grep -c sd testing` | Milne wali lines ki ginti (speaker: 1) |
| `grep -i word file` | Chhote/bare huroof ka farq nahi |
| `grep -r word /etc` | Directory ke andar tak talash |
| `grep -v word file` | Woh lines jo match **nahi** karti |
| `grep -E 'err|fail' file` | Extended regex (koi bhi lafz) |

### Q31. [Intermediate] Chalte hue process ko kaise khatam karein?

*Source: Video Q34 · Status: **[Updated]***

Har process ka ek **PID** (process ID) hota hai. **`kill <PID>`** use karein — yeh **SIGTERM (15)** bhejta hai jo process ko araam se band hone ko kehta hai; **`kill -9 <PID>`** **SIGKILL** bhejta hai jo zabardasti band karta hai. **Process ke naam** se band karna ho to **`pkill name`** ya **`killall name`**. PID `ps -ef | grep name` ya `pgrep name` se dhoondein.

> **Correction:** speaker ne kaha "`kill 0` ek saath saare processes khatam kar deta hai — production par na chalayen". Asal mein `kill 0` signal sirf **aap ke current process group ke saare processes** ko bhejta hai (jaise aap ke shell ki jobs), system ke har process ko nahi. (`kill -9 -1` har woh process khatam karta hai jis ki aap ko ijazat ho — yeh waqai khatarnak hai.) Saath, saada `kill` ko PID chahiye; naam ke liye `pkill`/`killall`.

### Q32. [Intermediate] Kya ek hi command line mein kai commands chala sakte hain? Kaise?

*Source: Video Q36 · Status: **[Updated]***

Haan — **command chaining**. Commands ko **semicolon `;`** se alag karein, ek ke baad ek chalengi.

**Demo:** directory banao, us mein jao, files `j`, `k`, `l` banao:
`mkdir dir1; cd dir1; touch j k l`

| Operator | Agli command chalegi… |
|---|---|
| `;` | Hamesha |
| `&&` | Sirf agar pichli **kamyab** hui |
| `\|\|` | Sirf agar pichli **fail** hui |

> **Izafa:** scripts mein `&&` zyada mehfooz hai — `mkdir dir1 && cd dir1` mein agar `mkdir` fail ho to `cd` nahi chalega.

### Q33. [Intermediate] Saari .txt files unki permissions ke saath dikhane ki command likhein.

*Source: Video Q37 · Status: **[Verified]***

**Wildcard `*`** use karein: **`ls -al *.txt`** `.txt` par khatam hone wali har file ko permissions, owner, size aur date ke saath dikhata hai (jaise `gita.txt`, `report.txt`).

> **Correction:** transcript mein "ls -al start.txt" → **`ls -al *.txt`** ("star" = `*`).

### Q34. [Intermediate] Aisi command likhein jo "edureka" string wali saari .txt files dhoonde.

*Source: Video Q38 · Status: **[Updated]***

Commands milayen: **`find`** saari `.txt` files list karta hai, aur **`xargs`** unhein **`grep -i`** ko deta hai jo "edureka" dhoondta hai (case ka farq nahi):

`find / -name "*.txt" | xargs grep -i edureka`

Zyada mehfooz aur asaan tareeqe (files ke naam mein spaces sambhalte hain, sirf file names dikhate hain):

```bash
find / -type f -name "*.txt" -print0 | xargs -0 grep -il edureka
find / -type f -name "*.txt" -exec grep -il edureka {} +
grep -ril --include='*.txt' edureka /
```

### Q35. [Intermediate] Process ka status kaise maloom karein? (process states)

*Source: Video Q39 · Status: **[Updated]***

**`ps aux`** chalayen aur **STAT** column dekhein:

| Code | Matlab |
|---|---|
| **R** | Chal raha hai (ya chalne ke liye tayyar) |
| **S** | Interruptible sleep — kisi event ka intezar |
| **D** | Uninterruptible sleep — aam taur par I/O mukammal hone ka intezar |
| **Z** | **Zombie (defunct)** — khatam ho gaya magar parent ne abhi nahi uthaya |
| **T** | Ruka hua — jaise job-control signal se |
| `<` | Zyada priority |
| `N` | Kam priority (nice) |
| `L` | Memory mein pages **locked** hain |
| `s` | Session leader |
| `+` | Foreground process group mein |

> **Correction:** "L … pages logged into memory" → pages memory mein **locked**. `s` aur `+` yahan add kiye.

### Q36. [Intermediate] Folder ka size nikalne ki command kya hai?

*Source: Video Q40 · Status: **[Verified]***

**`du -sh <directory>`** — `du` = **disk usage**, `-s` = summary (sirf total), `-h` = asaan parhne wala. Misaal: `du -sh /boot` → speaker ke system par taqreeban 135 MB. **Poore file systems** ki khali/istemal shuda jagah ke liye **`df -h`**.

> **Correction:** speaker ne `du` ko "directory usage" kaha — iska matlab **disk usage** hai.

### Q37. [Intermediate] Terminal se root ke tor par login kaise karein?

*Source: Video Q42 · Status: **[Verified]***

Aam user (jaise `edureka`) se:

- **`su -`** — root par switch; **root ka password** maangta hai. `su` = **substitute (switch) user**; `-` root ka poora login environment load karta hai.
- **`sudo su -`** ya **`sudo -i`** — **aap ka apna** password maangta hai; sirf tab chalta hai jab aap ka user **sudoers** mein ho (jaise `wheel`/`sudo` group ka member).

Prompt **`$`** (aam user) se **`#`** (superuser) mein badal jata hai.

### Q38. [Intermediate] Virtual desktop kya hai?

*Source: Video Q26 · Status: **[Updated]***

**Speaker ka jawab (desktop virtualization / VDI):** jab user ka desktop environment — icons, wallpaper, windows, folders, toolbars — **local PC ki bajaye remote server par** rakha ho to yeh virtual desktop hai. Desktop-virtualization software physical machine ko software se alag kar ke user ko alag OS deta hai. Tools: Microsoft Virtual PC, VMware Workstation, Mac ke liye Parallels Desktop (aaj VMware Horizon, Citrix, Azure Virtual Desktop, Amazon WorkSpaces bhi).

**Fawaid:** kharche ki bachat (resources share aur zaroorat par allocate), resources aur energy ka behtar istemal, data ki behtar hifazat (markazi backup), markazi administration.

> **Note:** bohot se Linux interviews mein "virtual desktop" se murad Linux desktops (GNOME, KDE) ka **multiple workspaces** feature hai: kai desktop screens jin ke darmiyan switch kar ke bohot si khuli windows organise karte hain, ek hi screen par dher lagane ki bajaye. Dono matlab batayen.

### Q39. [Intermediate] Partial backup kya hai? Linux mein backup ke kaun se tools hain?

*Source: Video Q45 · Status: **[Verified]***

**Partial backup** mein **sirf chuni hui files aur folders** ka backup hota hai, poore operating system ya file system ka nahi.

Linux ke backup tools: **`tar`**, **`cpio`**, **`dump` / `restore`** — poore file system ya chuni hui files/folders ke liye. Aaj **`rsync`** bhi bohot use hota hai.

```bash
tar -czf etc-backup.tar.gz /etc           # partial backup of /etc
tar -xzf etc-backup.tar.gz -C /restore    # restore
rsync -av /home/ /backup/home/
```

### Q40. [Intermediate] Inode kya hai?

*Source: Video Q46 · Status: **[Updated]***

File ke do hisse hote hain: **content**, jo **data blocks** mein hota hai, aur **file ke baare mein maloomat (metadata)**, jo **inode** mein hoti hai.

**Inode mein hota hai:** file size, permissions (mode), user owner (UID), group owner (GID), link count, timestamps (aakhri access, modify, change), device ID, aur data blocks ke pointers. Har inode ka file system ki inode table mein ek **inode number** hota hai.

Commands: **`ls -i`** (inode number), **`stat file`** (inode ki saari tafseel), **`df -i`** (khali inodes — inodes khatam hon to disk "full" ho sakti hai chahe jagah baqi ho).

> **Izafi note:** inode mein **file ka naam nahi** hota — naam directory entries mein hote hain, isi liye hard links (kai naam, ek inode) mumkin hain.

### Q41. [Intermediate] systemd (systemctl) se services kaise manage karte hain?

*Source: Added (not in video) · Status: **[Added - not in video]***

**systemd** naye Linux ka init system (PID 1) hai; yeh daemons ko **units** ke tor par shuru aur manage karta hai. **`systemctl`** use karein:

| Command | Kaam |
|---|---|
| `systemctl start httpd` | Abhi shuru |
| `systemctl stop httpd` | Abhi band |
| `systemctl restart httpd` | Dobara shuru |
| `systemctl status httpd` | Haalat aur haal ke logs |
| `systemctl enable --now httpd` | Boot par shuru (aur abhi bhi) |
| `systemctl disable httpd` | Boot par shuru na ho |
| `systemctl list-units --type=service` | Services ki list |
| `journalctl -u httpd` | Service ke logs |

### Q42. [Intermediate] cron se jobs schedule kaise karte hain?

*Source: Added (not in video) · Status: **[Added - not in video]***

**cron** (daemon `crond`) schedule par commands chalata hai. Apni jobs **`crontab -e`** se edit, `crontab -l` se list. Har line: **minute hour day-of-month month day-of-week command**.

| Line | Kab chalegi |
|---|---|
| `0 2 * * * /opt/backup.sh` | Rozana 02:00 baje |
| `*/5 * * * * /opt/check.sh` | Har 5 minute |
| `0 9 * * 1-5 /opt/report.sh` | Hafte ke kaam ke din 09:00 baje |
| `@reboot /opt/start.sh` | Har boot par ek dafa |

Ek dafa ki job ke liye **`at`**; naya mutabadil systemd **timers** hain.

### Q43. [Intermediate] Kaun se ports listen kar rahe hain aur network connections kaise check karte hain?

*Source: Added (not in video) · Status: **[Added - not in video]***

| Command | Kya dikhata hai |
|---|---|
| **`ss -tulnp`** | Listening **T**CP/**U**DP ports, **n**umeric, **p**rocess ke saath (`netstat -tulnp` ki jagah) |
| `ss -tan` | Saare TCP connections |
| `ip a` / `ip r` | IP addresses / routes (`ifconfig` / `route` ki jagah) |
| `ping host` | Pohanch hai ya nahi |
| `curl -I http://host` | Web service test |
| `nc -zv host 22` | Port khula hai ya nahi |

### Q44. [Intermediate] top kya dikhata hai, aur load average kya hai?

*Source: Added (not in video) · Status: **[Added - not in video]***

**`top`** (ya `htop`) CPU usage, memory, swap aur sab se masroof processes (PID, user, %CPU, %MEM) ka **live jaiza** deta hai. Keys: `P` CPU se sort, `M` memory se, `k` kill, `q` band.

**Load average** (`top`, `uptime`, `w` dikhate hain) pichle **1, 5 aur 15 minute** mein **chalne ya intezar karne wale** processes (CPU ya uninterruptible I/O ke liye) ki ausat tadaad hai. Isay CPU cores (`nproc`) se milayen: 4-core server par taqreeban 4 load ka matlab poora masroof; is se bohot zyada ka matlab processes intezar mein hain.


## Hissa 3 — Advanced

### Q45. [Advanced] LVM logical volume ka size kam (shrink) kaise karte hain?

*Source: Video Q11 (+ audience questions on ext4 and root) · Status: **[Updated]***

**LVM kyun:** **`fdisk`** se bani partition ka size tay hota hai aur baad mein badalna mushkil hai. **LVM (Logical Volume Manager)** logical volumes ko lachak ke saath **barhane ya kam karne** deta hai.

**Scenario (speaker ka demo):** `df -hT` ek logical volume dikhata hai (ext4, taqreeban 5 GB) jo `/lvm` par mount hai. Doosre file systems mein jagah kam hai, is liye isay **3 GB** karna hai aur 2 GB doosron ko dene hain.

**5 steps (offline — ext4 mount hote hue shrink nahi hota):**

| # | Step | Command |
|---|---|---|
| 1 | Unmount | `umount /lvm` |
| 2 | File system check (lazmi) | `e2fsck -f /dev/vg/lv` |
| 3 | Pehle file system chhota karein | `resize2fs /dev/vg/lv 3G` |
| 4 | Logical volume chhota karein | `lvreduce -L 3G /dev/vg/lv` |
| 5 | Dobara mount aur check | `mount /dev/vg/lv /lvm` ; `df -hT` |

**Audience sawal:**

- *Kya ext4 partition hai?* Nahi — partition/LV banane ke baad us par **file system banate** hain. ext3/ext4 Linux file systems hain (Windows ke NTFS jaise); **RHEL 7 aur baad mein default XFS** hai.
- *Kya naye LV ka apna root hota hai?* Nahi — **ek hi root `/`** hai; LVs us ke neeche mount hote hain (jaise `/lvm`).

> **Updates (bohot ahem):**
> - **XFS bilkul shrink nahi hota** — sirf `xfs_growfs` se barhaya ja sakta hai. RHEL (default XFS) par backup lein, chhota LV/file system dobara banayen aur restore karein. Upar ke shrink steps sirf **ext2/3/4** ke liye hain.
> - LV ko kabhi **file system se chhota** na karein — hamesha pehle file system chhota (ya barabar) karein, warna data zaya hoga.
> - Naya shortcut: **`lvreduce -r -L 3G /dev/vg/lv`** (`-r` = `--resizefs`) file system aur LV dono ek saath check aur resize karta hai.
> - Barhana online hota hai: `lvextend -r -L +2G /dev/vg/otherlv`.
> - Partitions `parted`/`growpart` se resize ho sakti hain, magar LVM jitni lachak nahi.

```bash
df -hT /lvm
umount /lvm
e2fsck -f /dev/vg01/lv01
resize2fs /dev/vg01/lv01 3G
lvreduce -L 3G /dev/vg01/lv01
mount /dev/vg01/lv01 /lvm
df -hT /lvm
# one-step alternative (ext4):
# lvreduce -r -L 3G /dev/vg01/lv01
```

> **Interview tip:** Shrink karte waqt hamesha kahein "pehle file system, phir LV" — aur batayen ke XFS shrink nahi hota. Interviewer aksar yahi do baatein check karta hai.

### Q46. [Advanced] Linux program ko background mein kaise chalayen (aur logout ke baad ya server start par chalta rahe)?

*Source: Video Q43 · Status: **[Wrong in video]***

- **`command &`** program ko aap ke shell ke **background** mein chalata hai (`jobs`, `fg`, `bg` se manage).
- **`nohup command &`** — **nohup = "no hang-up"**: program **SIGHUP signal ko nazarandaz** karta hai, is liye **logout ke baad bhi chalta rehta** hai. Output `nohup.out` mein jata hai jab tak redirect na karein.
- Jo program **server boot hote hi khud shuru** hona chahiye uske liye **systemd service** banayen (`systemctl enable`) — ya `cron @reboot`. `screen`/`tmux` jaise tools interactive sessions zinda rakhte hain.

> **Video mein ghalat:** speaker ne kaha "jo process nohup signal le woh logout par khatam ho jata hai". Ulta hai — aam taur par logout par bheja gaya **SIGHUP** process ko khatam karta hai; **`nohup` usay SIGHUP nazarandaz karwata hai taa ke logout ke baad bhi chale**. Saath, sirf `nohup` process ko background mein nahi daalta — **`&`** lagayen.

```bash
nohup ./long_job.sh > job.log 2>&1 &
jobs; ps -ef | grep long_job

# start at boot with systemd: /etc/systemd/system/myapp.service
[Unit]
Description=My App
[Service]
ExecStart=/opt/myapp/run.sh
Restart=always
[Install]
WantedBy=multi-user.target
# then: systemctl daemon-reload && systemctl enable --now myapp
```

### Q47. [Advanced] Linux system par events (logs) kaun sa daemon track karta hai?

*Source: Video Q44 · Status: **[Updated]***

**`syslogd`** — aaj aam taur par **`rsyslogd`** (rsyslog) — system ke events jama kar ke **`/var/log`** ki log files mein likhta hai (jaise RHEL par `/var/log/messages`, Ubuntu par `/var/log/syslog`, logins ke liye `/var/log/secure`).

> **Update:** systemd systems par **`systemd-journald`** bhi saare events **journal** mein rakhta hai; **`journalctl`** se parhein (`journalctl -u sshd`, `journalctl -xe`, `journalctl -f`). rsyslog aksar saath chalta hai.

### Q48. [Advanced] CPU-intensive job ko kam CPU time dene ki command kaun si hai? (nice aur renice)

*Source: Video Q47 · Status: **[Updated]***

Process ki priority set karne ke liye **`nice`** aur **`renice`**:

- **`nice`** — process ko chuni hui scheduling priority ke saath **shuru** karta hai.
- **`renice`** — **chalte** process ki priority **badalta** hai.

**Nice value ki range: −20 se 19** (yaad rakhein). **−20 = sab se zyada priority** (zyada CPU), **19 = sab se kam** (kam CPU). Har process default **0** se shuru hota hai. CPU-heavy job ko kam CPU dena ho to usay **zyada** nice value dein (jaise 10 ya 19).

**Demo:** `cat > file1` nice 0 par chalta hai (`ps -fl` mein NI column). `nice -10 cat > file1` → NI = **10** (kam priority). `nice --10 cat > file1` → NI = **−10** (zyada priority). Pehla dash option hai, doosra minus ka nishan — **`nice -n -10`** zyada wazeh hai.

Chalte process ke liye: **`renice -n 5 -p <PID>`**.

> **Izafi note:** sirf **root** **negative** nice values (priority barhana) set kar sakta hai ya mojooda nice value kam kar sakta hai; aam users sirf apni jobs ko "nicer" (kam priority) kar sakte hain.

```bash
nice -n 10 ./backup.sh        # start with low priority
sudo nice -n -10 ./urgent.sh  # start with high priority (root only)
renice -n 15 -p 4321          # lower priority of running PID 4321
ps -o pid,ni,cmd -p 4321
```

### Q49. [Advanced] Shadow passwords kya hain aur kaise enable hote hain?

*Source: Video Q48 · Status: **[Updated]***

Shadow passwords security behtar karte hain. **Purane** Unix/Linux mein sab kuch — users **aur** unke passwords — **`/etc/passwd`** mein tha jise **har koi parh sakta** hai (`-rw-r--r--`). Yeh ghair-mehfooz hai.

Shadow passwords ke saath **do database files** hain:

| File | Kya hai | Permissions |
|---|---|---|
| **`/etc/passwd`** | User ki maloomat (naam, UID, GID, home, shell); password ki jagah **`x`** | Sab parh sakte hain |
| **`/etc/shadow`** | **Password hashes** aur **password ageing** — kab badla, kab expire hoga, warning ke din | **Sirf root** |

**Enable / convert:** **`pwconv`** command passwords ko `/etc/passwd` se `/etc/shadow` mein le jati hai (`pwunconv` ulta karti hai). Shadow passwords har naye distribution mein default hain — multi-user systems par lazmi. Ageing `chage -l user` se dekhein.

> **Corrections:** "/etc/password" → **`/etc/passwd`**; "password convert" → **`pwconv`**. Passwords one-way **hashes** (SHA-512 ya yescrypt) ki shakal mein hote hain, "encrypted" nahi. RHEL par `/etc/shadow` ka mode `----------` hai (sirf root apni privileges se parhta hai); Ubuntu par `-rw-r-----` root:shadow.

### Q50. [Advanced] Linux ka boot process samjhayen.

*Source: Added (not in video) · Status: **[Added - not in video]***

1. **BIOS / UEFI firmware** — power-on self-test (POST), boot device dhoondta hai.
2. **Boot loader — GRUB 2** (pehle LILO) — menu dikhata hai, **kernel** aur **initramfs** memory mein load karta hai.
3. **Kernel** — hardware aur drivers tayyar karta hai, initramfs phir asal root file system mount karta hai.
4. **systemd (PID 1)** — pehla process; **default target** ke mutabiq services shuru karta hai (`multi-user.target` = text mode, `graphical.target` = GUI). (Purane systems SysV init aur runlevels use karte the.)
5. **Login prompt / display manager.**

Mufeed: `systemctl get-default`, `systemd-analyze blame` (dheemi services), `journalctl -b` (is boot ke logs).

### Q51. [Advanced] SELinux kya hai?

*Source: Added (not in video) · Status: **[Added - not in video]***

**SELinux (Security-Enhanced Linux)** aam rwx permissions ke upar **mandatory access control** shamil karta hai: har process aur file ka **security label (context)** hota hai, aur policy tay karti hai kaun sa process kya access kare — taa ke root se chalne wala web server hack ho bhi jaye to mehdood rahe. RHEL family mein default (Ubuntu **AppArmor** use karta hai).

| Mode | Matlab |
|---|---|
| **Enforcing** | Policy lagu, khilaf warzi block aur log |
| **Permissive** | Block nahi, sirf log (troubleshooting ke liye) |
| **Disabled** | Band |

Commands: `getenforce`, `setenforce 0/1` (aarzi), `/etc/selinux/config` (hamesha ke liye), `ls -Z` (file contexts), `restorecon -Rv /path` (labels theek), `ausearch -m avc` (denials).


## Important sayings (ahem baatein)

| # | Speaker | Saying |
|---|---|---|
| 1 | Bhaskar Reddy | "Linux poori tarah command-oriented operating system hai — theory aur practical dono sawal expect karein." |
| 2 | Bhaskar Reddy | "Kernel kisi bhi operating system ka core, uska dil hai." |
| 3 | Bhaskar Reddy | "Yaad rakhein, shell ko user interface kehte hain." |
| 4 | Bhaskar Reddy | "Online shrink mumkin nahi — pehle logical volume unmount karna hoga." |
| 5 | Bhaskar Reddy | "Yaad rakhein, symbolic link mein data nahi hota." |
| 6 | Bhaskar Reddy | "Nice value −20 se 19 tak hoti hai — yeh yaad rakhein, bohot ahem hai." |

## References (hawale)

| Type | Mentioned | Where |
|---|---|---|
| People | Linus Torvalds (Linux), Richard M. Stallman (GNU), Stephen Bourne (sh), Brian Fox (Bash) | Linux, GNU, shell questions |
| Standards / licences | POSIX, GNU GPL | Linux vs Unix, GNU |
| Unix flavours | Solaris (Oracle), AIX (IBM), HP-UX (HP), macOS (Apple), AT&T Unix | Linux vs Unix |
| Distributions | Debian, Fedora, Ubuntu, Mint, Red Hat Enterprise Linux (RHEL) | Open source advantages |
| Shells | sh, bash, ksh, csh, pdksh (+ zsh) | Shell question |
| Boot loaders | LILO, GRUB, GRUB 2 | LILO question |
| Monitoring commands | free, vmstat, sar, /proc/meminfo, ps, w, du | Memory/CPU, processes |
| Monitoring tools | Nagios, NRPE | Audience question |
| Storage | fdisk, LVM (lvreduce), resize2fs, e2fsck, ext3, ext4, XFS, NTFS | LVM shrink |
| Config files | /etc/shells, /etc/lilo.conf, /etc/profile, /etc/sysconfig/network-scripts/ifcfg-enp0s3, .bashrc, /etc/passwd, /etc/shadow | Various questions |
| Virtualisation tools | Microsoft Virtual PC, VMware Workstation, Parallels Desktop | Virtual desktop |
| Backup tools | tar, cpio, dump, restore | Partial backup |
| Companies | Amazon, Facebook, Google (run Linux servers) | What is Linux |

## Validation table (tasdeeq)

Official documentation se check kiya, tareekh: 30 Nov 2026.

| No. | What the video said | Current correct information | Official source | Date checked |
|---|---|---|---|---|
| 1 | Linus 'took a Linux kernel and developed it from scratch'; Unix designers rejected his suggestions | Linus wrote the Linux kernel from scratch in 1991 (inspired by Unix/MINIX); the 'rejected suggestions' story is not part of the documented history | <https://www.kernel.org/doc/html/latest/admin-guide/README.html> | 30 Nov 2026 |
| 2 | With Linux you no longer need an antivirus | Overstated — Linux servers still need patching, firewalls, SELinux/AppArmor and often malware/EDR scanning | <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/security_hardening/index> | 30 Nov 2026 |
| 3 | Linux kernel has over 13 million lines of code | ~13 million was the 2010 figure; Linux 7.4 (Nov 2026) is around 41.6 million lines | <https://phoronix.com/news/Linux-7.4-Merge-Window> | 30 Nov 2026 |
| 4 | Bash is named after its author 'Stephen Born'; aliases only exist in Bash | Stephen Bourne wrote the Bourne shell (sh); Bash was written by Brian Fox (1989) for GNU; ksh, csh, zsh also support aliases | <https://www.gnu.org/software/bash/> | 30 Nov 2026 |
| 5 | LILO loads the PC BIOS into main memory; GRUB = 'GRAD unified boot loader' | BIOS/UEFI loads the boot loader, which loads the kernel; GRUB = GRand Unified Bootloader; GRUB 2 is the default | <https://www.gnu.org/software/grub/> | 30 Nov 2026 |
| 6 | RHEL OS is free, you only pay ~$369/year for support | RHEL is sold as a subscription (price varies); free Red Hat Developer subscription for up to 16 systems; Rocky/AlmaLinux are free alternatives | <https://developers.redhat.com/articles/faqs-no-cost-red-hat-enterprise-linux> | 30 Nov 2026 |
| 7 | free -g shows megabytes; 'free -n' | free -m = MiB, free -g = GiB, free -h = human-readable; sar needs the sysstat package | <https://man7.org/linux/man-pages/man1/free.1.html> | 30 Nov 2026 |
| 8 | Shrink LVM: umount, e2fsck, resize2fs, lvreduce, mount (ext4 shown) | Correct for ext2/3/4 (lvreduce -r does it in one step); XFS — the RHEL default — cannot be shrunk at all | <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/managing_file_systems/increasing-the-size-of-an-xfs-file-system_managing-file-systems> | 30 Nov 2026 |
| 9 | fdisk partitions can never be resized | Partitions can be resized with parted/growpart, but less flexibly and more riskily than LVM | <https://man7.org/linux/man-pages/man8/parted.8.html> | 30 Nov 2026 |
| 10 | Swap should be twice the RAM; servers don't need swap | Red Hat: ≤2 GB RAM → 2×; 2–8 GB → equal; 8–64 GB → at least 4 GB; size depends on workload; servers usually keep some swap | <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/managing_storage_devices/getting-started-with-swap_managing-storage-devices> | 30 Nov 2026 |
| 11 | IDE disks are /dev/sda; serial ports /dev/td5s0 | IDE = /dev/hda (old); SCSI/SATA/SAS/USB = /dev/sda; NVMe = /dev/nvme0n1; serial = /dev/ttyS0 | <https://www.kernel.org/doc/html/latest/admin-guide/devices.html> | 30 Nov 2026 |
| 12 | chmod symbolic mode = numbers, absolute mode = characters | Symbolic = letters (u+x); absolute/numeric = octal numbers (755) | <https://man7.org/linux/man-pages/man1/chmod.1.html> | 30 Nov 2026 |
| 13 | Redirection passes the output of one operation as input to another | That is a pipe (\|); redirection (&gt;, &gt;&gt;, &lt;, 2&gt;) connects a command to a file | <https://www.gnu.org/software/bash/manual/html_node/Redirections.html> | 30 Nov 2026 |
| 14 | kill 0 terminates all processes at once; kill works with process names | kill 0 signals all processes in the current process group; kill needs a PID — use pkill/killall for names | <https://man7.org/linux/man-pages/man1/kill.1.html> | 30 Nov 2026 |
| 15 | A process receiving the nohup signal is terminated at logout; nohup puts it in the background | nohup makes the process ignore SIGHUP so it survives logout; add & to background it; use systemd for start at boot | <https://www.gnu.org/software/coreutils/manual/html_node/nohup-invocation.html> | 30 Nov 2026 |
| 16 | du = 'directory usage' | du = disk usage | <https://man7.org/linux/man-pages/man1/du.1.html> | 30 Nov 2026 |
| 17 | Event-tracking daemons: syslogd, rsyslog | Still correct; systemd-journald (journalctl) also records events on modern systems | <https://www.freedesktop.org/software/systemd/man/latest/systemd-journald.service.html> | 30 Nov 2026 |
| 18 | /etc/password and 'password convert'; passwords encrypted in /etc/shadow | /etc/passwd; pwconv enables shadow passwords; /etc/shadow holds one-way hashes (SHA-512/yescrypt) | <https://man7.org/linux/man-pages/man5/shadow.5.html> | 30 Nov 2026 |

## Key Takeaways (khulasa)

1. **Linux** = free, open-source Unix jaisa OS jo Linus Torvalds ke likhe kernel (1991) par bana; **GNU** (Stallman, 1983, "GNU's Not Unix", GPL) ne tools diye → GNU/Linux.
2. **Kernel** = applications aur hardware ke darmiyan core/mediator; **shell** = command interpreter/user interface; **Bash** = Bourne-Again SHell (Brian Fox), aliases, Tab completion, history ke saath.
3. Components: kernel + system libraries (`/lib`, `/usr/lib`) + system utilities.
4. **Daemons** = background services, terminal nahi (TTY `?`), naam `d` par khatam; `systemctl` se manage.
5. Boot: BIOS/UEFI → **GRUB 2** (LILO purana) → kernel + initramfs → systemd → login.
6. Memory/CPU: `free -h`, `/proc/meminfo`, `vmstat 2 6`, `sar -u 1 3` (sysstat), `top`, load average.
7. **Swap** = RAM bharne par disk ki jagah; size workload ke mutabiq (Red Hat table), sirf 2 × RAM nahi.
8. **LVM shrink (ext4):** umount → `e2fsck -f` → `resize2fs` → `lvreduce` → mount (ya `lvreduce -r`). **XFS shrink nahi hota.**
9. Devices: `/dev/sda1` (SCSI/SATA), `/dev/hda` (purani IDE), `/dev/nvme0n1p1`, `/dev/fd0`, `/dev/ttyS0`, `/dev/lp0`.
10. Permissions r=4 w=2 x=1; `chmod` **symbolic = huroof**, **absolute = numbers**; `chown`, `chgrp`.
11. **Soft link** (`ln -s`) = pointer, naya inode, directories chalti hain, FS ke paar; **hard link** (`ln`) = wahi inode, sirf files, wahi FS.
12. Redirection `>` `>>` `<` `2>` files ke saath; **pipe `|`** output doosri command ko deta hai.
13. Processes: `ps aux` STAT (R, S, D, Z, T), `kill`/`kill -9`/`pkill`, `nohup cmd &` logout ke baad bhi, `nice`/`renice` −20 (zyada) se 19 (kam).
14. **Inode** = file ka metadata (naam nahi); `/etc/passwd` (x) + `/etc/shadow` (sirf root, hashes, ageing), `pwconv` se enable.
15. Logs: `rsyslogd` → `/var/log`, saath `journalctl`. File naam 255 bytes tak, path 4096.

## Corrections table (durustiyan)

| # | Wrong (transcript) | Correct | Reason |
|---|---|---|---|
| 1 | Eduréka | Edureka | Company name |
| 2 | party session / party software | PuTTY | SSH client used in the demo |
| 3 | single shell | Bourne shell (sh) | Shell name |
| 4 | codeshell | Korn shell (ksh) | Shell name |
| 5 | public domain codeshell | public-domain Korn shell (pdksh) | Shell name |
| 6 | Stephen Born | Stephen Bourne | Author of the Bourne shell |
| 7 | born-again shell | Bourne-Again SHell | Bash full form |
| 8 | demons | daemons | Background services |
| 9 | kthreadd.d | kthreadd | Kernel thread daemon |
| 10 | male demon | mail daemon | Example daemon |
| 11 | pptty field | TTY field | ps -ef column |
| 12 | GRAD unified boot loader | GRand Unified Bootloader (GRUB) | Boot loader name |
| 13 | free -n | free -m | Command option |
| 14 | vmstat -t okay 1,5 | vmstat -t 1 5 | Command |
| 15 | sar -r ... 1,3 | sar -r 1 3 | Command |
| 16 | Kloon | [unclear] | Monitoring tool name not clear |
| 17 | FDISK | fdisk | Command name |
| 18 | DF -h capital T | df -hT | Command |
| 19 | Zoom Linux | [unclear] (LV name in demo) | Logical volume name |
| 20 | resize 2fs | resize2fs | Command |
| 21 | RHL7 | RHEL 7 | Red Hat Enterprise Linux 7 |
| 22 | must-insured | must ensure | Wording |
| 23 | /dev/sdeb | /dev/sdb | Second disk |
| 24 | /dev/td5s0, td5s1 | /dev/ttyS0, ttyS1 | Serial ports |
| 25 | ifcfg-emp0s3 | ifcfg-enp0s3 | Network config file |
| 26 | cat -rc | cat .bashrc | Hidden config file |
| 27 | pco | pico | Text editor |
| 28 | anaconda-case.cfg | anaconda-ks.cfg | Kickstart file |
| 29 | calendar | cal | Command name |
| 30 | /etc/grep.conf | [unclear] (/etc/profile used as example) | Config file name |
| 31 | ls -al start.txt | ls -al \*.txt | Wildcard |
| 32 | x arguments | xargs | Command |
| 33 | pages logged into memory | pages locked into memory | ps STAT L |
| 34 | directory usage (du) | disk usage | Command meaning |
| 35 | syslog d | syslogd | Daemon name |
| 36 | /etc/password | /etc/passwd | File name |
| 37 | password convert | pwconv | Command |
| 38 | Removed: repeated intro | - | The welcome/intro at the end of the transcript was a repeat and was removed |
