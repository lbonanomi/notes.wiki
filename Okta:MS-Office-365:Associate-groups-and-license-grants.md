```
curl -s -H "authorization: SSWS $OKTA_TOKEN" "https://corp.mongodb.com/api/v1/apps/0oa2n30od7HuXbPIf297/groups" | jq -r .[].id | while read id
do
	NAME=$(curl -s -H "authorization: SSWS $OKTA_TOKEN" "https://corp.mongodb.com/api/v1/groups/$id" | jq -r .profile.name)
	LICENSES=$(curl -s -H "authorization: SSWS $OKTA_TOKEN" "https://corp.mongodb.com/api/v1/apps/0oa2n30od7HuXbPIf297/groups/$id" | jq -r .profile.roles | tr "\n" ",")

	printf "$NAME\t$LICENSES\n"
done
```