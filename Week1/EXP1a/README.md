# Operating-System-lab-5Y7
It is an operating system lab
# Experiment 1(a): Practicing Basic UNIX Commands

## Aim
To practice basic UNIX commands.

## 1. GENERAL COMMANDS

```bash
# 1. Display current date and time
date
```

# Output:
![Date](images/date.png)

```bash
# 2. Display date only
date +%D
```
# Output:
![Date](images/dateD.png)

```bash
# 3. Display time only
date +%T
```

# Output:
![Time](images/dateT.png)

```bash
# 4. Display year
date +%Y
```

# Output:
![Year](images/dateY.png)

```bash
# 5. Display hour
date +%H
```

# Output:
![Hour](images/dateH.png)

```bash
# 6. Display current month calendar
cal
```

# Output:
![Calendar](images/cal.png)

```bash
# 7. Display calendar of a year
cal 2026
```

# Output:
![Year Cal](images/cal2026.png)

```bash
# 8. Display current user details
who am i
```

# Output:
![Who Am I](images/whoami.png)

```bash
# 9. Display operating system
uname
```

# Output:
![uname](images/uname.png)

```bash
# 10. Display kernel version
uname -r
```

# Output:
![Kernel Version](images/uname-r.png)

```bash
# 11. Display node name
uname -n
```

# Output:
![Node Name](images/uname-n.png)

```bash
# 12. Display given text
echo "Hello World"
```

# Output:
![Echo](images/echoHello.png)

```bash
# 13. Display home directory
echo $HOME
```

# Output:
![Home](images/echoHome.png)

```bash
# 14. Basic calculator
bc
```

# Output:
![Calculator](images/bc.png)

```bash
# 15. Display manual of a command
man ls
```

# Output:
![Manual](images/manls.png)

```bash
# 16. Display command history
history
```

# Output:
![history](images/history.png)

```bash
```

## 2. DIRECTORY COMMANDS

```bash
# 17. Display present working directory
pwd
```

# Output:
![PWD](images/pwd.png)

```bash
# 18. Create a directory
mkdir dir
```

# Output:
![Mkdir](images/mkdirdir.png)

```bash
# 19. Switch to home directory
cd
```

# Output:
![Home Directory](images/cd.png)


```bash
# 20. Move to parent directory
cd ..
```

# Output:
![Parent Directory](images/cd...png)

```bash
# 21. Remove empty directory
rmdir subdir
```

# Output:
![Rmdir](images/rmdir dir1.png)
```
## 3. FILE COMMANDS

```bash
# 22. Create a file with contents
cat > file1
```

# Output:
![Create File](images/catfile1.png)

```bash
# 23. List files and directories
ls
```
```bash
# 24. List hidden files
ls -a
```
```bash
# 25. Long listing
ls -l
```
```bash

# 26. Change file permissions
chmod 740 file1
```
# Output:
![All File](images/chmod740file1.png)


## Result
Thus, the basic UNIX commands were practiced and their outputs were verified successfully.
