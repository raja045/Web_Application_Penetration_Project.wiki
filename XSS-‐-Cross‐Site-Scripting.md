# Cross-Site Scripting

### OVERVIEW OF THE VULNERABILITY:

Reflected XSS attacks, also known as non-persistent attacks, occur when a malicious script is reflected off of a web application to the victim's browser.


### Vulnerable URL:

https://www.mytutor.lk/report.php?fk_tutor=%22%3E%3Cscript%3Ealert(%27OPENBUGBOUNTY%27)%3C%2fscript%3E 
 
For Cookie Exploitation 
 
https://www.mytutor.lk/report.php?fk_tutor=%22%3E%3Cscript%3Ealert(document.cookie)%3C%2fscript%3E 


### STEPS TO REPRODUCE:

1. Open the website and paste this payload on the search engine.
2. i.e., "><script>alert('XSS')</script>
3. you will get a popup as "XSS".

### PROOF OF CONCEPT: 
For Better Understanding [Watch This!](https://youtu.be/1R-zYa-zWms)

### IMPACT:

If an attacker can control a script that is executed in the victim's browser, then they can typically fully compromise that user. Amongst other things, the attacker can:
* Perform any action within the application that the user can perform.
* View any information that the user can view.
* Modify any information that the user can modify.
* Initiate interactions with other application users, including malicious attacks, that will appear to originate from the initial victim user.

