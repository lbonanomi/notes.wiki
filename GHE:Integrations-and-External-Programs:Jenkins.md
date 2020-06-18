

#### Interactions between [[GHE]] and GHE:

* You may make an end-run around a potentially bad .gitconfig with ```HOME="" [[GHE]] cmd```

* Use an alternate SSH key with ```GIT_SSH_COMMAND="ssh -i /$PATH_TO_SSH_KEY" [[GHE]] cmd```

* GHE trusts whatever is in .gitconfig, with potentially hilarious results. This is frequently demonstrated with nonsensical committer names.

* If you [[GHE]] mv or rename a file the log is restarted. Use ```[[GHE]] log --follow``` to track all changes.

#### Interactions between Jenkins and GHE:

* Jenkins pipeline scans process *every* tag and *every* branch of *every* repo of a target organization.  

***If you do not perform regular housekeeping on organizations Jenkins will hammer on the Api::RepoCommits API endpoint and potentially slow/crash a GHE instance.***