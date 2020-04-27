```
#!/usr/bin/bash

issue=$(basename $(pwd))

find . -type f | while read file
do
        echo "BASE: $file"
        filename=$(basename "$file")
        curl -D- -n -X POST -H "X-Atlassian-Token: no-check" -F "file=@$file" http://localhost:8080/rest/api/2/issue/$issue/attachments
done

```