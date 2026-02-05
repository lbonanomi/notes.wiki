```
subdomain:
  - ttl: 300
    type: CNAME
    value: http://a-CNAME-goes-here.
  - ttl: 172800
    type: MX
    values:
       exchange: smtp.google.com.
       preference: 1
```