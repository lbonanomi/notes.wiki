### Jira User passwords

**Password Qualifications**

EMPLOYER's security team insists on a 90 day password expiration, after which an account gets a "must-change" flag in Active Directory. ***Accounts that "Must change password at next login" cannot log in to Jira until their password has changed***. 

Check reset times with an [LDAP call](https://github.com/lbonanomi/notes/wiki/LDAP-Last-Password-Reset) or a [python script](https://github.com/lbonanomi/scripts/blob/master/active_directory_last_password_reset.py).


**PSQL Password Reset**

Force a new password "JiraPassword" to a local user in a Postgres-backed Jira instance

```update cwd_user set credential='{PKCS5S2}b3c19ePbQB4BAWzb6NogB7oTuSKOATvJxT1JP/1knh+fi1ZwJ8TGmnzmssJsBYvG' where user_name='JIRAP01';```