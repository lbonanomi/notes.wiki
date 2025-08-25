Gradle wants an Internet connection, and doesn't respect $HTTP_PROXY

```bash
systemProp.http.proxyHost=devproxy.WHEREVER.com
systemProp.http.proxyPort=82

systemProp.https.proxyHost=devproxy.WHEREVER.com
systemProp.https.proxyPort=82
```
