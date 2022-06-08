## Grep Command

grep (global regular expression pattern)<br>

This command is used for searching a required pattern in a file<br>

**Create a file**<br>
_cat >cities_<br>
Hyderabad <br>
Delhi <br>
Mumbai <br>
Chennai <br>
Kolkata <br>
Hyderabad <br>
Delhi <br>
Kolkata <br>
Hyderabad <br>
Delhi <br>
Kolkata <br>

**To search use "grep"**<br>

_grep "Chennai" cities_ <br>
**output:** <br>
Chennai <br>

_grep "Hyderabad" cities _ <br>
**output:** <br>
Hyderabad <br>
Hyderabad <br>
Hyderabad <br>

## grep command options

## -i  -->Ignores case sensitiveness in searching pattern <br>
**example:**<br>

_grep "delhi" cities_ <br>
**output:** no results  <br>

_grep -i "delhi" cities_ <br>
**output:** <br>
Delhi <br>
Delhi <br>
Delhi <br>

## -n --> Displays line numbers along with matched pattern <br>

_greo -n "Delhi" cities_ <br>
**output:** <br>
2:Delhi <br>
7:Delhi <br> 
10:Delhi <br>

## -c  --> Count number of times a searching pattern exists <br>

_grep -c "Hyderabad" cities_ <br>
**output:** <br>
3 <br>

## -v  --> (verbose) Displays lines that does not match with the pattern <br>

_grep -v "Delhi" cities_ <br>
**output:** <br>
Hyderabad <br>
Mumbai <br>
Chennai <br>
Kolkata <br>
Hyderabad <br>
Kolkata <br> 
Hyderabad <br> 
Kolkata <br>

## -l  --> Display the file names that matches the pattern (we can just display the files that contains the given string/pattern) <br>

grep "Delhi" cities cities1 <br>
cities:Delhi
cities:Delhi
cities:Delhi
cities1:Delhi
cities1:Delhi
cities1:Delhi
rajeswarip@DESKTOP-L6IQ400:~/demo2$ grep -l "Delhi" cities cities1
cities
cities1