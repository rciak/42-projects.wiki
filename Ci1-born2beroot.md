# Collection of commands

The following is just a brief overview. Some details might be found in
[Appendix A](#appendix-a---some-details-to-commands)

# Notes

## Notes - Abbreviations

If not stated elsewhere the abbreviations where checked with wikipedia
(Date: 05.07.2025).

* **UFW**: uncomplicated firewall
* **apt**: advanced package tool
  * **dpkg**: Debian package
* **sudo**: substitute user, do (substitute user -> to root and then do ..)
* **TTY**: Tele Typewriter
* **PTY**: Pseudo Tele Typewriter
* **PTS**: Pseude Terminal Slave
* **wall**: write to all
* **LVM**: Logical Volume Manager
* **IP**: Internet Protocol
* **MAC-address**: Media-Access-Control-address
* **lighttpd**: Portmanteau created by from *light* and *httpd*
* **PAM**: *Pluggable Authentication Modules*

# Notes - insights

* the **difok** option (in `/etc/pam.d/common-password`) is pointless for root:
  Running `passwd` as root does not require entering the current password,
  so that it is not available for comparison with the new password.
  (Obviously the password should be stored not as plain text, making it
  impossible for passwd to have it ready for comparison if not freshly entered.)

## Notes - miscellaneous

1. **UFW** *uncomplicated firewall* allthough it is technically
  speaking not a firewall but just a convenient configuration tool for it,
  cf. [Wikipedia:UFW][wiki_ufw].

2. Purposes of subdirectories

* `/` the root file system
* `/boot` static files of the boot loader
* `/home` user home directories
* `/tmp` temporary files
* `/usr` static data
* `/srv` data for services provided by this system
* `/opt` add on application software packages
* `/usr/local` local hierarchy

# Collection of questions

## When going through the subject sheet

Occasional number, refer to the page of the subject.
Question starting with an (l) are or lesser interest to me or of lesser
importance for the project.

1. What exactly is a *firewall*
2. (l) What does the prefix `vg` like in `..vg-root` stand for?
3. (l) Is the graphical `aptitude` just a kind of graphical frontend to
  commandline `apt`, cf. [Wikipedia: dpkg][wiki_dpkg]?
4. *p.6*  
   What is

    * SELinux
    * AppArmor

5. What is `TTY` mode?
6. *p.8* (l)
   What is ment by "banner"?
7. What exactly does the *architecture* of a system mean?
8. What exaclty does *kernel* mean?
9. (l) How is the relation between *physical* and *virtual processors*?
10. (l) Why does **RAM** - *random-access memory* uses the word "random"?
11. (l) Why is the name part "Manager" in LVM "leicht irreführend"?
12. What is **IPv4**?
13. What is **MAC**?
14. (Bonus) What is

    * lighttpd
        * httpd
    * MariaDB

15. (Bonus) What is meant by `service`?

## Questions arising during setup of Debian Operating Sytem and Co.

1. (l) What is **enp0s3**?
2. (l) What is **DHCP**?
3. (l) Why is it neccesarry for Bonus part to split the disk in different
  partitions for /home /var /tmp ?
4. (l) What is **SCSI3** ?
5. (l) What is **Ext4 journaling file system**?
  And why is it chosen for the Virtual Volume mounted to /srv ?
6. Is there a difference between `SSH Server` and `sshd`?
7. How to ensure that a password policy rule is applied to all users
  except for root?
  (In the case of difok : No need to do - passwd does not ask root to enter
  the original password and can thus not compare this (plain!) password to the
  original one.)

### Answers to questions arising during setup of Debian Operating Sytem and Co.

1. None (not yet?!)
2. None (not yet?!)
3. None (not yet?!)
4. None (not yet?!)
5. None (not yet?!)
6. None (not yet?!)
7. Cf. Section **pam_succeed_if** in
  [The Linux-PAM System Administrators' Guide][manual_pam]

## Other questions

* (l) [Wikipedia:sudo][wiki_sudo]
  "Aufgrund der funktionsbedingten Arbeitsweise,
  die Ausführung von Programmen zu steuern,
  ist über sudo eine unbedachte Ausweitung von Rechten möglich." ?!

# Collection of relevant seeming information

## From 42-Viena Discord Chanel, Rank 01, born-to-be-root

1. When I run my script, it always displays *Cpu usage* at 0%. I guess that
  cannot be correct? I‘ve tried different versions of „top“.
  Does anyone know how I could get it to show the correct percentage?  
  bgebetsb (Bernhard)  
  30/05/2024, 10:21
  You can use **mpstat** (part of the **sysstat** package),
  that one seems to show more realistic values.

2. is it normal that script with wall on manual call prints message two
  times?  
  bgebetsb (Bernhard)  
  14/05/2024, 12:48
  If you call the script with sudo, then yes (or do sth like sudo -i to
  switch to the root user after logging in with the regular user first)

# Appendix A - Some details to commands

# Appendix B - Literature

* [UFW][wiki_ufw]

The following links were used above this Section:

* [Wikipedia:sudo][wiki_sudo]
* [Wikipedia: dpkg][wiki_dpkg]
* [The Linux-PAM System Administrators' Guide][manual_pam]

[wiki_ufw]: https://de.wikipedia.org/wiki/Uncomplicated_Firewall
[wiki_sudo]: https://de.wikipedia.org/wiki/Sudo
[wiki_dpkg]: https://en.wikipedia.org/wiki/Dpkg
[manual_pam]: https://www.chiark.greenend.org.uk/doc/libpam-doc/html/Linux-PAM_SAG.html
