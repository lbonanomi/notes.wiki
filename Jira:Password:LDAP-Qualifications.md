### Jira password qualifications

**Password Qualifications**

EMPLOYER's security team insists on a 90 day password expiration, after which an account gets a "must-change" flag in Active Directory. ***Accounts that "Must change password at next login" cannot log in to Jira until their password has changed***. 

Check reset times with an [LDAP call](https://github.com/lbonanomi/notes/wiki/LDAP-Last-Password-Reset) or a [python script](https://github.com/lbonanomi/scripts/blob/master/active_directory_last_password_reset.py).
