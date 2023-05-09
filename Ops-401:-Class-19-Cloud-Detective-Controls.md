# Cloud Detective Controls

> ## <u> Resources
* [What is Amazon GuardDuty?](https://docs.aws.amazon.com/guardduty/latest/ug/what-is-guardduty.html)
* [Video: Threat Detection on AWS: AN Introduction to Amazon GuardDuty (FND216)](https://www.youtube.com/watch?v=czsuZXQvD8E&ab_channel=AmazonWebServices)
***

1. <u> **What are some of the IoCs that GuardDuty can detect?**
* Malware: GuardDuty can detect malware by analyzing the behavior of EC2 instances, such as opening suspicious ports, executing known malicious commands, or communicating with known malicious IP addresses.
* DNS attacks: GuardDuty can detect DNS attacks, such as DNS spoofing or DNS tunneling, by monitoring DNS queries and responses and looking for anomalies in the traffic patterns.
* Unauthorized access: GuardDuty can detect unauthorized access attempts, such as brute-force attacks, port scanning, and SSH or RDP login attempts from suspicious IP addresses.
2. <u> **What are some of the data sources which GuardDuty can use?**
* AWS CloudTrail- Detect changes to AWS resources, API calls, and user activity.
* VPC Flow Logs- Monitor VPC Flow Logs to detect network traffic patterns and anomalies.
* DNS Logs- Analyze DNS logs to detect DNS-related attacks, such as DNS spoofing or tunneling.
3. <u> **How does GuardDuty use access behavior to spot potential malicious activity?**
* GuardDuty uses access behavior to spot potential malicious activity by analyzing user and entity behavior to identify deviations from normal patterns of activity.
## Things I want to know more about
* What algorithm does GuardDuty use to recognize abnormal activity? 