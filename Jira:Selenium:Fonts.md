### Jira & Selenium

**Install DejaVu-Sans fonts packages on your JIRA hosts**

Otherwise you will get non-Roman characters, which will choke-out [Selenium](https://www.seleniumhq.org/) tests and display on a [[[[Linux]]]] browser like so:

![Jira displaying non-Roman characters](https://github.com/lbonanomi/notes/blob/master/jira/sources/images/Jira_Sanskrit.png)


```
yum install ghostscript;
yum install dejavu-fonts-common;
yum install dejavu-sans-fonts;
yum install dejavu-sans-mono-fonts;
yum install motif;
```