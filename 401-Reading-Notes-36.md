## Explain how a cross-site scripting attack works in non-technical terms.
Cross-site scripting (XSS) is a sneaky attack where hackers inject malicious code into a website. When users visit the compromised website, the injected code runs in their browsers and can steal sensitive information or modify the website's content without their knowledge.

## What are the three types of XSS attacks?
The three types of XSS attacks are stored XSS, reflected XSS, and DOM-based XSS. Stored XSS involves permanently injecting malicious code on a website's server, while reflected XSS uses manipulated URLs or inputs that are then reflected back to the user. DOM-based XSS manipulates the website's structure or behavior through client-side scripts.

## If an attacker successfully exploits an XSS vulnerability, what malicious actions would they be able to perform?
When an attacker successfully exploits an XSS vulnerability, they can steal sensitive user information like login credentials, hijack user sessions, inject malicious content or deface the website, redirect users to malicious sites, or conduct further attacks on other users through social engineering or malware distribution.

## What are some security controls that can be implemented to prevent XSS attacks?
To prevent XSS attacks, implement input validation and sanitization, output encoding of user-generated content, Content Security Policy (CSP) to restrict allowed content and sources, deploy web application firewalls (WAF) to filter incoming traffic, regularly apply security patches and updates, and provide security awareness and training to educate users and developers about XSS risks and best practices.