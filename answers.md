## Task 1

Command:
awk -F',' 'NR>1{c++} END{print c}' Lab03-data.csv

Result:
322

Explanation:
The command skips the header using NR>1 and counts each submission with a counter. The END block prints the total number of submissions in the file.
