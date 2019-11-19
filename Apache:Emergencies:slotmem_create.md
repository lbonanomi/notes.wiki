Apache proxy balancers choking with errors like below:

```
[proxy_balancer:emerg] [pid 51311] (22)Invalid argument: AH01185: worker slotmem_create failed
[:emerg] [pid 51311] AH00020: Configuration Failed, exiting
```

may be rectified by removing `/var/run/httpd/*.shmem` files