# Host Header Injection

### OVERVIEW OF THE VULNERABILITY :
Host Header Injection is an attack that exploits the way web servers and applications handle the Host header in HTTP requests. The Host header is part of the HTTP/1.1 protocol and is used to specify the domain name of the server (virtual host) that the client wants to connect to.

### STEPS TO PRODUCE :

1. Open the website in the browser.
2. Intercept the traffic into the burp suite.
3. Now use the spider functionality to gather all the URLs and subdomains of the website.
4. Set the search filter to only HTML pages, because this vulnerability exists only in HTML pages.
<img width="899" alt="image" src="https://github.com/raja045/Web_Application_Penetration_Project/assets/94227376/9c3e8da0-dc62-4a0f-975c-842df1b078a0">
5. Go to each page and then try executing the given command below.



## **Simple Host Header Injection**


X-Forwarded Host Header Injection

Vice-Versa Host Header Injection

Double Host Header Injection