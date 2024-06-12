# SSRF – Server-Side Request Forgery

### OVERVIEW OF THE VULNERABILITY
Server-side request forgery is a web security vulnerability that allows an attacker to cause the server-side application to make requests to an unintended location. 
In a typical SSRF attack, the attacker might cause the server to make a connection to internal-only services within the organization's infrastructure. In other cases, they may be able to force the server to connect to arbitrary external systems. This could leak sensitive data, such as authorization credentials. 

### STEPS TO REPRODUCE
1. Create an account URL: https://www.freshworks.com/
2. Open the Burp-suite, and copy the Burp collaborator client.
3. Go to the profile section and find the URL injection point.
4. Add the burp collaborator link in the URL injection point.
5. Click on the poll now multiple times in the Burp suite.

### PROOF OF CONCEPT
For Better Understanding. [Watch this Video!](https://youtu.be/iKJm1-xz8Tg)

### IMPACT:
Leakage of sensitive data.
