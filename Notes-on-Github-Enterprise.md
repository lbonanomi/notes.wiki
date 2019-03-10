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
  
### Ergonomics and Annoyances


#### Github Organizations

* Organization invitations from members who left the group are in a Twilight Zone where they cannot be accepted or deleted.
* A group mentioned in a repo CODEOWNERS file must have explicit write access to the repo to work properly.

#### GHE Username/Profile Links

* Clickable links for a username are driven by the named user's email address

#### Github Enterprise Auth

* A token with no permissions can clone repositories, but there is no such animal as a "read-only user"

#### Notifications

* *Organizations are users*, and can be disabled. If an organization *is* disabled, it *cannot* send notifications; usually manifested as issues with PR comments not being emailed to watchers.

#### Pull Requests

* Pull Requests can only be assigned to collaborators.  


* If a search shows code but serves 404 links, reindex the code @ ```https://$URL.com/stafftools/repositories/$ORG_NAME/$REPO_NAME/search```  

* OAUTH authentication (specifically for GitHub Desktop) will fail in strange ways if a user is provisioned without an email address.  


* If you have an internal CA, remember to append the intermediate certificate underneath the server PEM and upload this entire SSL package. Browsers have trust intermediary certs pushed by IT, the Java integrations do not.

Intermediate certificate errors look-like:

```
+com.sun.jersey.api.client.ClientHandlerException: javax.net.ssl.SSLHandshakeException: sun.security.validator.ValidatorException: PKIX path building failed: sun.security.provider.certpath.SunCertPathBuilderException: unable to find valid certification path to requested target
```

  

### State of upgrade

* Track upgrade status at /data/user/common/ghe-config.log