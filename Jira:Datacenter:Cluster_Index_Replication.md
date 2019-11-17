If a *new* datacenter cluster member reports index replication lag:

1. Disable SAML auth  
1. Log into the alarming host directly  
1. Check index health at the "Rebuild Index" page. If the Jira node has a corrupted index, disable in load balancer and run a foreground re-index.