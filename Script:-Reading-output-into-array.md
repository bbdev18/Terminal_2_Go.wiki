Ref: https://www.baeldung.com/linux/reading-output-into-array

1. First do command substitution:
`my_array=( $(command) )`
The brackets around $() initializes it as an array

2. 
```bash
$ seq 5
1
2
3
4
5
$ my_array=( $(seq 5) )
$ declare -p my_array
declare -a my_array=([0]="1" [1]="2" [2]="3" [3]="4" [4]="5")
```
We use the Bash built-in declare with the -p option to examine the array. It shows that the array has been initialized as we expected. But this won't cater for spaces and wild cards.

3. Use readarray:
```
$ readarray -t my_array < <(seq 5)
$ declare -p my_array
declare -a my_array=([0]="1" [1]="2" [2]="3" [3]="4" [4]="5")

$ readarray -t my_array < <(seq -f 'Num %g' 5)
$ declare -p my_array
declare -a my_array=([0]="Num 1" [1]="Num 2" [2]="Num 3" [3]="Num 4" [4]="Num 5")

$ ls -1
Number.app.log.4
Number.app.log.5

$ readarray -t my_array < <(seq -f 'Num*%g' 5)
$ declare -p my_array
declare -a my_array=([0]="Num*1" [1]="Num*2" [2]="Num*3" [3]="Num*4" [4]="Num*5")
```

Explanation:
The output above shows that readarray -t my_array < <(COMMAND) can always convert the output of the COMMAND into the my_array correctly. This works no matter if the COMMAND output contains spaces or wildcard characters.

Now, let’s understand why it works.

The readarray reads lines from the standard input into an array variable: my_array. The -t option will remove the trailing newlines from each line. 

We used the < <(COMMAND) trick to redirect the COMMAND output to the standard input. The <(COMMAND) is called process substitution. It makes the output of the COMMAND appear like a file. Then, we redirect the file to standard input using the < FILE. 

Thus, the readarray command can read the output of the COMMAND and save it to our my_array.