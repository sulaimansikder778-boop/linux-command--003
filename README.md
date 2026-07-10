###linux-command--003
* file search & manipulation
* * find : search for files and directories within a system based on various criteria.
* full form : Find.
* ex : find . -name "index.html"

* find / -name : search the entire system (root) for files matching a specific name or extension.
* full form : Find System-wide Name.
* ex : find / -name "*.php"

* find -size : locate files based on their file size (e.g., finding files larger than 50MB).
* full form : Find Size.
* ex : find . -size +50M

* find -type d -empty : find all empty directories (folders) in the current path.
* full form : Find Type Directory Empty.
* ex : find . -type d -empty
* 
** grep : search for specific text or patterns inside one or more files.
* full form : Global Regular Expression Print.
* ex : grep "admin" config.php

* grep -i : search for a text string while ignoring case sensitivity (matches both small and capital letters).
* full form : Global Regular Expression Print Insensitive.
* ex : grep -i "password" target.txt

* grep -n : display the matching text along with its exact line number in the file.
* full form : Global Regular Expression Print Line Number.
* ex : grep -n "error" log.txt

* [command] | grep : filter the output of another command to find only the specific matching lines.
* full form : Pipe Global Regular Expression Print.
* ex : history | grep nmap
* 
* * locate : quickly find files and directories by searching a pre-built system database.
* full form : Locate.
* ex : locate php.ini

* sudo updatedb : update the background database used by the locate command to include recent files.
* full form : Update Database.
* ex : sudo updatedb

* locate -c : count the total number of matching files instead of displaying their paths.
* full form : Locate Count.
* ex : locate -c "index.php"

* locate -i : search for files while ignoring case sensitivity (matches both small and capital letters).
* full form : Locate Case-Insensitive.
* ex : locate -i "readme.md"
* 
** file : determine the actual type of a file by examining its internal structure and contents.
* full form : File.
* ex : file shell

* file -b : display a brief file type output, skipping the filename in the result.
* full form : File Brief.
* ex : file -b document.txt

* file -z : look inside compressed or zipped files to determine their internal file types without unzipping.
* full form : File Look Inside Compressed.
* ex : file -z archive.tar.gz
* 
** history : view the list of all previously executed commands in the terminal with line numbers.
* full form : History.
* ex : history

* history | grep : search and filter your command history for a specific tool or keyword.
* full form : History Global Regular Expression Print.
* ex : history | grep nmap

* history [number] : display only the specified number of most recent commands from the history.
* full form : History Limit.
* ex : history 10

* history -c : clear the current terminal session's command history completely.
* full form : History Clear.
* ex : history -c
* 
* ###privilege escalation $ enumeration
* 
* * sudo -i : switch completely to the root (administrator) user account with its full login environment.
* full form : Superuser Do Interactive Login.
* ex : sudo -i
* 
* exit : leave the root user session and return back to your normal user account.
* full form : Exit.
* ex : exit
* 
** ps aux : view a snapshot of all running processes on the system from all users with detailed resource usage.
* full form : Process Status (All users, User-oriented, eXtended formats).
* ex : ps aux

* ps aux | grep : filter the running process list to check if a specific service or program is active.
* full form : Process Status Pipe Global Regular Expression Print.
* ex : ps aux | grep apache

* ps aux --sort=-%mem : list all running processes sorted by their memory (RAM) consumption in descending order.
* full form : Process Status Sort Memory.
* ex : ps aux --sort=-%mem
* 
** uname -a : print all system information, including kernel name, hostname, kernel release, and architecture.
* full form : Unix Name All.
* ex : uname -a

* uname -r : display only the kernel release version (critical for identifying kernel exploits in privilege escalation).
* full form : Unix Name Release.
* ex : uname -r

* uname -m : show the machine's hardware name or architecture (e.g., x86_64 for 64-bit).
* full form : Unix Name Machine.
* ex : uname -m
* 
** env : display all environment variables for the current terminal session (useful for finding hardcoded API keys or passwords).
* full form : Environment Variables.
* ex : env

* echo $[VARIABLE_NAME] : check the specific value of a single environment variable.
* full form : Echo Variable.
* ex : echo $PATH

* export [NAME]=[VALUE] : set or create a new temporary environment variable in the current shell.
* full form : Export Environment Variable.
* ex : export TOKEN="xyz789"
* 
* ###tool usage & exploitation
* 
*### Tool Usage & Exploitation - Metasploit Framework

* msfconsole : launch the interactive command-line interface of the Metasploit Framework (the world's most used penetration testing platform).
* full form : Metasploit Framework Console.
* ex : msfconsole

# Common Workflow Commands inside msfconsole:
* search [keyword] : search for specific exploits, payloads, or vulnerabilities within the database.
* use [exploit_path] : select and load a specific exploit module to target a system.
* show options : display the required variables (like IPs, ports) needed to run the exploit.
* set RHOSTS [IP] : set the Remote Host (target device's IP address).
* set LHOST [IP] : set the Local Host (your own attacker machine's IP address for reverse connection).
* exploit : execute the attack module against the target system.
* 
*# Network Logon Cracking - THC-Hydra

* hydra : a very fast network logon cracker that supports numerous protocols (SSH, FTP, HTTP, RDP, etc.) for brute-force attacks.
* full form : Hydra (Named after the mythological multi-headed monster).
* ex : hydra -l admin -P passwords.txt 192.168.1.100 ssh

* hydra -l : specify a single, known username for the brute-force attempt.
* full form : Hydra Login.
* ex : hydra -l root -P wordlist.txt 192.168.1.25 ftp

* hydra -L : load a file containing a list of multiple usernames to test.
* full form : Hydra Login List.
* ex : hydra -L users.txt -P passwords.txt 192.168.1.25 ssh

* hydra -P : load a file containing a list of multiple passwords (wordlist) to test.
* full form : Hydra Password List.
* ex : hydra -l admin -P /usr/share/wordlists/rockyou.txt 192.168.1.25 rdp

* hydra -t : change the number of parallel connect tasks/threads to speed up the attack.
* full form : Hydra Tasks.
* ex : hydra -l admin -P passwords.txt -t 32 192.168.1.25 ssh
* 
*# Offline Password Cracking - John the Ripper

* john : a fast offline password cracker used to break encrypted password hashes using dictionary or brute-force attacks.
* full form : John the Ripper.
* ex : john hashes.txt

* john --wordlist= : execute a dictionary attack using a specific list of potential passwords (wordlist).
* full form : John Wordlist.
* ex : john --wordlist=rockyou.txt hashes.txt

* john --show : display the previously cracked passwords associated with a specific hash file.
* full form : John Show Cracked.
* ex : john --show hashes.txt

* john --format= : force John to use a specific hashing algorithm (e.g., md5, sha1, bcrypt) for faster results.
* full form : John Format Specification.
* ex : john --format=raw-md5 hashes.txt
* 
*# Web Server Vulnerability Scanning - Nikto

* nikto : an open-source web server scanner that tests websites for dangerous files, outdated server software, and misconfigurations.
* full form : Nikto (Named after a sci-fi reference / no technical full form).
* ex : nikto -h http://target

* nikto -h : specify the target host (website URL or IP address) to perform the vulnerability scan.
* full form : Nikto Host.
* ex : nikto -h http://example.com

* nikto -p : define a specific port number if the web server is not running on standard HTTP/HTTPS ports.
* full form : Nikto Port.
* ex : nikto -h 192.168.1.50 -p 8080

* nikto -o [file] -F html : export the scan results into a clean HTML report file for later analysis.
* full form : Nikto Output Format.
* ex : nikto -h http://example.com -o result.html -F html
* 
*# Database Exploitation - SQLmap

* sqlmap : an open-source penetration testing tool that automates the process of detecting and exploiting SQL injection flaws.
* full form : SQL Injection Mapping.
* ex : sqlmap -u "http://site.com?id=1" --dbs

* sqlmap -u : specify the target URL containing a vulnerable parameter to test for SQL injection.
* full form : SQLmap URL.
* ex : sqlmap -u "http://example.com/item.php?id=5"

* sqlmap --dbs : scan the vulnerable URL and list all available databases on the remote database server.
* full form : SQLmap Databases.
* ex : sqlmap -u "http://example.com/page.php?id=1" --dbs

* sqlmap -D [db] --tables : list all the tables inside a specific identified database.
* full form : SQLmap Database Tables.
* ex : sqlmap -u "http://example.com/page.php?id=1" -D target_db --tables

* sqlmap -D [db] -T [table] --dump : extract and display all the records (data rows) from a specific table.
* full form : SQLmap Table Dump.
* ex : sqlmap -u "http://example.com/page.php?id=1" -D target_db -T admin_users --dump
* 
*# Web Application Penetration Testing - Burp Suite

* burpsuite : a leading graphical (GUI) tool used for web application security testing, acting as a local web proxy between your browser and the target server.
* full form : Burp Suite (Developed by PortSwigger).
* ex : burpsuite

## Core Components inside Burp Suite:
* Proxy : intercepts and modifies HTTP/HTTPS requests and responses on the fly before they reach the server or browser.
* Repeater : manually modifies a single web request and sends it repeatedly to analyze different server responses without refreshing the browser.
* Intruder : automates customized attacks against web applications, such as fuzzing inputs, credential stuffing, and brute-forcing login forms.
* Decoder : quickly encodes or decodes data using various formats like Base64, URL encode, or Hex.
* 
*# Directory and File Busting - Dirb & Gobuster

* dirb : a web content scanner that looks for existing and hidden directories/files on a website using a built-in wordlist.
* full form : Directory Buster.
* ex : dirb http://target

* gobuster dir : a high-performance directory brute-forcing tool written in Go, significantly faster than older tools.
* full form : Go-written Directory Buster.
* ex : gobuster dir -u http://example.com -w common.txt

* gobuster dir -u [URL] -w [wordlist] -x [extensions] : search for specific file types (like .php, .txt, or .bak) during the directory scan.
* full form : Gobuster Directory Extensions.
* ex : gobuster dir -u http://example.com -w common.txt -x php,txt
* 
*# Network Packet Analysis - Wireshark

* wireshark : the world's foremost network protocol analyzer, used for troubleshooting, analysis, and packet sniffing.
* full form : Wireshark (No technical full form).
* ex : wireshark

## Useful Wireshark Display Filters:
* http : display only unencrypted HTTP web traffic packets.
* dns : filter and view all domain name system queries and responses.
* ip.addr == [IP] : isolate network traffic coming from or going to a specific IP address.
* tcp.port == 443 : monitor secure web traffic (HTTPS) passing through port 443.

## Terminal Alternative:
* tshark : command-line based network packet analyzer that functions like Wireshark without a GUI.
* full form : Terminal Wireshark.
* ex : tshark -i wlan0
*

  
  

