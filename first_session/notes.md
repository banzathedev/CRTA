First session.

Starting by running reconnaissance on the web server.\
Results in nmap.txt, gobuster.txt.

Manually tested the directories,
Found a DAV open and accessible to upload files.\
Ran nmap to discover ports and services.\
Ran gobuster to discover directories.\
Tried to upload a PHP reverse shell.

Kali has embedded shells in `/usr/shares/webshells/`.
I used one of them, and it is available in the main folder of this repo.

![upload_reverse_shell.png](./upload_reverse_shell.png)

Uploaded it and started a listener with netcat.

After this, went to the site to see if the file was available.

![proof_upload_success_png](./proof_upload_success.png)

Perfect!! clicking it triggers the code, and our listener catches the connection.

![using_shell.png](./using_shell.png)

With initial access granted, we need to understand a few questions:

1. Who am I?
2. Where am I?
3. Who else is here?
4. What can I do?

"Who am I" is answered by the `whoami` command = `www-data`.\
"Where am I" is answered by `uname -a` = `Linux metasploitable 2.6.24-16-server #1 SMP Thu Apr 10 13:58:00 UTC 2008 i686 GNU/Linux`.\
"Who else is here" by `ifconfig` = showing us that there is a private network that this server connects to.\

"What can I do" depends on further investigation that I will cover later.

(Create a workflow showing steps)

Another good point of entry would be the FTP service.

As shown in the nmap scan, FTP is open, running version 2.3.4, and allows anonymous login.
We will try to connect and see if there is something there as well.

![ftp_anonymous.png](./ftp_anonymous.png)

Nothing too interesting here besides the fact that we can access it anonymously.

Let's leverage Kali tools one more time and look into searchsploit for vsftpd 2.3.4.

![ftp_vulnerability.png](./ftp_vulnerability.png)

Sure enough, this version has a vulnerability.

There are two options: one in Python and another in Ruby (via Metasploit).
We could try to execute it ourselves, but once again I will leverage Kali's pre-installed tools and use Metasploit to automate the exploit.

![metasploit_exploit.png](./metasploit_exploit.png)

Summary of achievements:
- We found a web server.
- Did reconnaissance.
- Scanned with nmap.
- Looked into our findings to see if there was any vulnerability.
- Found one.
- Leveraged Kali and Metasploit to exploit it.
- Gained access to the web server as root.

From here, we could potentially maintain persistence on the web server by making a connection to a C2 server if we were bad actors.

Also, the most important find was the other network interface that we will be exploring in the next sessions.

![state](./state_so_far.jpeg)


## Remediation

* **Unrestricted WebDAV File Upload:**
  * Disable WebDAV if unused, or restrict write/upload methods to authenticated, authorized users over HTTPS.
  * Prevent script execution (such as PHP) inside upload directories and enforce strict allowlisting for permitted file types.
* **Outdated FTP (`vsftpd 2.3.4`) & Anonymous Access:**
  * Upgrade `vsftpd` and the underlying operating system/kernel to supported, patched versions.
  * Disable anonymous FTP login (`anonymous_enable=NO`) and use SFTP instead of unencrypted FTP where possible.
* **Network Segmentation & Egress Controls:**
  * Enforce strict firewall rules/segmentation between the exposed web interface and internal/private network segments.
  * Apply egress filtering and monitoring to detect or block unauthorized outbound connections (e.g., reverse shells or C2 callbacks).
