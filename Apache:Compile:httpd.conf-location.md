Apache httpd starts-up with /usr/local/apache2/conf/httpd.conf by default. This can be adjusted during build with an argument to `configure` as below:

```bash
SERVER_CONFIG_FILE="/etc/httpd/conf/httpd.conf"
```