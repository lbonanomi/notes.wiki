On-appliance:

```bash
pgrep -af mysql
8622 gzip -d -cd /data/user/tmp/mysql.sql.gz
8623 /bin/bash /usr/local/bin/ghe-import-mysql
9360 /bin/bash /usr/local/bin/ghe-import-mysql
9361 /bin/bash /usr/local/bin/ghe-import-mysql
```