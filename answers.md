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
