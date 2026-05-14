#  bash input

* on bash we have 2 methods to accept input
* 1. Bash read
 read used to accept inputs while the script is running.
 syntax:
 *  read -p "txt to display" var
 * read -sP "password" var => used to accept the hidden texts like passwd.
 * read -a var => for accepting arrays(lists)
 * 2. Arguments
 * these helps to get input before the script starts
 * syntax: just use $0-$9 while you want to work with the input. 
 ## comments
 * if its single line we use #.
 * for multiple line comment:
     *  **<<COMMENTS **
          the comments the we want to put.
            COMMENTS.**  *this is how we open and close multiple line comments*  

## bash sleep
* sleep used to make a good waiting on our script.
* syntax:
     * *sleep<number>s.


## operations
to do mathematical operations you have to do $((expression))
we will use *let* keyword for assigning variables.
A. Arithmetic operation
     1. addition $((a + b))
     2. subtraction $((a - b))
     3. multiplication $((a * b))
     4. division $((a / b))
     5. exponential $((a ** b))
     6. modulo $((a % b))

B. Assignment operations
     1. increment "let a +=3"
     2. decrement "let a -=3"
     3. multiply "let a *= 3"
     4. divide "let a/= 4"


C. Comparison operation
can be alphabetic comparison.

# if else conditions
on bash er  don't have indentations but u finished writing the body u type "fi"
if you used [condition] => you will use alphabetic comparison
but  for strings you can use sign too
if u used ((condition)) => will use numeric comparison
