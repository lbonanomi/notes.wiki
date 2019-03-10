# Assorted Opinions and Maxims for Jira Engineering

> *In every real man a child is hidden that wants to play.*  
> -Friedrich Nietzsche  

## What's this?
Various hints and instructions for the installation, engineering and management of Atlassian's Jira project management system.  

If it didn't need a complete [script](https://github.com/lbonanomi/scripts/#atlassian-jiracrowd-things) it ended-up here.

[[Jira User and Directory Management]]  
[[Jira Plugins]]  
[[Jira Email]]
[[Jira and Selenium]]


### Misc Jira scripting

**Get a WebSudo Token for cURL**

```
curl -s -o /dev/null -k -c cookies.txt -d "os_username=$jira_username&os_password=$jira_password" https://jira.company.com/login.jsp;
TOKEN=$(awk '!/^#/ && !/^$/ { print $NF }' cookies.txt)
```