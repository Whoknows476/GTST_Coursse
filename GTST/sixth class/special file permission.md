* there are another 4 special permission .
*  SUID bits(s): set user ID bit-add 4 in front of our numeric value
* SGID bit:  set group id bit : add 2 in front of our numeric value 
* Sticky bits(t): set other ID bit: add  1 in front of out numeric value
* these are permissions like the execute(x), but they will set the execute permission to the user who settled them.
* Example: if mr.A add suid bit to a program the any user can execute the program with permission of mr.A
   * meaning if root add suid bit on some programs then any user got that program they can run it as root without any sudo password. 
# package installation on linux
   * on the case of linux we use package managers
   * on debian based os it uses APT AND DPKG
   * package managers are a free-software user interface that work with an online server to handle the installation and removal of software on Debian and Debian-based Linux distro.
   * **the repository**: is the site that kali uses to 
   * advanced package tool{APT}
   * apt is free-software user interface that work with an online server to handle the installation and removal of software, and Debian-based Linux distributions.
   * the old one uses "apt-get"
   * package dependencies
   * a software can be built based on another program called 'MODULES'
   * so the program needs dependencies to be installed in order for it to work properly
   * common Linux repository errors
   1. could not get lock /var/lib...
   occurs when we try to run two apt at the same time
   2. unable to locate package
   *  when you miss spell the program name.
   * debian package manager(dpkg)
   * is an offline package managing program
   * packages on debian hace an extension ".deb".
   * flatpak
   * is a universal software packaging and distribution system for Linux desktop 
   * 