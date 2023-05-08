## What were the three commands used for the attack?
The three commands used for the attack were:
(1) reconnaissance to identify the target server, 
(2) exploiting a misconfigured firewall to gain access to the AWS metadata service,  
(3) using the metadata service to retrieve the credentials for an AWS role with access to sensitive data.

## What misconfiguration of AWS components allowed the attacker to access sensitive data?
The attacker was able to access sensitive data due to a misconfiguration of the AWS Web Application Firewall (WAF) that allowed the attacker to send requests to the metadata service from outside the AWS network.

## What are two of the AWS Governance practices that could have prevented such attack?
Two of the AWS Governance practices that could have prevented such attack are:
(1) using AWS Config to monitor for and alert on any changes to WAF configurations, 
(2) using AWS CloudTrail to log all API calls to the metadata service, and monitoring the logs for any unauthorized access.