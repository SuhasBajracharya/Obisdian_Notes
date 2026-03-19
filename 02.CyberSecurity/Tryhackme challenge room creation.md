Steps:
1) toggle room developer options

https://help.tryhackme.com/en/articles/6633511-creating-your-first-room
notes:
1) we should use standard tools: [[nmap]], [[gobuster]] [[linpeas]] etc
   if we use non standard tools its best practice to mention them in hints
2) We aim to avoid repeating content already covered on the platform. For example, challenges related to cryptography or steganography should introduce new concepts or topics.
3) Question limit: 15
4) amount of guidance should be based on difficulty
5) Avatars should have a transparent background to ensure compatibility with dark theme.
6) For rooms to be made public, a minimum of **4 tags** is required. Here are some tag suggestions: Room series, general , major topic covered, tools used, vulnerable protocols
7) 

Full flow summary 
Recon: 
Player will have to discover open ports
website portr at(443) and ssh at port (22)

Enumeration:
Player will use tools like gobuster/dirbuster to find hidden folder of the website (/hidden/admin_backup/credentials.txt) contains ssh credentials 

initial access:
Player logs in as low-privilege use ram through ssh

userflag(user.txt)
located on desktop of ram user
==THM{n0t_s0_s3cur3_ram}==

Privellege Escalation(Misconfigured Crontab)
root runs a world-writable or user-editable script every minute

final fag(root.txt)
located on desktop of root user
==THM{0wn3d_by_cron_job_3xp1oit}==

linux name: SMARC
username: smarc
password: SMARCTHM

user: ram
user password: winter2025!

[[Apache]] for web server hosting locally

#CyberSecurity