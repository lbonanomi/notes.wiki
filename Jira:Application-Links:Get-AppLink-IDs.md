In case of this logged error:

```
2020-05-04 06:57:00,286 http-nio-8080-exec-7 url:/rest/viewIssue...eLink/render/73820 
username:lbonanomi ERROR lbonanomi 417x178458x1 1btvdnj 10.117.4.22,10.178.5.26 
/rest/viewIssue/1/remoteIssueLink/render/73820 
[c.a.j.p.v.issuelink.rest.RemoteIssueLinkResource] Error occurred while generating final HTML 
for remote issue link: [[[[Java]]]].lang.IllegalArgumentException: No Application Link found for the 
given Application Id: 4ce2f6ab-f521-3587-9788-1cb7f44da2c9
```

Find all application links:
```sql
SELECT SUBSTR(a.property_key,16,36) as "Application Key", b.propertyvalue as "Application Name" FROM propertyentry a join propertystring b on a.id=b.id where a.property_key like 'applinks.admin%name';
```