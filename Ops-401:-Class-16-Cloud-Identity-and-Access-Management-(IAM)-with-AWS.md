#  Cloud Identity and Access Management (IAM) with AWS

> ## Resources 
* [Lessons Learned from the Capital One Data Breach (PDF)](https://www.zscaler.com/resources/white-papers/capital-one-data-breach.pdf)
***
1. What were the three commands used for the attack?
*  aws s3 ls
*  aws s3 sync s3://somebucke
* AccessKeyId: "(access key)", SecretAccessKey: "(secret key)"
2. What misconfiguration of AWS components allowed the attacker to access sensitive data?
* The attacker identified a misconfigured WAF that enabled accessing the corresponding AWS EC2 instance/
ECS task *metadata* using Server-side Request Forgery (SSRF) and call the metadata service endpoint.
3. What are two of the AWS Governance practices that could have prevented such attack?
* Use CloudTrail, CloudWatch, and/or AWS lambda services to review and automate specific actions taken on S3 resources.

## Things I want to know more about
* How long did the threat actor have access to the sensitive information before the company noticed? 