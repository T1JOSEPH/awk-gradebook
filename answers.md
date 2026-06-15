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

## Task 6

Command:
awk -f grades.awk Lab03-data.csv

Result:
Student    Percent    Grade
Shane         93.12 A
Diana         62.08 D
Kenji         86.45 B
Priya         71.04 C
Noah          63.08 D
Sam           72.90 C
Maria         79.57 C
Jackson       78.64 C
Ava           81.43 B
Eliza         84.16 B
Andrew        73.69 C
Tomas         82.22 B
Lucia         89.53 B
Chelsey       62.65 D

Explanation:
The script uses two associative arrays indexed by student name. One stores the total points earned and the other stores the total points possible. The percentage is calculated and an if/else chain assigns the appropriate letter grade.

Script:
grades.awk

## Task 7

Command:
./run.sh Lab03-data.csv

Result:
Student    Percent    Grade
Andrew        73.69 C
Ava           81.43 B
Chelsey       62.65 D
Diana         62.08 D
Eliza         84.16 B
Jackson       78.64 C
Kenji         86.45 B
Lucia         89.53 B
Maria         79.57 C
Noah          63.08 D
Priya         71.04 C
Sam           72.90 C
Shane         93.12 A
Tomas         82.22 B

Explanation:
The Bash script receives a filename as an argument, runs grades.awk on that file, removes the header from the awk output, sorts the student records alphabetically, and prints the header at the top.

Script:
run.sh
