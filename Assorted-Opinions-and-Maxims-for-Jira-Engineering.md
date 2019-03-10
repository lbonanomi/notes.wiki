# Assorted Opinions and Maxims for Jira Engineering

> *In every real man a child is hidden that wants to play.*  
> -Friedrich Nietzsche  

## What's this?
Various hints and instructions for the installation, engineering and management of Atlassian's Jira project management system.  

If it didn't need a complete [script](https://github.com/lbonanomi/scripts/#atlassian-jiracrowd-things) it ended-up here.

[[Jira User and Directory Management]]  
[[Jira Plugins]]

### Jira email

**Jira emails can be customized by altering Velocity templates at:**  
```
atlassian-jira/WEB-INF/classes/templates/email/subject/*.vm
```


### Jira & Selenium

**Install DejaVu-Sans fonts packages on your JIRA hosts**

Otherwise you will get non-Roman characters, which will choke-out [Selenium](https://www.seleniumhq.org/)

![Jira displaying non-Roman characters](sources/images/Jira_Sanskrit.png)


```
yum install ghostscript;
yum install dejavu-fonts-common;
yum install dejavu-sans-fonts;
yum install dejavu-sans-mono-fonts;
yum install motif;
```

### Misc Jira scripting

**Get a WebSudo Token for cURL**

```
curl -s -o /dev/null -k -c cookies.txt -d "os_username=$jira_username&os_password=$jira_password" https://jira.company.com/login.jsp;
TOKEN=$(awk '!/^#/ && !/^$/ { print $NF }' cookies.txt)
```