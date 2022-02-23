  Single User Mode is a very useful option to set when we need to get
  into a system. When you have physical access to the machine (and the
  machine doesn't have encryption), then you can simple edit the Grub
  menu to boot single user into a bash shell.

  The GRUB menu can be access by pressing space bar during the boot
  process of the system. In this menu, you can press /e/ with Kali
  GNU/Linux selected. Then, you can add the word "single" and the
  option ~init=/bin/bash~ to the end of the line that starts with
  ~linux~. Pressing Ctrl+X at this point will send you to the single
  user shell. Once you have mounted the root dir with the following:

  #+BEGIN_SRC bash
  mount rw -o remount / 
  #+END_SRC

  Then you can change the root password, change user passwords, or do
  whatever you need to do on the system.
