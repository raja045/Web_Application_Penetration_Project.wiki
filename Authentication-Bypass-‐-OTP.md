## Overview of the Vulnerability:

Authentication Bypass is a dangerous vulnerability, which is found in Web-Applications. Attackers can bypass the control mechanisms which are used by the underlying web application like Email verification, OTP, Captcha, 2FA, etc. An Attacker can perform a complete Account takeover of a Victim.

## STEPS TO REPRODUCE

1. Go to the domain: https://mamaearth.in/
2. Try to log in with any random number.
3. Intercept the traffic to the burp suite, 
   - Whenever you see the OTP traffic, right-click on it.
   - **Do intercept > Intercept this request.**
4. Changed the request with my own request.
5. Boom!!...Bypasses the OTP.

## PROOF OF CONCEPT

For better understanding, I have attached a video. [Watch here!](https://youtu.be/7p73ss2nHfg).


## Impact

An Adversary can carry out an Authentication Bypass attack and perform an Account Take Over. An attacker can succeed in the account takeover of any user without any privileges.





