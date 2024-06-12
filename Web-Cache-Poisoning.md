# Web Cache Poisoning

### OVERVIEW OF THE VULNERABILITY:
After logging out of the account, the cache has to expire. But by clicking on the back button it is logging in.
 

### STEPS TO REPRODUCE:
1) Create an account in URL https://www.inflectra.com/CustomerArea/Register.aspx
2) Now log into the account and then click on the back button in the browser
3) It is again logging in to the account.

### PROOF OF CONCEPT:
For Better Understanding [Watch This!](https://youtu.be/gbiEU5YhiU8)

### REMEDIATION:
Whenever we log out the account, the cache has to expire and ask for credentials again.
