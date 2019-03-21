### Jira User directories and user management

**Password Qualifications**

EMPLOYER's security team insists on a 90 day password expiration, after which an account gets a "must-change" flag in Active Directory. ***Accounts that "Must change password at next login" cannot log in to Jira until their password has changed***. 

Check reset times with an [LDAP call](https://github.com/lbonanomi/notes/wiki/LDAP-Last-Password-Reset) or a [python script](https://github.com/lbonanomi/scripts/blob/master/active_directory_last_password_reset.py).


**PSQL Password Reset**

Force a new password "JiraPassword" to a local user in a Postgres-backed Jira instance

```update cwd_user set credential='{PKCS5S2}b3c19ePbQB4BAWzb6NogB7oTuSKOATvJxT1JP/1knh+fi1ZwJ8TGmnzmssJsBYvG' where user_name='JIRAP01';```

**Directory Precedence**

Users are authenticated by the first directory that their name appears-in. 

* Create a user in the local directory who's name duplicates a user in an LDAP/Active Directory to barge-in on existing accounts without external tools like Script-Runner.
* Jira with Crowd can be configured to "aggregate groups" to allow for group management without sharing LDAP write permissions.


**Have a Jira-internal admin user**

If the LDAP connector fails for whatever-reason having an internal user will allow an admin to log-in to a running instance to make repairs.


**Restrict Volume of Synced Active Directory Users**

Filter-out Active Directory users with a pwdLastSet value of '0'; they won't be able to log-in, anyway.


**Create a duplicate LDAP directory**

Create a duplicate user directory in a disabled state. You can't alter a directory you're logged-in through.