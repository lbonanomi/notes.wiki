### Emergency Procedures

#### Pre-Flight Checks Failing

Pre Flight Check failure pages on a formerly working instance are scary, but might not be a crisis. If the instance was crash-rebooted running ```ghe-config-apply``` will force the config files to be reloaded and services restarted on a GHE instance.

#### Pink Unicorn Error

If the front page of a GHE instance shows a Pink Unicorn:  

![Unicorn Head](https://github.com/lbonanomi/notes/blob/master/ghe/images/Unicorn.png)  

Check the state & fullness of filesystems on the appliance, this has been symptomatic of a filled disk before.

#### Deleted Repos

Restoring from ghe-backup archive

If a repository is too-long gone to be recovered from https://$INSTANCE/stafftools/$ORGANIZATION/$REPO, single repositories can be recovered from a backup snapshot. Extract both the repository and the network repository (../network.git) onto a fresh VM with a standalone git server.


#### LDAP 

LDAP auth will fail in puzzling ways if the ```user-groups``` option of ```github.conf``` doesn't have a tailing semi-colon.

