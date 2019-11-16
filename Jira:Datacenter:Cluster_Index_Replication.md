If a *new* datacenter cluster member reports index replication lag:

Disable SAML auth
Log into the alarming host directly
Check index health at the "Rebuild Index" page. If the Jira node has a corrupted index, disable in load balancer and run a foreground reindex.