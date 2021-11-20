```bash
#!/bin/bash
filename=$1
while read line; do
# reading each line
cat $line
done < $filename > output3.txt
```