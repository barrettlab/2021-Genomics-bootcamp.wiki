# How to sign into a server<br>
## 1. The first thing you will need is a terminal application<br>
### A. Mac users, you have this already (Terminal). Finder > Terminal
### B. Windows users, you have several options. I prefer MobaXterm, and PuTTy.
#### [PuTTy](https://www.putty.org/)<br>
#### [MobaXterm -- has a nice little window built in!](https://mobaxterm.mobatek.net/)<br>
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
```