# 2FA BYPASS


### OVERVIEW OF THE VULNERABILITY:

The point of setting up a 2FA for an account is to provide additional security to the account. So, Even if the adversary has managed to know the password. He will be still not able to access the account. What if 2FA is bypassable? Then there is no use of it.

Note: To check this vulnerability, the website should have two ways of logging at least: Login with credentials and then login with the Google account and 2FA option.


### STEPS TO REPRODUCE:

1. Create an account using an email and password.
2. Try to turn on the 2FA and log out of the account.
3. Try to log in to the account with a Google account not with the login credentials.
4. Now check the 2FA option. If the 2FA option is disabled then it is a vulnerability.



# Failure to Invalidate Session on 2FA Activation / Change.


### OVERVIEW OF THE VULNERABILITY:

Whenever 2FA is activated or Modified, All the sessions logged In must be logged out as per web security policy.
If the account is still logged In, this is a vulnerability.


### STEPS TO REPRODUCE:
1. Create an account
2. Try to log in to the website in two different browsers or two different systems.
3. Now try to turn on the 2FA from one of the browsers, check in the other browser.
4. It is still logged In, This is a vulnerability.

### IMPACT:
In case the adversary gains access to your account before the 2FA setup, it is highly unlikely to regain access from the adversary.




# Weak 2FA Implementation 2FA secret remains obtainable after 2FA is enabled.


### STEPS TO REPRODUCE:
1. Create an account
2. Try to log In to the website in two different browsers or two different systems.
3. Now try to turn on the 2FA from one of the browsers. 
4. Now try to refresh and check whether 2FA is enabled in all other logged-in sessions.
