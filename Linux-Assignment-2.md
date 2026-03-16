# 1. Create a file fl02.txt with following text
Linux is a powerful open-source operating system based on Unix architecture.
It is widely used in servers, cloud computing, and enterprise environments.
Linux supports multiuser and multitasking capabilities efficiently.
It is known for its stability, security, and high performance.
The Linux kernel was created by Linus Torvalds in 1991.
There are many Linux distributions such as Ubuntu, Red Hat, and CentOS.
Linux provides a strong command-line interface for system administration.
It supports various file systems like ext4, XFS, and Btrfs.
Most supercomputers and large data centers run on Linux.
Due to its flexibility and customization options, Linux is highly preferred by
developers and IT professionals.

**To Creat File Command is - Cat >fl02.txt**

**To View the Created File Command is :- Cat fl02.txt**

<img width="679" height="432" alt="image" src="https://github.com/user-attachments/assets/ac2088c0-1b0d-4443-b9cd-f427235812e8" />

## 2.Find the No. of lines , No. of words and No. of character in the above file

**To find  the No. of Lines, No. of Words and No. of Character in file Use Command
Command :- wc fl02.txt**

<img width="641" height="286" alt="image" src="https://github.com/user-attachments/assets/57f137b4-725a-435e-9a08-e9f28e53c16a" />

## 3.change the permission of the above file as following
owner rwx group user rw- and public r-x

**To Change permission use Command :- chmod 765 fl02.txt**

<img width="517" height="725" alt="image" src="https://github.com/user-attachments/assets/be5bdd03-1720-40ce-a549-993a3c42ca31" />

## 4.copy the file to project directory with a different name as flie.txt

**To Copy the  file to project directory with a different name as file.txt use Command :- 
cp fl02.txt project/file.txt**

**To View Copy File use command :- ls -l project**


<img width="489" height="508" alt="image" src="https://github.com/user-attachments/assets/2812e1f4-0618-46ec-8aba-7f879dc7c346" />

## 5.copy project directory into u01 directory

**To Copy Project Directory into u01 directory**

**Use Command :- cp -R project u01**

**To View Copied Directory in u01 Directory Use Command :-  ls -l u01**

<img width="436" height="215" alt="image" src="https://github.com/user-attachments/assets/c91c8807-bf11-4e5f-aad8-3d048248ed4a" />


## 6.Hide project directory

**To Hide Project Directory Command :- mv project .project**

**To See directory hide or not use Command :-  ls -l**

<img width="445" height="723" alt="image" src="https://github.com/user-attachments/assets/f790d617-043e-464f-8e43-89aded1404af" />

## 7.Unhide project directory

** Unhinde project directory command :- mv .project project**

**To See directory unhide or not command :- ls -l**

<img width="581" height="730" alt="image" src="https://github.com/user-attachments/assets/d0e55ecb-028a-4bee-8abf-37f52c171b2f" />


## 8.rename project directory as project_new

**Command :- mv project project_new**

** To See the Change Use Command :- ls -l**

<img width="469" height="728" alt="image" src="https://github.com/user-attachments/assets/0ac11e2d-f66e-4dab-b407-f9266ae0a1d1" />


## 9.Remove project_new directory

**Command :- rm -R project_new**

**To see directory remove or not command :- ls -l**

<img width="455" height="725" alt="image" src="https://github.com/user-attachments/assets/c401474d-1ee4-40dc-909f-614d96d24d31" />


## 10.search linux word in the file fl02.txt

**Command grep -R linux fl02.txt (i- use for ignoring case sense uppercase or lowercase**

<img width="645" height="187" alt="image" src="https://github.com/user-attachments/assets/ddc7f89a-44c0-4c0e-aa06-551ff1670aae" />

## 11.Display all lines from file fl02.txt except the lines with word linux

**Command :- grep -iv linux fl02.txt**

<img width="661" height="421" alt="image" src="https://github.com/user-attachments/assets/126744bf-01b5-4ba8-a437-467b8ca13c6b" />


