# Secure Credential Management
This project deals with all issues surrounding the secure management of credentials in web based application environments.

Our principal intention is to make a thorough analysis of the architecture of common web based application, address weaknesses that can lead to the leakage of credentials and work on components that can be reused to reduce the vulnerability of those applications.

The following picture describe the overall architecture of a typical web based application environment.

[[https://github.com/adorsys/secure-key-storage/blob/master/images/webbasedenvironment.png|alt=Web based application environment]]

To keep is simple, the left out the part associated with sending out email or cloud notifications. But this are also topics of concern in this project.

A closer look at the picture above shows a list of vulnerabilities. Generally between security zones, SSL connections are used to protect data agains unwanted access. Inside a security zone there is not enough attention paid to the protection of those data. Any intruder accessing a zone might generally be able to:
* Gain access to a user password. This can be use to impersonate the user at any time,
* Gain access to a security token. This can be used to temporarily impersonate the user, giving the statelessness of such protocols like oAuth2, jwt,
* Gain access to a session cookie,
* Gain access to the user online banking credential like the well known PIN (Personal Identification Number).

Event without actively gaining access to the unencrypted network traffic, it is generally the case that most network components trace all data they process, by writing them into log files. This can be found in the configuration of most reverse proxies. Although this logging features serve well known purposes like auditing, we also open room to leakage by doing that.
* How do we manage those log files? 
* What if an intruder gains access to the log files containing our unencrypted customer online banking credentials?

Beside this most application store those credentials in databases with some common negligences like
* Storing the user password unencrypted, or weakly encrypted
* Store online banking information in a recoverable way using a single key to encrypt all those records

While writing to a database, we should be aware that commons databases write all data they process in their redo logs for the purpose of covering transactions. Nobody will tell me wo has control on the management of redo logs. So far what can happen at the database layer:
* An intruder with direct access to the database needs to replace the hash of a password with a know copy to gain undesired access to a user account.
* An intruder with access to the redo log file needs to have enough time to recompute and gain access to those secret information.

The worse on all this is that the key use to encrypt recoverable credentials is configure as a plain text readable information in that same database of in the environment properties of the process running the application. For that purpose, this project also has to deal with the way we provision processes with secret information.









