# Pass the Hash with Mimikatz


> ## <u> Resources
* [What is Mimikatz?](https://www.varonis.com/blog/what-is-mimikatz/)
***
1. Name the six credential-gathering techniques which Mimikatz is able to perform and explain how two of them work.
* Pass-the-Hash (PtH): Extracting and utilizing password hashes to authenticate without knowing the actual plaintext passwords.
* Pass-the-Ticket (PtT): Stealing Kerberos ticket-granting tickets (TGTs) to gain unauthorized access.
* Over-Pass-the-Hash (OPTH): Leveraging Pass-the-Hash technique even when the password hash is not known.
* Golden Ticket: Generating forged Kerberos tickets to impersonate any user in the domain.
* Silver Ticket: Forging service tickets to gain unauthorized access to specific services.
* DCSync: Retrieving password data and domain controller information from Active Directory, even if the attacker does not have administrative privileges.
* Pass-the-Hash (PtH) involves using the stolen password hashes to authenticate and gain unauthorized access without knowing the actual plaintext passwords, while Golden Ticket involves forging Kerberos tickets to impersonate any user in the domain.
2. What are four ways we can defend against Mimikatz attacks. Explain how two of the mitigations can stop Mimikatz.
* Implement strong password policies and enforce regular password rotations to minimize the risk of credentials being compromised.
* Utilize multi-factor authentication (MFA) to add an extra layer of security and mitigate the impact of stolen credentials.
* Employ endpoint protection solutions that include behavior-based detection mechanisms to identify and block suspicious activities associated with Mimikatz.
* Regularly update and patch operating systems and applications to address vulnerabilities that can be exploited by Mimikatz, reducing the attack surface and increasing overall security.
* Credential Hygiene: By practicing good credential hygiene, such as enforcing regular password changes, implementing multi-factor authentication (MFA), and minimizing the use of privileged accounts, organizations can limit the exposure of credentials that Mimikatz seeks to exploit. This reduces the likelihood of successful credential theft.
* Advanced Endpoint Protection: Utilizing advanced endpoint protection solutions with behavior-based detection capabilities can detect and block the execution of Mimikatz binaries. These solutions monitor system behavior, looking for suspicious activities associated with Mimikatz, such as memory injection or suspicious process manipulations. Upon detection, the solution can prevent the malicious actions, thus stopping the attack.

## Things I want to know more about
* Are there more than 6 uses of minikatz? 