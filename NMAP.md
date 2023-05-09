* Scanning with nmap

* arp-scan -l to find the ipaddress on which vmware is running
* nmap is network mapper

* nmap -T4 -p- -A (this looks for open ports etc. so it can be exploited)

* -T4 is the speed at which nmap scans (1-5)

* -p- are the ports -p- scans all ports (65,535)
* to scan any specific port (example -p 445)
* if -p- is left out, nmap scans top 1000 ports

* -A stands for everything

* nmap --help for assistance
* nmap -sU -T4 -p 192.168.1.19


* SYN SYNACK SYN
* SYN SYNACK RST (this is to retrive or to trick)

* nikto -h (NIKTO IS A TOOL WHICH IS A WEB VULNARABILITY SCANNER)
* 	
* 	
* dirbuster& (used to bust directories)

* OWASP OPEN WEB APPLICATION SECURITY PROJECT


* msfconsole  (Metasploit Framework) 
* this is a exploitation framework 
* it does exploits, auxiliary module(scanning),posts, payloads, 



* smbclient -l\\\\192.168.1.19
* (smbclient tries to connect to the file share out there 
* we can see files through) (-L iists out the items)

* SAMBA SMB (server message block)

* SSH(secure shell)