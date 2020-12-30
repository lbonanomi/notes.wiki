#### Jira API Callers by-name/time:

`index=jira sourcetype=access_logs "/rest/api" | eval tent=if(like(field10, "https://YOUR.DOMAIN.NAME%"), "Referred", "Direct") | search tent=Direct | eval seive=if(like(field11, "Mozilla%"), "Browser", "Bot") | search seive=Bot | timechart count(field3) by field3 span=1m`

#### Jira Speed by Request Type:

`index=jira sourcetype=access_logs | where match(load_time,"\d") | eval load_time=(load_time/1000) | where field3 != "-" | rex field=field6 "(?<verb>.+?)\s(?<turnip>.+?)\sHTTP" | eval temp=split(turnip,"?") | eval radish=mvindex(temp,0) | timechart avg(load_time) by radish usenull=true`

#### Slow Rapid Boards:

`index=jira sourcetype=access_logs "GET /rest/greenhopper/1.0/xboard/work/allData.json" | where match(load_time,"\d") | search load_time < 60000 | search load_time > 1000 | fields rapidView,load_time | eval load_time=(load_time/1000) | timechart avg(load_time) by rapidView usenull=true`