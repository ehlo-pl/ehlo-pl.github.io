

# postmasters-guide-to-kali-linux.md



Tool,Category,Purpose,Safe-Use Notes
swaks,SMTP Testing,"Test SMTP authentication, TLS, relay behavior, and email delivery","Use only against mail servers you own or are authorized to assess. Avoid sending large numbers of test emails to production users."
smtp-user-enum,User Enumeration,"Identify whether SMTP servers reveal valid usernames","Only perform against systems within your scope. User enumeration can trigger security monitoring and may violate acceptable-use policies."
nmap (SMTP scripts),Security Assessment,"Discover SMTP services and mail-related weaknesses","Use safe scripts during production assessments. Aggressive scanning may generate alerts or affect fragile systems."
openssl,TLS Testing,"Verify STARTTLS support and certificate configuration","Generally considered low impact because it only negotiates and inspects encrypted connections."
dig,DNS Validation,"Query MX, SPF, DKIM, and DMARC records","Passive and low risk. Suitable for reconnaissance and configuration verification."
opendkim-testkey,DKIM Testing,"Validate DKIM public key publication and configuration","Use against domains you manage or have permission to evaluate."
parsedmarc,DMARC Analysis,"Process DMARC aggregate reports and identify spoofing attempts","DMARC reports may contain sensitive operational data. Store and share reports appropriately."
Metasploit,Penetration Testing,"Test SMTP-related vulnerabilities and security controls","Use only within an approved penetration-testing scope. Some modules may actively exploit vulnerabilities."
Nikto,Webmail Assessment,"Assess Outlook Web Access, Roundcube, Horde, and other webmail portals","Can generate significant log activity. Ensure written authorization before scanning internet-facing services."
SpamAssassin,Spam Filtering,"Evaluate spam scores and filtering effectiveness","Test with representative samples. Avoid using real user data unless approved."
ClamAV,Malware Detection,"Scan email attachments for malicious content","Use malware samples only in isolated lab environments with proper controls."
Rspamd,Mail Security Gateway,"Provide spam filtering and SPF/DKIM/DMARC validation","Review tuning carefully to reduce false positives before deploying to production."
