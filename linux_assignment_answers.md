# Linux Command Line Assignment

## 1. Basic navigation

```bash
pwd
ls -la
cd ~
```

`pwd` prints the current working directory. `ls -la` lists all entries, including hidden files, in long format. `cd ~` moves to the home directory.

## 2. Directory creation

```bash
mkdir -p ~/linux_assignment/documents ~/linux_assignment/scripts
cd ~/linux_assignment
```

The first command creates `linux_assignment` and its two subdirectories. The second moves into the assignment directory for the commands in questions 3-7.

## 3. File creation and viewing

```bash
touch notes.txt
echo "Linux practice" > notes.txt
cat notes.txt
```

## 4. Copying and moving files

```bash
cp notes.txt notes_backup.txt
mv notes_backup.txt documents/
```

## 5. File and directory information

```bash
file notes.txt
ls -l notes.txt
ls -lh
```

`file` identifies the file type, `ls -l` displays permissions, and `ls -lh` lists file sizes in human-readable units.

## 6. Searching for text

```bash
printf "Asha\nRavi\nMina\n" > students.txt
grep "Ravi" students.txt
```

The first command creates `students.txt` with three names. The second searches it for `Ravi`.

## 7. Permissions

```bash
chmod 700 scripts
```

`700` gives the owner read, write, and execute permissions (`rwx`). The group and others receive no permissions (`---`).

## 8. User and system information

```bash
whoami
uname -a
df -h
```

`whoami` displays the current username, `uname -a` displays Linux system and kernel information, and `df -h` displays disk usage in human-readable units.

## 9. Process management

```bash
ps aux
kill -TERM 1234
```

`ps aux` lists running processes. To stop a process safely, replace `1234` with its PID and send `SIGTERM` using `kill -TERM PID`; this asks it to shut down cleanly. Use `kill -KILL PID` only as a last resort if it does not stop, because that forces it to terminate immediately.

## 10. Package management on Ubuntu

```bash
sudo apt update
sudo apt install tree
tree --version
```

`sudo apt update` refreshes the package list, `sudo apt install tree` installs the utility, and `tree --version` verifies the installation by printing its version.

