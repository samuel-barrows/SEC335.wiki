** Getting the account information
  Password hashes are stored in the ~/etc/shadow~ file on Linux
  systems. Something we also need for these hashes is the users
  associated. We'll want to grab ~/etc/passwd~ at the same time.
** ~/etc/shadow~ Format
   ~/etc/shadow~ is a file that stores the password hashes of user
   accounts. Each user has a few fields as per the following:

   #+BEGIN_SRC
   Username:Password:LastChanged:Minimum:Maximum:Warn:Inactive:Expire
   #+END_SRC

   A lot of the time, most of these will not even have information,
   but the two entries are most important to us. The ~Password~
   section of ~/etc/shadow~ is broken down further into more fields:

   #+BEGIN_SRC
   $id$salt$hashedpass
   #+END_SRC

   The ID will tell us the algorithm used to hash the password. You
   can read more about that here:
   https://www.cyberciti.biz/faq/understanding-etcshadow-file/
** unshadow
   In order to create a database of hashes that our tools can read, we
   can use the ~unshadowed~ utility to combine our ~passwd~ and
   ~shadow~ files together.

   #+BEGIN_SRC bash
   unshadow PASSWD SHADOW > DB
   #+END_SRC
