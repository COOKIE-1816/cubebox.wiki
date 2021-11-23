Creating more users may be useful sometimes.  
Etc. when you are a school with students or company with employees.
***
It can be done by running command prompt as administrator or owner. Then enter this command:
```
usr -generate <parameters>
```
# Parameters
* `-n:"user name"` specifies an user name which you can see on login screen
* `-u:"username to identify on computer"` specifies username
* `-p:"mostSeceretPassword1234"` optional but recommended - specifies the password
* `-e` optional - requests user to change password after first login (must be used with `-p`)
* `-permission:<int>` specifies user permissions and type
## Permissions INT
Here is a list of permissions
### 2182
Allows user to **use** computer but **not to write** to hard drive
### 2331
Allows user to **login after admin confirmation**
### 4429
Allows user to login for **one time** with expiration after 48 hrs
### 4481
Quest
### 5220
Normal user
### 5302
Child account
### 5413
Teenager account
### 5422
Child account without parental controls
### 5481
Teenager account without parental controls
### 6921
Administrator account
### 6984
Owner account
### 6969
System account
### 6970
Recovery account
