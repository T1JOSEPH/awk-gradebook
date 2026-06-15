## Task 1

Command:
awk -F',' 'NR>1{c++} END{print c}' Lab03-data.csv

Result:
322

Explanation:
The command skips the header using NR>1 and counts each submission with a counter. The END block prints the total number of submissions in the file.

## Task 2

Command:
awk -F',' 'NR>1{seen[$1]=1} END{print length(seen)}' Lab03-data.csv

Result:
14

Explanation:
An associative array named seen stores each student name only once. The END block uses length(seen) to count the number of unique students.

## Task 3

Command:
awk -F',' 'NR>1 && $3=="FINAL" {printf "%-10s %3d\n", $1, $4}' Lab03-data.csv

Result:
Jackson    169
Kenji      162
Shane      193
Noah       116
Lucia      200
Priya      159
Andrew     123
Diana      152
Maria      152
Eliza      141
Tomas      163
Sam        152
Ava        172
Chelsey    142

Explanation:
The condition $3=="FINAL" selects only the FINAL assignment records. The printf statement formats the student name left-aligned and the score right-aligned in columns.

## Task 4

Command:
awk -F',' 'NR>1 && $4 < ($5*0.60) {c++} END {print c}' Lab03-data.csv

Result:
50

Explanation:
The command compares the score ($4) with 60% of the maximum score ($5). Each failing submission is counted, and the END block prints the total number of failing submissions.

## Task 5

Command:
awk -f per_assignment.awk Lab03-data.csv

Result:
Name       Low   High  Average
H01        46    100   82.71
H02        55    100   77.57
...
Q07        12    20    15.36

Explanation:
The script uses associative arrays indexed by assignment name. It stores the minimum score, maximum score, total score, and count of submissions for each assignment. In the END block it prints the statistics and calculates the average with two decimal places.

Script:
per_assignment.awk
