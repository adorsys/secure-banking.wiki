# Secure Credential Management
This project deals with all issues surrounding the secure management of credentials in web based application environments.

Our principal intention is to make a thorough analysis of the architecture of common web based application, address weaknesses that can lead to the leakage of credentials and work on components that can be reused to reduce the vulnerability of to applications.

The following picture describe the overall architecture of a typical web based application environment.

[[https://github.com/adorsys/secure-key-storage/blob/master/images/webbasedenvironment.png|alt=Web based application environment]]

A closer look at the picture above shows a list of vulnerabilities. Generally between security zones, SSL connections are used to protect data agains unwanted access. Inside a security zone there is not enough attention paid to the protection of those data. Any intruder accessing a zone might generally be able to:
* Gain access to a user password. This can be use to impersonate the user at any time
* Gain access to a security token. This can be used to temporarily impersonate the user, giving such protocols like oAuth2
* Gain access to the session cookie
* Gain access to the user online banking credential like the well known PIN (Personal Identification Number)

Event without actively gaining access to the unencrypted network traffic, it generally the case that most network component trace all data they process, by writing them into log files. This can be found in the configuration of most reverse proxies. Although this logging features serve well known purposes like auditing, we also open room to leakage by doing. 
* How do we manage those log files? 
* What if an intruder gains access to the log files containing our customer online banking credentials?

Beside this most application store those credentials in databases with some common negligences like
* Storing the user password unencrypted, or weakly encrypted
* Store online banking information in a recoverable way using a single key to encrypt all those records

While writing to a database, we should be aware the commons databases write all their activities in their redo logs for the purpose of managing transactions. Nobody will tell me wo has control on the management of redo logs. So far, what can happen at the database layer:
* An intruder with access to the redo log file just need to have enough time to recompute and gain access to those secret information.
* An intruder with direct access to the database just need to replace the hash of a password with a know copy to gain undesired access to a user account.







