# How to sign into a server<br>
## 1. The first thing you will need is a terminal application<br>
### A. Mac users, you have this already (Terminal). Finder > Terminal
### B. Windows users, you have several options. I prefer MobaXterm, PuTTy, or GitBash.
#### [PuTTy](https://www.putty.org/)<br>
#### [MobaXterm -- has a nice little window built in!](https://mobaxterm.mobatek.net/)<br>
#### [GitBash](https://git-scm.com/downloads)<br>
## 2. File transfer drag/drop applications:<br>
#### [FileZilla -- for any platform](https://filezilla-project.org/)<br>
#### [WinSCP -- a nice application for Windows users](https://winscp.net/eng/download.php)<br>
## 3. Text editors<br>
#### [bbedit -- for mac users. You may already have this with you OS distribution.](https://www.barebones.com/products/bbedit/)<br>
#### [Notepad++ -- no, not the native "notepad" application!](https://notepad-plus-plus.org/downloads/)<br>

## 4. OK, now you have your terminal application open. Now what? you should see the following:
```bash
[cfb0001.LSB5218] >

### or something like that...
```
### Let's log into a server:
```bash
### General usage below. You will use YOUR username, my server address, etc.
ssh username@servername.server.address.edu

### Now, enter your case-sensitive password.
### Once you have successfully logged in, to may need to type:
bash

### This will enter you into the bash shell (before you might have just been in the Linux system but not in bash)
```
### Now, try out the following commands:

```bash
man
man ls
man grep
clear
history
date
whoami
id
groups
who
last
hostname
w
uname
ls
ls -l
ls -a
touch file1.txt
ls
cp file1.txt file2.txt
ls
mv file2.txt file3.txt
ls   # to see what just happened -- how does it compare to 'cp'?
head file1.txt # this is a blank file!
echo "How's it going?" >> file1.txt
head file1.txt
cat file1.txt
echo "ATGGTGACGTGCAAACGTGTGTGTGTGTGTGTG" > file2.txt
head file2.txt
cat file1.txt file2.txt > file3.txt ; head file3.txt
less file3.txt    # press 'q' to quit
top   # list all current processes. This allows you to check who is running what. press 'q' to exit.
htop  # A super fancy version of top. Use this to monitor RAM usage across multiple cores on a server. Press 'F10' button to exit
# kill ### DON'T enter this now, but this is how you stop a particular process
ln   #make links between files
pwd
cd ..
ls
pwd
cd -
pwd
mkdir new_directory
ls new_directory







