1. Version 1 with no input
```bash
#!/bin/bash

while read line; do
# reading each line
cat $line
done < <(grep -l "system" $(grep -l "log" /home/ubuntu/test2/*)) > out5.txt

```

or with pipe as input

```bash
#!/bin/bash

grep -l "system" $(grep -l "log" /home/ubuntu/test2/*) | while read line; do
# reading each line
cat $line
done > out6.txt

```

Explanation:
1. `-l` output is filename not fileline
2. `$()` run another grep and output to first grep

