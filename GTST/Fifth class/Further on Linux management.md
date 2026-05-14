# some common commands
* to change password for the users we created
* **sudo passwd username** 
* create new group 
* {sudo groupadd *user name*}
* add users to the group
* {sudo usermod -aG *groupname* }
* to delete user
* {sudo userdel -r *username*}
# sudoers file
the sudeor file is a file Linux and Unix administration use to allocate system right to system users
* the users you created doesnt have power to use sudo as the original one
* This because it is not added in the sudoers file
* in order to access this we use the command {sudo visudo}
# Linux file permission
every file on Linux have their own
* A. Owner
* B. permissions
* there is 5 main parts on the listing
*  permission
* owners
* date
* size
* filename
# ownership
is the owner of the file
* this have 2 kinds
* User
* Group
* To change the owner of file you can use the command{chown  user : group filename }
# permission
 * there are 3 types of permissions
 * read(r)
 * write(w)
 * execute(x)
 * the folders and files are differ with the 'd' and '_' on the beginning of the permission
 * there still the permission have three parts
 *   **user - group - other**
 * *user(u)* power of user defined in the ownership
 * other(o) power of other users
 * all(a) power of all which can be found in the 3 above owners
 * command to change permission of file
 * {sudo chmod  <option.> filename}
   # chmod command
 * this command helps to change file permission
 * those file permissions are read,write,execute.
 * each of the permissions have number representation
 * the parameter can be in number and symbols
 * # A. parameter in symbol
 * chmod  
 * # B. parameter in number
 * 