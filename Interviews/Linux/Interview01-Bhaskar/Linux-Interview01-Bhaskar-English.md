# Linux — Interview 01 Notes (English)

| | |
|---|---|
| **Prepared by** | Muhammad Khalid Khan |
| **Subject** | Linux administration (interview preparation) |
| **Mode** | Single interview — validated with current official docs |
| **Video** | Edureka — Linux Interview Questions webinar — speaker: Bhaskar Reddy (Edureka; 14+ years in Linux/Unix, storage, virtualisation) — link: Not provided |
| **Date checked** | 30 Nov 2026 |

> **Disclaimer:** This file is made with the help of AI, so it might have some errors or mistakes. Please check with the original interview recording.

## Interview at a glance

| Item | Details |
|---|---|
| **Speaker** | Bhaskar Reddy (Edureka) — 14+ years in IT; Linux/Unix administration, storage management, virtualisation (HA, fault tolerance) |
| **Interviewer** | None — a webinar with live practical demos on a Linux server (PuTTY), plus audience questions (Prakash) |
| **Channel** | Edureka (YouTube webinar) |
| **Date / length** | Not stated in the transcript |
| **Original questions** | 48 questions (some repeated, plus audience questions) |
| **In this file** | 51 questions (repeats merged; 8 added from current practice) |
| **Questions per level** | Beginner 19 · Intermediate 25 · Advanced 7 |
| **Validation result** | Verified 18 · Updated 21 · Wrong in video 4 · Added 8 |
| **Main topics** | Linux vs Unix, GNU, kernel, shell/Bash, daemons, boot loader, memory/CPU stats, swap, LVM shrink, device naming, permissions, soft/hard links, redirection, grep, processes, nice/renice, inode, shadow passwords |

### How to read this file

- Questions go **Beginner → Intermediate → Advanced**. Each shows its level and its original question number in the video (e.g. *Video Q7*), so you can find it in the recording.
- **[Verified]** = still correct today · **[Updated]** = old/deprecated, corrected · **[Wrong in video]** = corrected answer · **[Added - not in video]** = important question the video did not cover.
- Every change is listed in the **Validation table**; every misheard word in the **Corrections table**. Sponsor ads in the transcript were removed.

## Overview Table

(Also saved as image: `Linux-Interview01-Bhaskar-Table.png`)

| No. | Level | Question / Topic | Key points | Commands / Examples | Status |
|---|---|---|---|---|---|
| 1 | Beginner | What is Linux, and what are its benefits? | Free, open-source Unix-like OS built on the Linux kernel (Linus Torvalds, 1991); stable, secure, everywhere on servers | `uname -a` | Updated |
| 2 | Beginner | How is Linux different from Unix? | Linux = free Unix clone (POSIX-like), community-developed; Unix = commercial flavours (Solaris, AIX, HP-UX, macOS) | `-` | Verified |
| 3 | Beginner | What is the importance of the GNU project? | Launched 1983 by Richard Stallman; free Unix-like OS; GPL; GNU's Not Unix; GNU tools + Linux kernel = GNU/Linux | `bash --version` | Verified |
| 4 | Beginner | What is the Linux kernel? | Core of the OS; mediator between applications (user space) and hardware; process, memory, devices, IPC | `uname -r` | Updated |
| 5 | Beginner | What is a shell, and what is the Bash shell? | Shell = command-language interpreter / user interface to the kernel; Bash = Bourne-Again SHell, default on most Linux | `echo $SHELL; cat /etc/shells` | Wrong in video |
| 6 | Beginner | What are the advantages of Linux being open source? Is every Linux distribution free? | Free code to read/modify, many distros, security through many eyes; enterprise distros charge for subscriptions/support | `cat /etc/os-release` | Updated |
| 7 | Beginner | What are the basic components of the Linux operating system? | Kernel + system libraries + system utilities (+ shell and applications) | `ldd /bin/ls` | Updated |
| 8 | Beginner | Explain the functionality of the root user. | Superuser (UID 0) with all rights; change ownership, bind ports &lt; 1024; prompt | `id root` | Verified |
| 9 | Beginner | What is CLI and what is GUI? | CLI = typed text commands (one command can do many steps); GUI = icons and windows | `-` | Verified |
| 10 | Beginner | What are the basic file and directory permissions in Linux? | Read (4), write (2), execute (1) for user, group, others | `ls -l` | Verified |
| 11 | Beginner | Which type of files are prefixed with a dot? | Hidden files/directories (often config files, e.g. .bashrc, .cache); see with ls -a | `ls -a` | Verified |
| 12 | Beginner | What does a nameless (empty) directory represent? | The nameless base of the file system — root "/" — where other directories, files, drives, devices attach | `ls /` | Verified |
| 13 | Beginner | How do you create folders and files, and what are the ways to view a file's contents? | mkdir for directories; touch/cat/editors for files; view with cat, less, more, head, tail, vi/vim, nano | `mkdir -p dir1/dir2; touch f.txt` | Verified |
| 14 | Beginner | What are environment variables? | Global settings that control shell and program behaviour (PATH, HOME, SHELL); env/printenv; export | `env; echo $PATH` | Verified |
| 15 | Beginner | What is the functionality of the Tab key in the CLI? | Auto-completes commands, file and directory names; double Tab lists possibilities | `ca<Tab><Tab>` | Verified |
| 16 | Beginner | How do you insert comments in the command line or in a config file / script? | Start the line (or the rest of a line) with | `# this is a comment` | Verified |
| 17 | Beginner | What is the maximum length of a file name and path in Linux? | File name 255 bytes (ext3/ext4/XFS); full path 4096 bytes | `getconf NAME_MAX / ; getconf PATH_MAX /` | Verified |
| 18 | Beginner | What is the Linux Filesystem Hierarchy Standard (main directories)? | One root "/" with standard directories — /etc, /var, /home, /usr, /boot, /tmp, /dev, /proc | `ls /` | Added - not in video |
| 19 | Beginner | How do you install and manage software packages in Linux? | RHEL family → dnf/rpm (.rpm); Debian/Ubuntu → apt/dpkg (.deb) | `sudo dnf install httpd / sudo apt install nginx` | Added - not in video |
| 20 | Intermediate | What are daemons? How is a daemon different from a normal process? | Background service processes, no controlling terminal (TTY "?"), usually start at boot, names often end in "d" | `ps -ef \| grep 'd$'` | Updated |
| 21 | Intermediate | What is LILO? What is used today instead? | LInux LOader — old boot loader (/etc/lilo.conf); replaced by GRUB 2 (GRand Unified Bootloader) | `grub2-mkconfig -o /boot/grub2/grub.cfg` | Updated |
| 22 | Intermediate | As a Linux admin, how do you check memory and CPU statistics? | free -m/-g/-h, /proc/meminfo, vmstat, sar -u / -r (sysstat), top; monitoring tools with thresholds | `free -h; vmstat 2 6; sar -u 1 3` | Updated |
| 23 | Intermediate | What is swap space, and what is the typical swap size? | Disk area used when RAM is full (inactive pages moved out); size depends on RAM/workload — not simply 2x RAM | `swapon --show; free -h` | Updated |
| 24 | Intermediate | How do you access partitions, and how are hard drives and floppy drives named in Linux? | /dev/sda, sdb (SCSI/SATA/SAS/USB), partitions sda1…; old IDE /dev/hda; NVMe /dev/nvme0n1p1; floppy /dev/fd0 | `lsblk; fdisk -l` | Updated |
| 25 | Intermediate | How are serial (communication) ports and printer ports named in Linux? | Serial /dev/ttyS0, ttyS1 (Windows COM1, COM2); USB serial /dev/ttyUSB0; printer /dev/lp0 (USB /dev/usb/lp0) | `ls -l /dev/ttyS*; ls /dev/lp*` | Updated |
| 26 | Intermediate | How do you change permissions and ownership in Linux? | chmod in symbolic (u+x, g-w, o=r) or numeric/absolute (755, 644, 700) mode; chown/chgrp for owner/group | `chmod 755 script.sh; chown user:group file` | Wrong in video |
| 27 | Intermediate | What are symbolic (soft) links? | Pointer/shortcut to a path (ln -s); different inode; works for dirs and across file systems; breaks if target is deleted | `ln -s /etc/sysconfig/network-scripts/ifcfg-enp0s3 /ifcfg` | Updated |
| 28 | Intermediate | What are hard links, and how do they differ from soft links? | Another directory entry (name) for the same inode; same data; files only; same file system; survives deleting the original | `ln file1 file1-hard; ls -li` | Verified |
| 29 | Intermediate | What is redirection in Linux? (and how is it different from a pipe?) | &gt; send output to a file (overwrite), &gt;&gt; append, &lt; input from file, 2&gt; errors; \| pipe passes output to another command | `w > log; cat file1 file2 > file3` | Wrong in video |
| 30 | Intermediate | What is grep? | Search text/patterns in files; -n line numbers, -c count, -i ignore case, -r recursive, -v invert | `grep -n sd testing` | Verified |
| 31 | Intermediate | How do you terminate an ongoing process? | kill PID (SIGTERM), kill -9 PID (SIGKILL); pkill/killall by name; kill 0 = current process group | `kill 1234; kill -9 1234; pkill httpd` | Updated |
| 32 | Intermediate | Can you run several commands in a single command line? How? | Command chaining — ; (always), && (if previous succeeded), \|\| (if previous failed) | `mkdir dir1; cd dir1; touch j k l` | Updated |
| 33 | Intermediate | Write a command to display all .txt files along with their permissions. | ls -al \*.txt (wildcard \*) | `ls -al *.txt` | Verified |
| 34 | Intermediate | Write a command that finds all .txt files containing the string "edureka". | find / -name "\*.txt" \| xargs grep -i edureka — or find -exec / grep -ril --include | `grep -ril --include='*.txt' edureka /` | Updated |
| 35 | Intermediate | How do you find the status of a process? (process states) | ps aux STAT column — R running, S sleep, D uninterruptible, Z zombie, T stopped; &lt;, N, L, s, + flags | `ps aux` | Updated |
| 36 | Intermediate | What is the command to calculate the size of a folder? | du -sh &lt;dir&gt; (disk usage); df -h for whole file systems | `du -sh /boot` | Verified |
| 37 | Intermediate | How do you log in as root from the terminal? | su - (root password) or sudo -i / sudo su - (your password, if in sudoers); prompt $ → | `su -; sudo -i` | Verified |
| 38 | Intermediate | What is a virtual desktop? | Desktop environment hosted on a remote server (VDI); in Linux desktops also = multiple workspaces | `-` | Updated |
| 39 | Intermediate | What is a partial backup? Which backup tools does Linux have? | Backup of selected files/folders only, not the whole system; tar, cpio, dump/restore, rsync | `tar -czf etc-backup.tar.gz /etc` | Verified |
| 40 | Intermediate | What is an inode? | Metadata record of a file (size, permissions, owner, group, links, timestamps, block pointers) — not the name or data | `ls -i file; stat file; df -i` | Updated |
| 41 | Intermediate | How do you manage services with systemd (systemctl)? | systemctl start/stop/restart/status/enable/disable; journalctl -u for logs | `systemctl status sshd` | Added - not in video |
| 42 | Intermediate | How do you schedule jobs with cron? | crontab -e; five time fields (min hour day month weekday) + command; at for one-time jobs | `crontab -e` | Added - not in video |
| 43 | Intermediate | How do you check which ports are listening and network connections? | ss -tulnp (modern replacement for netstat); ip a; ping; curl | `ss -tulnp` | Added - not in video |
| 44 | Intermediate | What does top show, and what is load average? | Live view of CPU, memory, processes; load average = runnable + waiting processes over 1, 5, 15 minutes | `top; uptime` | Added - not in video |
| 45 | Advanced | How do you reduce (shrink) the size of an LVM logical volume? | umount → e2fsck -f → resize2fs → lvreduce → mount (or lvreduce -r); ext4 only — XFS cannot shrink | `lvreduce -r -L 3G /dev/vg/lv` | Updated |
| 46 | Advanced | How can you run a Linux program in the background (and keep it running after logout or at server start)? | & for background; nohup cmd & ignores SIGHUP so it survives logout; for start at boot use a systemd service (or cron @reboot) | `nohup ./app.sh > app.log 2>&1 &` | Wrong in video |
| 47 | Advanced | Which daemon tracks events (logs) on a Linux system? | syslogd / rsyslogd (writes /var/log/\*); today also systemd-journald (journalctl) | `journalctl -xe; tail -f /var/log/messages` | Updated |
| 48 | Advanced | Which command sets a CPU-intensive job to use less CPU time? (nice and renice) | nice starts a process with a priority; renice changes a running one; range -20 (highest) to 19 (lowest), default 0 | `nice -n 10 cmd; renice -n 5 -p PID` | Updated |
| 49 | Advanced | What are shadow passwords and how are they enabled? | /etc/passwd (world-readable user info, password = x) + /etc/shadow (root-only password hashes and ageing); enable with pwconv | `pwconv; ls -l /etc/passwd /etc/shadow` | Updated |
| 50 | Advanced | Explain the Linux boot process. | BIOS/UEFI → boot loader (GRUB 2) → kernel + initramfs → systemd (PID 1) → targets/services → login | `systemd-analyze blame` | Added - not in video |
| 51 | Advanced | What is SELinux? | Mandatory access control in the kernel (RHEL); modes enforcing / permissive / disabled; labels/contexts | `getenforce; ls -Z` | Added - not in video |

## Part 1 — Beginner

### Q1. [Beginner] What is Linux, and what are its benefits?

*Source: Video Q1 · Status: **[Updated]***

**First, what is an operating system?** When you switch on a computer and read, write, browse or play a video, something must make the hardware do that — e.g. tell the processor you want to play an MP3. That is the **operating system**, and at its heart the **kernel**: the program that lets hardware and software talk to each other.

**Linux** is an operating system (strictly, a **kernel**) created by **Linus Torvalds**, the "father of Linux", when he was a computer science student. He had worked on Unix — proprietary software at that time — and wanted a system that is open to changes suggested by its users, so he wrote a new kernel **from scratch** (released in 1991).

**Benefits:**

| Benefit | Explanation |
|---|---|
| Free | No need to pay hundreds of dollars as for Windows |
| Open source | Anyone can read and modify the source code |
| Huge software choice | Millions of programs and applications, mostly free |
| Secure | A global community constantly improves security; each upgrade makes it more robust |
| Stable and reliable | The OS of choice for servers; a Linux server can run for years without a reboot |
| Widely used | Amazon, Facebook (Meta), Google run their servers on Linux |

> **Corrections:** the transcript says Linus "took a Linux kernel and developed it from scratch" — he **wrote** the Linux kernel from scratch (inspired by Unix and MINIX). The claim that "you no longer need an antivirus" is overstated: Linux is very secure, but servers still need patching, firewalls, SELinux/AppArmor and, in many companies, malware scanning (e.g. ClamAV, EDR tools).

### Q2. [Beginner] How is Linux different from Unix?

*Source: Video Q2 · Status: **[Verified]***

Linux is a **Unix clone**. The official kernel README says Linux is a Unix clone written from scratch by Linus Torvalds with help from hackers across the net. By the **POSIX** standard (Portable Operating System Interface), Linux behaves like Unix.

| Aspect | Linux | Unix |
|---|---|---|
| **Cost** | Free to download and distribute (magazines, books…); paid versions exist but are usually cheaper than Windows | Different flavours with different, vendor-specific costs |
| **Development & distribution** | Open-source development — code and features shared through communities; distributed by many vendors | Many flavours, originally from AT&T, plus commercial vendors and non-profits |
| **Manufacturer** | Kernel developed by the community, overseen by Linus Torvalds | Solaris (Oracle, from Sun), AIX (IBM), HP-UX (Hewlett Packard), macOS (Apple, Unix-certified) |

There are many more differences (licensing, hardware support, file systems…); these three are enough for an interview answer.

### Q3. [Beginner] What is the importance of the GNU project?

*Source: Video Q3 (+ audience question on POSIX) · Status: **[Verified]***

- Launched in **September 1983 by Richard M. Stallman** to create a **complete operating system that is free software** — open source and freely available to everyone. It started the **free software movement**.
- Main licence: **GNU GPL** (General Public License).
- **GNU** is a **recursive acronym: "GNU's Not Unix"**.
- Unix was very popular in the 1980s, so GNU was designed to be **compatible with Unix**, making it easy for people to move to it.
- The **GNU utilities** (bash, gcc, coreutils…) combined with the **Linux kernel** gave us the complete free OS — often called **GNU/Linux**.

**Audience question — is GNU POSIX-compatible?** Yes; Linux and Unix systems largely follow the POSIX standards.

### Q4. [Beginner] What is the Linux kernel?

*Source: Video Q4 · Status: **[Updated]***

The kernel is the **core (heart) of the operating system**. It is the lowest level of easily replaceable software that talks to the hardware. It connects all applications running in **user mode** to the physical hardware (CPU, memory, devices) and lets processes exchange information through **inter-process communication (IPC)**.

Technically, it **translates user commands into a language the hardware understands** — and the hardware's responses back. Picture it as layers: **applications on top → kernel in the middle → hardware at the bottom**; the kernel is the **mediator**.

Main jobs: process management, memory management, device drivers, file systems, networking, system calls.

> **Update:** the speaker said the kernel has "over 13 million lines of code" — that was the figure around 2010. Today the source tree is around **41–42 million lines** (Linux 7.4, November 2026), still one of the largest open-source projects in the world.

### Q5. [Beginner] What is a shell, and what is the Bash shell?

*Source: Video Q5 (+ audience question) · Status: **[Wrong in video]***

A **shell** is a user program / environment for interacting with the system — the **user interface** to the OS. It is a **command-language interpreter** that executes commands read from standard input (the keyboard) or from a file. The shell is **not part of the kernel**, but uses the kernel to run programs (create files, directories, etc.).

*Interpreter vs compiler:* an interpreter executes commands one by one as it reads them; a compiler translates the whole program first.

**Types of shells:** Bourne shell (`sh`), **Bash**, Korn shell (`ksh`), C shell (`csh`/`tcsh`), public-domain Korn shell (`pdksh`), Z shell (`zsh`).

**Bash = "Bourne-Again SHell"**, the default shell on most Linux distributions and the shell of the GNU project. Why default — handy features:

- **Command aliasing** — e.g. `alias c=clear`, then type `c` to clear the screen.
- **Command/file-name completion** with the **Tab** key.
- **Command history** — recall earlier commands with the **↑ / ↓** arrow keys.

See supported shells in **`/etc/shells`**; see your default shell with **`echo $SHELL`** (e.g. `/bin/bash`).

> **Wrong in video:** the speaker said Bash is "named after Stephen Born, its author". In fact **Stephen Bourne wrote the original Bourne shell (`sh`)**; **Bash was written by Brian Fox** for the GNU project (1989), and its name is a pun on "Bourne again". Also, aliases are **not** unique to Bash — `ksh`, `csh` and `zsh` support them too.

```bash
alias c=clear        # create an alias
c                    # now clears the screen
cat /etc/shells      # shells available
echo $SHELL          # default shell, e.g. /bin/bash
```

### Q6. [Beginner] What are the advantages of Linux being open source? Is every Linux distribution free?

*Source: Video Q8 (+ audience questions) · Status: **[Updated]***

Linux was one of the first open-source technologies; many programmers have contributed software that is completely open for any user — you can **download the source code and change it**. Some licences limit how you redistribute (e.g. you may change code but not sell it).

**Main advantages:**

- **Wide choice** — many distributions: Debian, Fedora, Ubuntu, Mint… free to download.
- **Security** — with the source open to everyone, security experts ("white-hat hackers") help find and fix flaws.

**Audience question — is every distro free?** Most are free. For **enterprise** distributions such as **Red Hat Enterprise Linux (RHEL)** you pay for a **subscription** — updates, certified builds and **support** — not for a Windows-style licence. The speaker quoted about **$369 per year** for basic support.

> **Update:** RHEL is sold as a subscription (prices vary by edition and support level — check Red Hat's site); a **free Red Hat Developer subscription** covers individual use on up to 16 systems. Free RHEL-compatible alternatives include **Rocky Linux** and **AlmaLinux**.

### Q7. [Beginner] What are the basic components of the Linux operating system?

*Source: Video Q9 · Status: **[Updated]***

| Component | Role |
|---|---|
| **Kernel** | Core part, responsible for all major OS activities; made of modules; talks directly to hardware and hides low-level hardware details from programs |
| **System libraries** | Special functions/programs through which applications and system utilities use kernel features; they implement most OS functionality without needing kernel-level access rights. Like **.dll** files on Windows; on Linux they are shared libraries (`.so`) in **`/lib`, `/usr/lib`** (e.g. `glibc`) |
| **System utilities** | Programs that do specialised management tasks (e.g. `ls`, `cp`, `ps`, `useradd`) |

Many answers also add the **shell** (user interface) and **applications** on top.

> **Note:** the speaker named the three components but only explained the first two; "system utilities" is completed here.

### Q8. [Beginner] Explain the functionality of the root user.

*Source: Video Q12 · Status: **[Verified]***

In computing, the **superuser** is a special account for system administration — called **root** on Unix-like systems, **Administrator** on Windows (also admin/supervisor elsewhere).

Root (UID 0) has **all rights and permissions to all files and programs**. It can do things a normal user cannot — e.g. **change file ownership** and **bind to network ports below 1024**. The root account is created by default whenever Linux is installed; root's prompt is **`#`**, normal users get **`$`**.

Best practice today: don't log in as root directly; use **`sudo`** for admin tasks.

### Q9. [Beginner] What is CLI and what is GUI?

*Source: Video Q13 (+ audience question) · Status: **[Verified]***

| CLI (Command Line Interface) | GUI (Graphical User Interface) |
|---|---|
| Console / text-based; the user types commands to operate software or devices | Graphical; the user interacts through icons, windows and menus |
| **Multiple steps can be done with a single command** (and scripted) | Easier for beginners, but repetitive tasks take many clicks |

Linux is mainly a **command-oriented** OS — servers usually have no GUI — but you can also create folders etc. in the graphical mode if it is installed.

### Q10. [Beginner] What are the basic file and directory permissions in Linux?

*Source: Video Q20 · Status: **[Verified]***

Three permissions, for three classes — **user (owner), group, others**:

| Permission | On a file | On a directory | Value |
|---|---|---|---|
| **Read (r)** | Read the file | List the contents | 4 |
| **Write (w)** | Change the file | Create/delete files inside | 2 |
| **Execute (x)** | Run the file as a program | Enter it (`cd`) and look up files inside | 1 |

They can be combined: `rwx`, `rw-`, `r-x`… As an administrator you change them as required.

### Q11. [Beginner] Which type of files are prefixed with a dot?

*Source: Video Q25 · Status: **[Verified]***

Any file or directory whose name **starts with a dot (`.`)** is **hidden** (e.g. `.bashrc`, `.cache`). `ls` doesn't show them; use **`ls -a`**. Many are **configuration files** with important settings — e.g. `.bashrc` holds the user's aliases.

> **Correction:** "cat -rc" in the transcript → **`cat .bashrc`**.

### Q12. [Beginner] What does a nameless (empty) directory represent?

*Source: Video Q27 · Status: **[Verified]***

The empty directory name serves as the **nameless base of the Linux file system** — the **root directory `/`**. Every other directory, file, drive and device is attached (mounted) under it.

### Q13. [Beginner] How do you create folders and files, and what are the ways to view a file's contents?

*Source: Video Q28, Q29 · Status: **[Verified]***

- **Directory (folder):** `mkdir` (`mkdir -p a/b/c` creates parents too).
- **Files:** `touch file` (empty), `cat > file` (type text, end with Ctrl+D), `echo "text" > file`, or editors — line/screen editors (`vi`, `vim`, `nano`, `pico`) or graphical ones (`gedit`, `nedit`).
- **View contents:** `cat`, `less`, `more`, `head`, `tail` (`tail -f` to follow logs), or open in `vi`/`vim`/`nano`/`gedit`.

> **Correction:** "pco" in the transcript → **pico**.

```bash
mkdir project
touch notes.txt
cat > hello.txt      # type text, then Ctrl+D
less /var/log/messages
tail -f /var/log/messages
```

### Q14. [Beginner] What are environment variables?

*Source: Video Q30 · Status: **[Verified]***

Environment variables are **global settings that control the behaviour of the shell** and of programs and processes. They pass information (e.g. where software is installed) into processes started from the shell. **Shell variables** stay only inside the shell where they were set; **exported** variables become environment variables for child processes.

Types: **system variables** (set by the OS) and **user-defined variables**.

| Example | Meaning |
|---|---|
| `PATH` | Directories searched for commands/executables |
| `HOME` | Home directory (for root: `/root`) |
| `SHELL` | Default shell |

Commands: `env` / `printenv` (list), `echo $VAR`, `export VAR=value`; make permanent in `~/.bashrc` or `/etc/profile`.

### Q15. [Beginner] What is the functionality of the Tab key in the CLI?

*Source: Video Q31 · Status: **[Verified]***

A Bash feature: type a few letters and press **Tab** to **auto-complete a command, file name or directory name**. Example: `cat ana<Tab>` completes to `cat anaconda-ks.cfg`. If several matches exist, press Tab twice to **list all possibilities** — e.g. `c<Tab><Tab>` showed 162 commands starting with "c" on the speaker's system; `ca<Tab><Tab>` shows `cat`, `cal`…

> **Correction:** "anaconda-case.cfg" → **`anaconda-ks.cfg`** (the Kickstart file created by the installer); "calendar" → the command is **`cal`**.

### Q16. [Beginner] How do you insert comments in the command line or in a config file / script?

*Source: Video Q35 · Status: **[Verified]***

Put a **hash `#`** before the comment text. Everything after `#` on that line is ignored. Look at any configuration file (e.g. `/etc/profile`) — lines starting with `#` are **commented**, the rest are **uncommented** (active).

> **Correction:** "/etc/grep.conf" in the transcript is unclear; `/etc/profile` (also mentioned) is a good example.

### Q17. [Beginner] What is the maximum length of a file name and path in Linux?

*Source: Video Q24 · Status: **[Verified]***

- **File name:** up to **255 characters** (strictly 255 **bytes**) on most file systems such as ext3, ext4, XFS.
- **Full path:** up to **4096** characters (bytes).

Check with `getconf NAME_MAX /` and `getconf PATH_MAX /`.

### Q18. [Beginner] What is the Linux Filesystem Hierarchy Standard (main directories)?

*Source: Added (not in video) · Status: **[Added - not in video]***

There is **one root `/`**; everything (including other disks and logical volumes) is mounted under it — as the speaker told an audience member, a new logical volume does not get its own root.

| Directory | Contains |
|---|---|
| `/bin`, `/sbin` | Essential user / admin commands (now usually links into `/usr`) |
| `/boot` | Kernel and boot loader files |
| `/dev` | Device files (`/dev/sda`, `/dev/null`) |
| `/etc` | System configuration files |
| `/home` | Users' home directories (`/root` for root) |
| `/lib`, `/usr/lib` | Shared libraries, kernel modules |
| `/proc`, `/sys` | Virtual files with kernel and process information |
| `/tmp` | Temporary files |
| `/usr` | Installed programs and data |
| `/var` | Variable data — logs (`/var/log`), spool, caches |
| `/mnt`, `/media` | Mount points for temporary / removable media |
| `/opt` | Optional third-party software |

### Q19. [Beginner] How do you install and manage software packages in Linux?

*Source: Added (not in video) · Status: **[Added - not in video]***

| Family | High-level tool | Low-level tool | Package |
|---|---|---|---|
| RHEL, Rocky, AlmaLinux, Fedora | **`dnf`** (old: `yum`) | `rpm` | `.rpm` |
| Debian, Ubuntu, Mint | **`apt`** | `dpkg` | `.deb` |

High-level tools download packages from **repositories** and resolve dependencies automatically.

```bash
# RHEL family
sudo dnf install httpd
sudo dnf update
rpm -qa | grep httpd
# Debian / Ubuntu
sudo apt update && sudo apt install nginx
dpkg -l | grep nginx
```


## Part 2 — Intermediate

### Q20. [Intermediate] What are daemons? How is a daemon different from a normal process?

*Source: Video Q6 · Status: **[Updated]***

A **daemon** is a **service process that runs in the background**, usually started when the OS boots, and provides functions that may not be available in the base OS. Its job is to **listen for service requests and act on them**; after serving a request it waits for the next one.

- A daemon has **no controlling terminal** — in `ps -ef` its **TTY column shows `?`**. That shows it was started by the system, not by a user at a terminal.
- Daemon names usually **end in "d"**: `sshd`, `crond`, `httpd`, `rsyslogd`, `systemd`, `kthreadd`.
- Typical example: a **mail daemon** runs in the background checking for new mail and notifies you.
- Daemons tend to live long, are often owned by root, and do something useful.

**Daemon vs process:** every daemon is a process, but a normal process is usually started by a user and attached to a terminal; a daemon runs detached in the background as a service.

> **Correction:** "kthreadd.d" → **`kthreadd`**; "male demon" → **mail daemon**. Today daemons are managed by **systemd** (`systemctl status sshd`).

### Q21. [Intermediate] What is LILO? What is used today instead?

*Source: Video Q7 · Status: **[Updated]***

**LILO = LInux LOader**, an old **boot loader** (bootstrap program) for Linux. It **finds the Linux kernel, loads it (and supporting files) into memory and starts it**. It can also boot other operating systems, and it is customisable through **`/etc/lilo.conf`**.

**LILO is no longer used.** The default boot loader today is **GRUB 2** (**GRand Unified Bootloader**, version 2). On UEFI systems the firmware starts GRUB 2 (or sometimes systemd-boot).

> **Correction:** the speaker said LILO "loads the PC BIOS into main memory". It's the other way round: the **BIOS/firmware loads the boot loader**, and the boot loader loads the kernel. Also "GRAD unified boot loader" → **GRand Unified Bootloader**.

### Q22. [Intermediate] As a Linux admin, how do you check memory and CPU statistics?

*Source: Video Q10, Q14, Q41 (+ audience question on monitoring) · Status: **[Updated]***

In interviews expect both theory and **practical** questions, so practise these commands.

**Memory:**

- **`free -m`** (megabytes), **`free -g`** (gigabytes), **`free -h`** (human-readable). Speaker's demo: ~9,838 MB total, 651 MB used, 8,714 MB free.
- **`cat /proc/meminfo`** — full memory details (total, free, available…).

**Virtual memory:**

- **`vmstat`** shows processes, memory, swap, I/O, system (interrupts) and CPU activity. `vmstat -a` adds active/inactive memory.
- **`vmstat 2 6`** — every 2 seconds, 6 times, then stops. **`vmstat -t 1 5`** — adds a timestamp.

**CPU:**

- **`sar`** (System Activity Report) — used by every admin to watch day-to-day activity. **`sar -u`** shows CPU usage collected today; **`sar -u 1 3`** shows it live (every 1 s, 3 times). **`sar -r 1 3`** shows memory free/used and % used.
- Also `top` / `htop`, `mpstat`, `uptime` (load average).

**Audience question — monitoring tools:** every system in the network is watched by a monitoring tool such as **Nagios**. You set **thresholds** (e.g. alert everyone if CPU > 80%). The Nagios server runs centrally; clients run **NRPE** (Nagios Remote Plugin Executor), which reports back.

> **Updates:** `sar` needs the **`sysstat`** package installed and its collection service enabled. "free -g … in megabytes" was a slip — `-g` is gigabytes; "free -n" → **`free -m`**. NRPE is now deprecated in favour of **NCPA**; modern stacks also use **Prometheus + Grafana** or Zabbix. ("Kloon" in the transcript is [unclear].)

```bash
free -h
cat /proc/meminfo | head
vmstat 2 6
vmstat -t 1 5
sar -u 1 3        # CPU
sar -r 1 3        # memory
```

### Q23. [Intermediate] What is swap space, and what is the typical swap size?

*Source: Video Q15 · Status: **[Updated]***

**Swap** is disk space used **when physical RAM is full**: inactive memory pages are moved from RAM to swap. It helps machines with little RAM, but it is **not a replacement for more RAM** — disk is much slower than RAM.

**Speaker's rule (old):** swap = **2 × RAM**, or at least equal to RAM; swap mainly needed on desktops/laptops, not on servers with lots of RAM.

**Current Red Hat guidance (minimum):**

| RAM | Recommended swap | If hibernation is needed |
|---|---|---|
| ≤ 2 GB | 2 × RAM | 3 × RAM |
| 2–8 GB | = RAM | 2 × RAM |
| 8–64 GB | at least 4 GB | 1.5 × RAM |
| > 64 GB | at least 4 GB | hibernation not recommended |

> **Update:** the "twice the RAM" rule is outdated. Red Hat now says the right size depends on the **system's memory workload**, not RAM alone. Servers still usually keep a small swap as a safety net; some platforms (e.g. many Kubernetes nodes) run with swap off.

### Q24. [Intermediate] How do you access partitions, and how are hard drives and floppy drives named in Linux?

*Source: Video Q16, Q17 · Status: **[Updated]***

List disks and partitions with **`fdisk -l`** (or **`lsblk`**). Devices live under **`/dev`**:

| Device type | Name | Partitions |
|---|---|---|
| SCSI / SATA / SAS / USB disks | `/dev/sda`, `/dev/sdb`, … | `/dev/sda1`, `/dev/sda2`, … |
| Old IDE (PATA) disks | `/dev/hda`, `/dev/hdb` | `/dev/hda1` … |
| NVMe SSDs | `/dev/nvme0n1` | `/dev/nvme0n1p1` … |
| Virtual (KVM virtio) disks | `/dev/vda` | `/dev/vda1` … |
| Floppy drives | `/dev/fd0`, `/dev/fd1` | — |

The speaker's system had two disks, `/dev/sda` and `/dev/sdb`, with partitions `sda1` … `sda13`. Nobody uses floppies now, but the question still comes up.

> **Correction:** the speaker first said IDE disks are `/dev/sda` — IDE disks are **`/dev/hda`** (H for IDE, S for SCSI/SAS). "sdeb" → **sdb**. Modern kernels show even SATA/IDE disks as `sd*`; NVMe and virtio names were added here because they are common today.

### Q25. [Intermediate] How are serial (communication) ports and printer ports named in Linux?

*Source: Video Q18, Q19 · Status: **[Updated]***

| Port | Linux name | Windows equivalent |
|---|---|---|
| Serial / communication ports | **`/dev/ttyS0`**, `/dev/ttyS1`, … | COM1, COM2 |
| USB-serial adapters | `/dev/ttyUSB0` | — |
| Parallel printer ports | **`/dev/lp0`**, `/dev/lp1`, `/dev/lp2` | LPT1… |
| USB printers | `/dev/usb/lp0` | — |

> **Correction:** the transcript says "/dev/td5s0" — it is **`/dev/ttyS0`** (`ls -l /dev/ttyS*`).

### Q26. [Intermediate] How do you change permissions and ownership in Linux?

*Source: Video Q21 (+ audience question on chmod 700) · Status: **[Wrong in video]***

**`chmod`** changes permissions of files and directories, in two modes:

| Mode | Uses | Examples |
|---|---|---|
| **Symbolic** | Letters: who = **u**ser, **g**roup, **o**thers, **a**ll; operator **+** add, **−** remove, **=** set exactly; permission **r w x** | `chmod u+x file`, `chmod g-w file`, `chmod o=r file` |
| **Absolute (numeric/octal)** | Numbers: **r = 4, w = 2, x = 1**, added per class | `chmod 755 file`, `chmod 644 file` |

**Audience example — `chmod 700`:** 7 (4+2+1 = rwx) for the owner, 0 (none) for the group, 0 (none) for others.

**Ownership:** **`chown`** changes the owner (and group: `chown user:group file`); **`chgrp`** changes the group. Add `-R` for directories recursively.

> **Wrong in video:** the speaker first said "symbolic mode uses numbers and absolute mode uses characters". It is the opposite — **symbolic = letters (r, w, x)**, **absolute = numbers (755, 644)** — as he later said correctly.

```bash
chmod u+x deploy.sh        # add execute for owner
chmod 644 notes.txt        # rw-r--r--
chmod 700 private/         # rwx------
chown -R alice:devs /srv/app
chgrp devs report.txt
```

### Q27. [Intermediate] What are symbolic (soft) links?

*Source: Video Q22 · Status: **[Updated]***

Linux has two kinds of links: **symbolic (soft)** and **hard**. A symbolic link is like a **Windows shortcut** — a special file that **points to another file's path**, giving quick access without navigating through many directories. **It does not contain the data**; the data stays in the target file.

**Demo:** the NIC config file `/etc/sysconfig/network-scripts/ifcfg-enp0s3` has a long path. Create a shortcut: `ln -s <that path> /ifcfg`. Now `cat /ifcfg` shows the same content; `ls -l /ifcfg` shows it **points to** the target.

**Properties:**

- **Different inode number** from the target, its own (`lrwxrwxrwx`) permissions and its own small size (the length of the path).
- Can point to **files and directories**.
- Can **cross file systems/partitions**.
- If the target is deleted or moved, the link **breaks** (dangling link).

> **Correction:** the speaker said both files have "the same content" — reading the link shows the target's content, but the link itself only stores the target path. "ifcfg-emp0s3" → **ifcfg-enp0s3**. Note: on RHEL 9+ network settings are stored by NetworkManager in `/etc/NetworkManager/system-connections/` instead of `ifcfg` files.

```bash
ln -s /etc/sysconfig/network-scripts/ifcfg-enp0s3 /ifcfg
ls -l /ifcfg      # lrwxrwxrwx ... /ifcfg -> /etc/sysconfig/...
cat /ifcfg
```

### Q28. [Intermediate] What are hard links, and how do they differ from soft links?

*Source: Video Q23 · Status: **[Verified]***

A **hard link** is a **directory entry that associates a name with a file (inode)** on a file system. Every file has at least one hard link (its original name); a hard link adds another name for the **same inode and same data**.

| | Soft (symbolic) link | Hard link |
|---|---|---|
| Command | `ln -s target link` | `ln target link` |
| Inode | Different | **Same** as the original |
| Directories | Yes | **No — files only** |
| Across file systems/partitions | Yes | **No — same file system only** |
| Original deleted | Link breaks | Data still available through the hard link |

### Q29. [Intermediate] What is redirection in Linux? (and how is it different from a pipe?)

*Source: Video Q32 · Status: **[Wrong in video]***

**Redirection** sends a command's input or output **to or from a file** instead of the screen/keyboard.

**Example:** `w` shows who is logged in, uptime, load average, terminals, login time, idle, JCPU/PCPU and what each user is running. To send this report to your manager, save it: **`w > log`**, then `cat log`.

| Symbol | Meaning |
|---|---|
| `>` | Write output to a file (**overwrites** it) |
| `>>` | **Append** output to the end of a file |
| `<` | Take input from a file |
| `2>` | Redirect error messages |
| `&>` | Redirect output and errors |

`cat file1 file2 > file3` puts the contents of file1 and file2 into file3 (file3 is overwritten if it exists; use `>>` to append).

> **Wrong in video:** the speaker defined redirection as "passing the output of one operation as input to another operation". That describes a **pipe (`|`)**, e.g. `ps aux | grep sshd`. Redirection (`>`, `>>`, `<`) connects a command to a **file**.

```bash
w > log                     # save report
cat file1 file2 > file3     # overwrite file3
echo "done" >> file3        # append
sort < names.txt            # input from file
find / -name x 2>/dev/null  # hide errors
ps aux | grep sshd          # pipe (not redirection)
```

### Q30. [Intermediate] What is grep?

*Source: Video Q33 · Status: **[Verified]***

`grep` **searches for a string (word) or pattern in a text file** and prints matching lines. It supports **pattern (regular-expression) searches** through options.

| Example | Result |
|---|---|
| `grep sd testing` | Lines containing "sd" in the file `testing` |
| `grep -n sd testing` | With line numbers (speaker: line 17) |
| `grep -c sd testing` | Count of matching lines (speaker: 1) |
| `grep -i word file` | Ignore upper/lower case |
| `grep -r word /etc` | Search recursively in a directory |
| `grep -v word file` | Lines that do **not** match |
| `grep -E 'err|fail' file` | Extended regex (either word) |

### Q31. [Intermediate] How do you terminate an ongoing process?

*Source: Video Q34 · Status: **[Updated]***

Every process has a **PID** (process ID). Use **`kill <PID>`** — it sends **SIGTERM (15)** asking the process to exit cleanly; **`kill -9 <PID>`** sends **SIGKILL**, which forces it. To use the **process name**, use **`pkill name`** or **`killall name`**. Find PIDs with `ps -ef | grep name` or `pgrep name`.

> **Correction:** the speaker said "`kill 0` terminates all processes at once — don't run it on production". In fact `kill 0` sends the signal to **all processes in your current process group** (e.g. your shell's jobs), not to every process on the system. (`kill -9 -1` kills every process you are allowed to — truly dangerous.) Also, plain `kill` needs a PID; for names use `pkill`/`killall`.

### Q32. [Intermediate] Can you run several commands in a single command line? How?

*Source: Video Q36 · Status: **[Updated]***

Yes — **command chaining**. Separate commands with a **semicolon `;`** and they run one after another.

**Demo:** create a directory, go into it, create files `j`, `k`, `l`:
`mkdir dir1; cd dir1; touch j k l`

| Operator | Runs the next command… |
|---|---|
| `;` | Always |
| `&&` | Only if the previous one **succeeded** |
| `\|\|` | Only if the previous one **failed** |

> **Added:** `&&` is safer in scripts — `mkdir dir1 && cd dir1` won't try to `cd` if `mkdir` failed.

### Q33. [Intermediate] Write a command to display all .txt files along with their permissions.

*Source: Video Q37 · Status: **[Verified]***

Use the **wildcard `*`**: **`ls -al *.txt`** lists every file ending in `.txt` with its permissions, owner, size and date (e.g. `gita.txt`, `report.txt`).

> **Correction:** "ls -al start.txt" in the transcript → **`ls -al *.txt`** ("star" = `*`).

### Q34. [Intermediate] Write a command that finds all .txt files containing the string "edureka".

*Source: Video Q38 · Status: **[Updated]***

Combine commands: **`find`** lists all `.txt` files, and **`xargs`** passes them to **`grep -i`**, which searches for "edureka" (ignoring case):

`find / -name "*.txt" | xargs grep -i edureka`

Safer and simpler alternatives (handle spaces in file names, show only file names):

```bash
find / -type f -name "*.txt" -print0 | xargs -0 grep -il edureka
find / -type f -name "*.txt" -exec grep -il edureka {} +
grep -ril --include='*.txt' edureka /
```

### Q35. [Intermediate] How do you find the status of a process? (process states)

*Source: Video Q39 · Status: **[Updated]***

Run **`ps aux`** and look at the **STAT** column:

| Code | Meaning |
|---|---|
| **R** | Running (or runnable) |
| **S** | Interruptible sleep — waiting for an event |
| **D** | Uninterruptible sleep — usually waiting for I/O to complete |
| **Z** | **Zombie (defunct)** — finished but not yet reaped by its parent |
| **T** | Stopped — e.g. by a job-control signal |
| `<` | High priority |
| `N` | Low priority (nice) |
| `L` | Has pages **locked** in memory |
| `s` | Session leader |
| `+` | In the foreground process group |

> **Correction:** "L … pages logged into memory" → pages **locked** into memory. `s` and `+` were added here.

### Q36. [Intermediate] What is the command to calculate the size of a folder?

*Source: Video Q40 · Status: **[Verified]***

**`du -sh <directory>`** — `du` = **disk usage**, `-s` = summary (total only), `-h` = human-readable. Example: `du -sh /boot` → about 135 MB on the speaker's system. To see free/used space of **whole file systems**, use **`df -h`**.

> **Correction:** the speaker called `du` "directory usage" — it stands for **disk usage**.

### Q37. [Intermediate] How do you log in as root from the terminal?

*Source: Video Q42 · Status: **[Verified]***

From a normal user (e.g. `edureka`):

- **`su -`** — switch to root; asks for **root's password**. `su` = **substitute (switch) user**; `-` loads root's full login environment.
- **`sudo su -`** or **`sudo -i`** — asks for **your own** password; works only if your user is allowed in **sudoers** (e.g. member of the `wheel`/`sudo` group).

The prompt changes from **`$`** (normal user) to **`#`** (superuser).

### Q38. [Intermediate] What is a virtual desktop?

*Source: Video Q26 · Status: **[Updated]***

**Speaker's answer (desktop virtualisation / VDI):** when a user's desktop environment — icons, wallpaper, windows, folders, toolbars — is **stored on a remote server instead of the local PC**, it is a virtual desktop. Desktop-virtualisation software separates the physical machine from the software and presents an isolated OS to the user. Tools: Microsoft Virtual PC, VMware Workstation, Parallels Desktop for Mac (today also VMware Horizon, Citrix, Azure Virtual Desktop, Amazon WorkSpaces).

**Benefits:** cost savings (resources shared and allocated as needed), efficient use of resources and energy, better data integrity (central backups), central administration.

> **Note:** in many Linux interviews "virtual desktop" means the **multiple workspaces** feature of Linux desktops (GNOME, KDE): several desktop screens you switch between to organise many open windows, instead of stacking them on one screen. Mention both meanings.

### Q39. [Intermediate] What is a partial backup? Which backup tools does Linux have?

*Source: Video Q45 · Status: **[Verified]***

A **partial backup** backs up **only selected files and folders**, not the complete operating system or file system.

Linux backup tools: **`tar`**, **`cpio`**, **`dump` / `restore`** — for a full file-system backup or for selected files and folders. **`rsync`** is also widely used today.

```bash
tar -czf etc-backup.tar.gz /etc           # partial backup of /etc
tar -xzf etc-backup.tar.gz -C /restore    # restore
rsync -av /home/ /backup/home/
```

### Q40. [Intermediate] What is an inode?

*Source: Video Q46 · Status: **[Updated]***

A file has two parts: the **contents**, stored in **data blocks**, and the **information about the file (metadata)**, stored in the **inode**.

**An inode stores:** file size, permissions (mode), user owner (UID), group owner (GID), link count, timestamps (last accessed, modified, changed), device ID, and pointers to the data blocks. Each inode has an **inode number** in the file system's inode table.

Commands: **`ls -i`** (inode number), **`stat file`** (all inode details), **`df -i`** (free inodes — a disk can be "full" when inodes run out even if space remains).

> **Note added:** the inode does **not** store the **file name** — names live in directory entries, which is why hard links (several names, one inode) are possible.

### Q41. [Intermediate] How do you manage services with systemd (systemctl)?

*Source: Added (not in video) · Status: **[Added - not in video]***

**systemd** is the init system (PID 1) on modern Linux; it starts and manages daemons as **units**. Use **`systemctl`**:

| Command | Does |
|---|---|
| `systemctl start httpd` | Start now |
| `systemctl stop httpd` | Stop now |
| `systemctl restart httpd` | Restart |
| `systemctl status httpd` | Show state and recent logs |
| `systemctl enable --now httpd` | Start at boot (and now) |
| `systemctl disable httpd` | Don't start at boot |
| `systemctl list-units --type=service` | List services |
| `journalctl -u httpd` | Logs of the service |

### Q42. [Intermediate] How do you schedule jobs with cron?

*Source: Added (not in video) · Status: **[Added - not in video]***

**cron** (daemon `crond`) runs commands on a schedule. Edit your jobs with **`crontab -e`**, list with `crontab -l`. Each line: **minute hour day-of-month month day-of-week command**.

| Line | Runs |
|---|---|
| `0 2 * * * /opt/backup.sh` | Every day at 02:00 |
| `*/5 * * * * /opt/check.sh` | Every 5 minutes |
| `0 9 * * 1-5 /opt/report.sh` | Weekdays at 09:00 |
| `@reboot /opt/start.sh` | Once at every boot |

For one-time jobs use **`at`**; systemd **timers** are the modern alternative.

### Q43. [Intermediate] How do you check which ports are listening and network connections?

*Source: Added (not in video) · Status: **[Added - not in video]***

| Command | Shows |
|---|---|
| **`ss -tulnp`** | Listening **T**CP/**U**DP ports, **n**umeric, with **p**rocess (replaces `netstat -tulnp`) |
| `ss -tan` | All TCP connections |
| `ip a` / `ip r` | IP addresses / routes (replaces `ifconfig` / `route`) |
| `ping host` | Reachability |
| `curl -I http://host` | Test a web service |
| `nc -zv host 22` | Test if a port is open |

### Q44. [Intermediate] What does top show, and what is load average?

*Source: Added (not in video) · Status: **[Added - not in video]***

**`top`** (or `htop`) gives a **live view** of CPU usage, memory, swap and the busiest processes (PID, user, %CPU, %MEM). Keys: `P` sort by CPU, `M` by memory, `k` kill, `q` quit.

**Load average** (shown by `top`, `uptime`, `w`) is the average number of processes **running or waiting** (for CPU or uninterruptible I/O) over the last **1, 5 and 15 minutes**. Compare it with the number of CPU cores (`nproc`): on a 4-core server, a load of about 4 means fully busy; much higher means processes are waiting.


## Part 3 — Advanced

### Q45. [Advanced] How do you reduce (shrink) the size of an LVM logical volume?

*Source: Video Q11 (+ audience questions on ext4 and root) · Status: **[Updated]***

**Why LVM:** a partition made with **`fdisk`** has a fixed size and is hard to change later. **LVM (Logical Volume Manager)** lets you **grow or shrink** logical volumes flexibly.

**Scenario (speaker's demo):** `df -hT` shows a logical volume (ext4, about 5 GB) mounted on `/lvm`. Other file systems are short of space, so shrink it to **3 GB** and give 2 GB to others.

**5 steps (offline — you cannot shrink ext4 while mounted):**

| # | Step | Command |
|---|---|---|
| 1 | Unmount | `umount /lvm` |
| 2 | Check the file system (mandatory) | `e2fsck -f /dev/vg/lv` |
| 3 | Shrink the file system first | `resize2fs /dev/vg/lv 3G` |
| 4 | Shrink the logical volume | `lvreduce -L 3G /dev/vg/lv` |
| 5 | Mount again and verify | `mount /dev/vg/lv /lvm` ; `df -hT` |

**Audience questions:**

- *Is ext4 a partition?* No — after creating a partition/LV you **make a file system** on it. ext3/ext4 are Linux file systems (like NTFS on Windows); **XFS is the default on RHEL 7 and later**.
- *Does the new LV get its own root?* No — there is **one root `/`**; LVs are mounted under it (e.g. `/lvm`).

> **Updates (very important):**
> - **XFS cannot be shrunk at all** — it can only be grown with `xfs_growfs`. On RHEL (XFS by default) you must back up, recreate a smaller LV/file system, and restore. The shrink steps above work for **ext2/3/4** only.
> - Never make the LV **smaller than the file system** — always shrink the file system first (or the same size), or data is lost.
> - Modern shortcut: **`lvreduce -r -L 3G /dev/vg/lv`** (`-r` = `--resizefs`) checks and resizes the file system and the LV together.
> - Growing is online: `lvextend -r -L +2G /dev/vg/otherlv`.
> - Partitions can be resized with `parted`/`growpart`, but less flexibly than LVM.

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

> **Interview tip:** Always say "file system first, then the LV" when shrinking — and mention that XFS can't be shrunk. Interviewers often check exactly these two points.

### Q46. [Advanced] How can you run a Linux program in the background (and keep it running after logout or at server start)?

*Source: Video Q43 · Status: **[Wrong in video]***

- **`command &`** runs a program **in the background** of your shell (`jobs`, `fg`, `bg` to manage).
- **`nohup command &`** — **nohup = "no hang-up"**: the program **ignores the SIGHUP signal**, so it **keeps running after you log out**. Output goes to `nohup.out` unless redirected.
- For a program that must **start automatically when the server boots**, create a **systemd service** (`systemctl enable`) — or use `cron @reboot`. Tools like `screen`/`tmux` keep interactive sessions alive.

> **Wrong in video:** the speaker said "any process which receives the nohup signal will be terminated when you log out". It is the opposite — normally the **SIGHUP** sent at logout kills the process; **`nohup` makes it ignore SIGHUP so it survives logout**. Also `nohup` alone does not put a process in the background — add **`&`**.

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

### Q47. [Advanced] Which daemon tracks events (logs) on a Linux system?

*Source: Video Q44 · Status: **[Updated]***

**`syslogd`** — today usually **`rsyslogd`** (rsyslog) — collects and records system events in log files under **`/var/log`** (e.g. `/var/log/messages` on RHEL, `/var/log/syslog` on Ubuntu, `/var/log/secure` for logins).

> **Update:** on systemd systems **`systemd-journald`** also records all events in the **journal**; read it with **`journalctl`** (`journalctl -u sshd`, `journalctl -xe`, `journalctl -f`). rsyslog often runs alongside it.

### Q48. [Advanced] Which command sets a CPU-intensive job to use less CPU time? (nice and renice)

*Source: Video Q47 · Status: **[Updated]***

Use **`nice`** and **`renice`** to set process priority:

- **`nice`** — **starts** a process with a chosen scheduling priority.
- **`renice`** — **changes** the priority of a **running** process.

**Nice value range: −20 to 19** (remember this). **−20 = highest priority** (more CPU), **19 = lowest priority** (less CPU). Every process starts with **0** by default. To make a CPU-heavy job use less CPU, give it a **higher** nice value (e.g. 10 or 19).

**Demo:** `cat > file1` runs with nice 0 (seen with `ps -fl`, NI column). `nice -10 cat > file1` → NI = **10** (lower priority). `nice --10 cat > file1` → NI = **−10** (higher priority). The first dash is the option, the second is the minus sign — **`nice -n -10`** is clearer.

For a running process: **`renice -n 5 -p <PID>`**.

> **Note added:** only **root** can set **negative** nice values (raise priority) or lower an existing nice value; normal users can only make their jobs "nicer" (lower priority).

```bash
nice -n 10 ./backup.sh        # start with low priority
sudo nice -n -10 ./urgent.sh  # start with high priority (root only)
renice -n 15 -p 4321          # lower priority of running PID 4321
ps -o pid,ni,cmd -p 4321
```

### Q49. [Advanced] What are shadow passwords and how are they enabled?

*Source: Video Q48 · Status: **[Updated]***

Shadow passwords improve security. In **old** Unix/Linux, everything — users **and** their passwords — was in **`/etc/passwd`**, which **everyone can read** (`-rw-r--r--`). That is unsafe.

With shadow passwords there are **two database files**:

| File | Contains | Permissions |
|---|---|---|
| **`/etc/passwd`** | User info (name, UID, GID, home, shell); password field replaced by **`x`** | Readable by all |
| **`/etc/shadow`** | **Password hashes** plus **password ageing** — when it was changed, when it expires, warning days | **Root only** |

**Enable / convert:** the command **`pwconv`** moves passwords from `/etc/passwd` to `/etc/shadow` (`pwunconv` reverses it). Shadow passwords are the default on all modern distributions — essential on multi-user systems. View ageing with `chage -l user`.

> **Corrections:** "/etc/password" → **`/etc/passwd`**; "password convert" → **`pwconv`**. Passwords are stored as one-way **hashes** (SHA-512 or yescrypt), not "encrypted". On RHEL `/etc/shadow` has mode `----------` (only root can access it through its privileges); on Ubuntu it is `-rw-r-----` root:shadow.

### Q50. [Advanced] Explain the Linux boot process.

*Source: Added (not in video) · Status: **[Added - not in video]***

1. **BIOS / UEFI firmware** — power-on self-test (POST), finds the boot device.
2. **Boot loader — GRUB 2** (formerly LILO) — shows the menu, loads the **kernel** and **initramfs** into memory.
3. **Kernel** — initialises hardware and drivers, mounts the initramfs, then the real root file system.
4. **systemd (PID 1)** — the first process; starts services according to the **default target** (`multi-user.target` = text mode, `graphical.target` = GUI). (Old systems used SysV init and runlevels.)
5. **Login prompt / display manager.**

Useful: `systemctl get-default`, `systemd-analyze blame` (slow services), `journalctl -b` (logs of this boot).

### Q51. [Advanced] What is SELinux?

*Source: Added (not in video) · Status: **[Added - not in video]***

**SELinux (Security-Enhanced Linux)** adds **mandatory access control** on top of normal rwx permissions: every process and file has a **security label (context)**, and policy decides what each process may access — so even a hacked root-run web server is limited. Default on RHEL family (Ubuntu uses **AppArmor**).

| Mode | Meaning |
|---|---|
| **Enforcing** | Policy enforced, violations blocked and logged |
| **Permissive** | Not blocked, only logged (for troubleshooting) |
| **Disabled** | Off |

Commands: `getenforce`, `setenforce 0/1` (temporary), `/etc/selinux/config` (permanent), `ls -Z` (file contexts), `restorecon -Rv /path` (fix labels), `ausearch -m avc` (denials).


## Important sayings

| # | Speaker | Saying |
|---|---|---|
| 1 | Bhaskar Reddy | "Linux is completely a command-oriented operating system — expect theory and practical questions." |
| 2 | Bhaskar Reddy | "Kernel is nothing but the core, the heart of any operating system." |
| 3 | Bhaskar Reddy | "Please remember, shell is exactly called a user interface." |
| 4 | Bhaskar Reddy | "Online shrinking is not possible — first you need to unmount the logical volume." |
| 5 | Bhaskar Reddy | "Please remember, a symbolic link does not contain the data." |
| 6 | Bhaskar Reddy | "The nice value ranges from −20 to 19 — keep this in mind, this is very important." |

## References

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

## Validation table

Checked against official documentation on 30 Nov 2026.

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

## Key Takeaways

1. **Linux** = free, open-source Unix-like OS built on the kernel Linus Torvalds wrote (1991); **GNU** (Stallman, 1983, "GNU's Not Unix", GPL) supplied the tools → GNU/Linux.
2. **Kernel** = core/mediator between applications and hardware; **shell** = command interpreter/user interface; **Bash** = Bourne-Again SHell (Brian Fox), with aliases, Tab completion, history.
3. Components: kernel + system libraries (`/lib`, `/usr/lib`) + system utilities.
4. **Daemons** = background services, no terminal (TTY `?`), names end in `d`; managed with `systemctl`.
5. Boot: BIOS/UEFI → **GRUB 2** (LILO is obsolete) → kernel + initramfs → systemd → login.
6. Memory/CPU: `free -h`, `/proc/meminfo`, `vmstat 2 6`, `sar -u 1 3` (sysstat), `top`, load average.
7. **Swap** = disk used when RAM is full; size by workload (Red Hat table), not simply 2 × RAM.
8. **LVM shrink (ext4):** umount → `e2fsck -f` → `resize2fs` → `lvreduce` → mount (or `lvreduce -r`). **XFS cannot shrink.**
9. Devices: `/dev/sda1` (SCSI/SATA), `/dev/hda` (old IDE), `/dev/nvme0n1p1`, `/dev/fd0`, `/dev/ttyS0`, `/dev/lp0`.
10. Permissions r=4 w=2 x=1; `chmod` **symbolic = letters**, **absolute = numbers**; `chown`, `chgrp`.
11. **Soft link** (`ln -s`) = pointer, new inode, dirs OK, crosses FS; **hard link** (`ln`) = same inode, files only, same FS.
12. Redirection `>` `>>` `<` `2>` works with files; **pipe `|`** passes output to another command.
13. Processes: `ps aux` STAT (R, S, D, Z, T), `kill`/`kill -9`/`pkill`, `nohup cmd &` survives logout, `nice`/`renice` −20 (high) to 19 (low).
14. **Inode** = file metadata (not the name); `/etc/passwd` (x) + `/etc/shadow` (root-only hashes, ageing), enabled by `pwconv`.
15. Logs: `rsyslogd` → `/var/log`, plus `journalctl`. File names up to 255 bytes, paths 4096.

## Corrections table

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
