First principles, simplest tools.

From https://openstack.whatever_domain.com/horizon/project/access_and_security/ get the "Compute" endpoint

1. Fetch a token

```bash
curl -i -H 'Content-Type: application/json' -d '{ 
    "auth": { 
        "identity": { 
            "methods": [ "password" ], 
            "password": { 
                "user": { 
                    "name": "lbonanomi", 
                    "domain": { "name": "Default" }, 
                    "password": "LULZ_NO_PASSWORDS" } 
                } 
            }, 
            "scope": { 
                "project": { 
                    "name":"$TENANCY_NAME", 
                    "domain": { 
                    "id": "default"
                }
            }
        }
    }
}'  https://openstack.$DOMAIN.com:5000/v3/auth/tokens | awk '/X-Subject-Token/ { print $NF }'
```
  
2. Get 'Flavor' list
  
```bash
curl -s -H 'X-Auth-Token: $FETCHED_TOKEN' https://$COMPUTE_ENDPOINT/flavors | python -m json.tool
```
  
3. Get ISO
  
```bash
curl   -H 'Content-Type: application/json'  -H 'X-Auth-Token: $FETCHED_TOKEN' https://$COMPUTE_ENDPOINT/images | python -m json.tool
```
  
4. Boot
  
```bash
curl -s -X POST -H 'Content-Type: application/json'  -H 'X-Auth-Token: $FETCHED_TOKEN' -d '{ "server" : { "flavorRef" : "$FLAVOR", "name" : "NAME OF THE SERVER", "key_name": "$KEYNAME" , "accessIPv4": "1.2.3.4", "accessIPv6": "80fe::", "imageRef": "$IMAGE", "OS-DCF:diskConfig": "AUTO" }}'  https://$COMPUTE_ENDPOINT/servers
```
  
5. Get available IPs:
  
```bash
curl -i -H 'Content-Type: application/json' -d '{"auth":{"identity":{"methods":["password"],"password":{"user":{"name":"lbonanomi","domain":{"id":"default"},"password":"LULZ_NO_PASSWORDS"}}},"scope":{"project":{"name":"$TENANCY_NAME","domain":{"id":"default"}}}}}'  "https://openstack.$DOMAIN.com:5000/v3/auth/tokens?nocatalog"
```
  
6. Hang an IP on it
  
```bash
curl -s -X POST -H 'Content-Type: application/json'  -H 'X-Auth-Token: $FETCHED_TOKEN'   -d '{ 
    "addFloatingIp" : { 
            "address": "100.70.19.216"  
        } 
    }'  https://$COMPUTE_ENDPOINT
```