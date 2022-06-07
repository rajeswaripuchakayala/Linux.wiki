### What is the awk command?
awk is a scripting language, and it is helpful when working in the command line. It's also a widely used command for text processing.

When using awk, you are able to select data – one or more pieces of individual text – based on a pattern you provide.

For example, some of the operations you can do with awk are searching for a specific word or pattern in a piece of text given, or even select a certain line or a certain column in a file you provide.

### The Basic Syntax of the awk command
awk '{action}' your_file_name.txt

### How to create a sample file

cat > information.txt
**firstName       lastName        age     city       ID**

Thomas          Shelby          30      Rio        400
Omega           Night           45      Ontario    600
Wood            Tinker          54      Lisbon     N/A
Giorgos         Georgiou        35      London     300
Timmy           Turner          32      Berlin     N/A

**To display the table we can use 2 formats**
1) cat information.txt
2) awk '{print}' information.txt'

**The table looks like below**
**firstName       lastName        age     city       ID**

Thomas          Shelby          30      Rio        400
Omega           Night           45      Ontario    600
Wood            Tinker          54      Lisbon     N/A
Giorgos         Georgiou        35      London     300
Timmy           Turner          32      Berlin     N/A