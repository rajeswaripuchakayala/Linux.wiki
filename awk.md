### What is the awk command?
awk is a scripting language, and it is helpful when working in the command line. It's also a widely used command for text processing.

When using awk, you are able to select data – one or more pieces of individual text – based on a pattern you provide.

For example, some of the operations you can do with awk are searching for a specific word or pattern in a piece of text given, or even select a certain line or a certain column in a file you provide.

### The Basic Syntax of the awk command
_awk '{action}' your_file_name.txt_

### How to create a sample file

_cat > information.txt_
**firstName       lastName        age     city       ID**

Thomas          Shelby          30      Rio        400
Omega           Night           45      Ontario    600
Wood            Tinker          54      Lisbon     N/A
Giorgos         Georgiou        35      London     300
Timmy           Turner          32      Berlin     N/A

**To display the table we can use 2 formats**
1) _cat information.txt_
2) _awk '{print}' information.txt' (or) awk '{print }' information.txt_

**The table looks like below**
**firstName       lastName        age     city       ID**

Thomas          Shelby          30      Rio        400
Omega           Night           45      Ontario    600
Wood            Tinker          54      Lisbon     N/A
Giorgos         Georgiou        35      London     300
Timmy           Turner          32      Berlin     N/A

**If you would like each line to have a line-number count, you would use the NR built-in variable:**
_awk '{print NR, $0 }' information.txt_

1 firstName       lastName        age     city       ID
2 
3 Thomas          Shelby          30      Rio        400
4 Omega           Night           45      Ontario    600
5 Wood            Tinker          54      Lisbon     N/A
6 Giorgos         Georgiou        35      London     300
7 Timmy           Turner          32      Berlin     N/A

### How to print specific columns using awk

To have the first column printed, we use the command
_awk '{print }' information.txt_
firstName

Thomas
Omega
Wood
Giorgos
Timmy

To have the first and third columns printed, we use the command
_awk '{print , }' information.txt_
firstName age

Thomas 30
Omega 45
Wood 54
Giorgos 35
Timmy 32

To print the last field (the last column), you can also use $NF which represents the last field in a record:
_awk '{print $NF}' information.txt _
ID

400
600
N/A
300
N/A

### How to print specific lines of a column
_awk '{print }' information.txt | head -1 _
**output:** firstName

_awk '{print }' information.txt | head -3 _
**output:**
firstName

Thomas

### How to print out lines with a specific pattern in awk
_awk '/^O/' information.txt_
**output:**
Omega           Night           45      Ontario    600

_awk '/0$/' information.txt_
**output:**
Thomas          Shelby          30      Rio        400
Omega           Night           45      Ontario    600
Giorgos         Georgiou        35      London     300

_awk '! /0$/' information.txt_
**output:**
firstName       lastName        age     city       ID

Wood            Tinker          54      Lisbon     N/A
Timmy           Turner          32      Berlin     N/A

### How to use regular expressions in awk
_awk '/io/ {print $0}' information.txt_
**output:**
Thomas          Shelby          30      Rio        400
Omega           Night           45      Ontario    600
Giorgos         Georgiou        35      London     300

_awk '/io/ {print $0}' information.txt_
**output:**
Omega           Night           45      Ontario    600

_awk '/N\/A/' information.txt_
**output:**
Wood            Tinker          54      Lisbon     N/A
Timmy           Turner          32      Berlin     N/A

