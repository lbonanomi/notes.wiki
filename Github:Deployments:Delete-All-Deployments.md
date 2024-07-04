

`curl -ns https://api.github.com/repos/botonomi/doozer/deployments | jq -r .[].url | while read d; do ds=$(curl -ns $d/statuses | jq .[].url); curl -ns -X POST -d '{ "state":"inactive" }' $ds; curl -ns -X DELETE $d; done;`