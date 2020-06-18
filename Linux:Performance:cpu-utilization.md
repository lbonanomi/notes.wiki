> Sysadmin: "[[[[Jira]]]] is only running on one core"  
> You: `ps -p $(pgrep -f atlassian-[[[[Jira]]]]-standalone) -L -o pid,comm,psr,pcpu | sort -rnk4`  

*No*, it isn't.  

`mpstat -P ALL 5 5` to see realtimes.
