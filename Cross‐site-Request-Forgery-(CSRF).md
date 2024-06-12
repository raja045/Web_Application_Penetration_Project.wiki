# Cross-site Request Forgery (CSRF)

### Overview of the Vulnerability:
Cross-Site Request Forgery (CSRF) is a type of attack that occurs when a malicious web site, email, blog, instant message, or program causes a user's web browser to perform an unwanted action on a trusted site for which the user is currently authenticated.


### STEPS TO REPRODUCE:
1) Create an account in the URL https://login.cengagebrain.com/cb/
2) Go to Dashboard > My Account page
3) Try to edit the name and turn the intercept in Burp Suite.
4) Go to Burp Suite look for My Account page traffic and generate the 
CSRF POC.
5) Copy the HTML and change the email(give new email here) in it.
6) save with the .html extension
7) Open with Firefox and click on submit.
8) now check the details are updated.
9) Log out of the account and try to log in with a new email.
10) Boom..! account taken over.


### PROOF OF CONCEPT:
For better understanding, [Watch the video]( https://youtu.be/Jbm5_7y5X2c)


### IMPACT:
This can lead to an account takeover and the account cannot be retrieved back again.
