

`curl -ns https://api.github.com/repos/$ORG/$REPO/deployments | jq -r .[].url | while read d; do ds=$(curl -ns $d/statuses | jq .[].url); curl -ns -X POST -d '{ "state":"inactive" }' $ds; done; curl -ns -X DELETE $d;`