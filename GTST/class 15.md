# introduction to Bash
*  What is bash?
* bash = Born again shell.
* it is a shell that is used to interact with your kernel
* what is a script
* script is a file that contain shell commands in a simple and clear algorithm.
* the original is sh- Bourne shell
# use of script
* script development
* automating tasks.
* simplifying you linux ability
* developing hacking scripts.
## starting with bash
* bash files van have ".sh" extensions but you can have it with out .sh too                                            
* the file need to have executable permissions.
* you can use any text editors u need.
## displaying output
* to start every bash scripts use shebang.
* to display outputs on bash you just do
   * echo " text here"
* to turn your project you can do:
     * /bin/bash hello.sh
     * ./hello.sh
     * hello -> need x
## variables
* exceptions:
     *  No space 
     *  never start with a number
     * use only double quotes 
* system variables
    * echo $SHELL
    * echo $PWD
    * echo $HOME
    * echo $PATH
# variables and data type
* as we saw the previous method they create strings only.
* so to create other date types we use declare
* ARRAY
     * arrays are lists or tuples in python.
     * syntax:
         1. var=("list1"list2""list3")
         2. to display echo
             * $[var[0]]
        3. to get all the elements
             * $[var[@]]
        4. to get the index
            * $[!var[0]]
        5. to get the length
            * $[#var[0]]
        6. to add element to the array
            * var[4]="list5"
        7. to remove from the array
            * unset var[3]
