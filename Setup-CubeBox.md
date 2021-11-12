# Set up CubeBox: 1.0.
Setup may appear scary to some people.  
It's not that scary but you have to follow all the instructions. 
## Setting up default user
First, let's fill the name:
```
xedit //System/owner/name.txt "Paste your name here"
```
Then, we'll fill the username:
```
xedit //System/owner/username.txt "Paste your username here"
ren -directory //Users/Administrator "Paste your username here"
```
Nice, now username is set. 
We now have to set a password. So use this command:
```
passwd "Paste your new password"
```
You will be also asked to re-enter password...
## Installing packages
In this step we will install additional features. 
If you don't want to, you can skip this step.
### Rooting device
Sometimes, it can be useful to have device rooted. 
If you know what are you doing, execute this:
```
apkg -root --install
```