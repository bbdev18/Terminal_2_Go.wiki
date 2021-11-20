```bash
#!/bin/bash
filename=$1
while read line; do
# reading each line
cat $line
done < $filename > output3.txt
```

`$ while read line; do echo $line; done < company.txt`

Ref: https://linuxhint.com/read_file_line_by_line_bash/