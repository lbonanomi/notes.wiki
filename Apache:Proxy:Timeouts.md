If [[[[Jira]]]] is timeing-out on large file uploads:

```
        Timeout 5400
        ProxyTimeout 5400
```

```
        <Proxy balancer://pinky>
                BalancerMember http://inky:8080 route=one   timeout=600
                BalancerMember http://blinky:8080 route=two   timeout=600
                BalancerMember http://sue:8080 route=three timeout=600
        </Proxy>

        ProxyPass       /       balancer://jpinky/ stickysession=ROUTEID     timeout=600
```