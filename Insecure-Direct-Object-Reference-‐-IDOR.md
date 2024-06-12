# IDOR - Insecure Direct Object Reference

### Overview of the vulnerability:
We try to find the endpoint with a user-id/guid, or some sort of identification and it'll execute & respond. In this case, it's looking for the user ID of the Owner. An application that is not vulnerable will not let you change to another user’s ID(admin-invited user), but if it is vulnerable, the IDOR bug would enable a malicious user to enumerate and modify the data. So the simple version is, that being able to modify/view other users' info from simply changing one value, typically an integer value, is an IDOR.


STEPS TO REPRODUCE:
1) Create an account https://evbox.everon.io/
2) Invite user from the invite user Option (Please refer to the POC below).
3) First find the user ID of the Owner(John Smith) account, the admin invited the user account and copied it into the notepad.
4) Now In the Owner account, Go edit the profile page and try to make changes.
5) Turn on the burp suite before you click save.
6) In Burp suite traffic change the user id of the Owner to admin.
7) The changes will be reflected in the Owner Account.


### PROOF OF CONCEPT:
For Better Understanding, [watch the video]( https://youtu.be/hFoXNxUhCdQ)


### IMPACT:
Insecure Direct Object References (or IDOR) is a simple bug. When exploited, it can provide attackers, the ability to modify information.
