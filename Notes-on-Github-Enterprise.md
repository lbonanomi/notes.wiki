# Lessons Learned Managing a GHE Instance

## What's this?

Hopefully a few helpful notes for support engineers who have been assigned issues with Github Enterprise. These nuggets are won from practical experience (and exactly *zero training or theoretical basis*) with a fairly-standard build of GHE 2.10/2.12/2.14 that was migrated from LDAP to SAML auth on my watch. YMMV, remember to floss.

* [[GHE-Emergency-Procedures]]
* [[Integrations and External Programs]]  
* [Ergonomics & Annoyances](Ergonomics-and-Annoyances)  


### Integrations and External Programs

  
  
### Abuse Throttle

* "The Abuse Throttle" can make stability problems ***much worse*** in a large corporate network. Unauthenticated API calls will have their ```rate_limit_key``` set to the caller's IP, and any user routed through that IP address will be treated as an abusive user. 
 
 
Admins on networks that segregate traffic between PC and development networks with acess routers or firewalls please take note. 
  
  
  
### RESQUE

  * The maintenance queue pauses during backup executions
  
  

### State of upgrade

* Track upgrade status at /data/user/common/ghe-config.log