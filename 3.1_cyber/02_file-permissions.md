# Understanding File Permissionschmod 777 secret.txt
ls -l secret.txt

## Task 1 --- Create a File

Run:

    touch secret.txt
    ls -l secret.txt

### Screenshot

(Add screenshot here)

### Questions

1.  Who owns the file?
Ans:- pithinkers owns secret.txt
2.  What are the default permissions?
Ans:- -rw-rw-r--(664). The owner and group could read and write the file, and other user could only read it.
### Reflection

Why is file ownership important in Linux systems?
Ans:- Linux uses file ownership and permissions to control who can read or modify a file. This hepls protect private files from unauthorised access.
------------------------------------------------------------------------

## Task 2 --- Restrict File Permissions

Run:

    chmod 600 secret.txt
    ls -l secret.txt

### Screenshot

(Add screenshot here)

### Questions

1.  Who can read the file now?
Ans:- The owner, pithinkers, has permission to read and write secret.txt

2.  Who cannot access it?
Ans:- Other members of the pithinkers group and all other ordinary users have no permissions on the file.


------------------------------------------------------------------------

## Task 3 --- Open Permissions (Security Risk)

Run:

    chmod 777 secret.txt
    ls -l secret.txt

### Screenshot

chmod 600 secret.txt
ls -l secret.txt(Add screenshot here)

### Questions

1.  Who can access the file now?
Ans:- The owner, group members and all other users have read, wrire and execute permission on secret.txt, provided they can reach it through its parent directories
2.  Why might this configuration be dangerous?
Ans:- This configuration might be dangerous because other users could read private information or overwrite the file@s contents. For a plain text file, execute permission is also unnecessary.

