

# Basic Commands:
## 1. ls - List Directory Contents

The `ls` command lists information about files and directories in the current directory.

### Usage

```bash
ls [options] [file/directory]
```

**Options**

1. **-l**: Long listing format, showing detailed information about files.
1. **-a**: Include hidden files and directories (those starting with .).
1. **-h**: Show file sizes in a human-readable format.
1. **-t**: List files sorted by modification time
1. **-ls /**: - List the contents of the root directory

Example
```
ls -l
ls -a /home/user
```
## 2. cd - Change Directory
The cd command changes the current working directory.

### Usage
```
cd [directory]
```
### Example

```
cd /home/user/Documents
cd ..
```
## 3. mkdir - Make Directory
The mkdir command creates a new directory.

### Usage
```
mkdir [directory]
```
### Example
```
mkdir myfolder
```
## 4. cp - Copy Files and Directories
The cp command copies files and directories.

### Usage
```
cp [options] source destination
```
### Options
-r: Copy directories recursively.
### Example
```
cp file1.txt /tmp
cp -r myfolder /backup
```
## 5. mv - Move or Rename Files and Directories
The mv command moves or renames files and directories.

### Usage
```
mv [options] source destination
```
### Example
```
mv file1.txt file2.txt
mv file1.txt /tmp
```
## 6. rm - Remove Files and Directories
The rm command removes files and directories.

### Usage
```
rm [options] file/directory
```
#### Options
-r: Remove directories and their contents recursively.
-f: Force removal without confirmation.
### Example
```
rm file1.txt
rm -r myfolder
```
## 7. cat - Concatenate and Display Files
The cat command reads files sequentially and outputs them to the standard output.

### Usage

```
cat [options] file
```
### Example

```cat file.txt```


## 8. echo - Display Text
The echo command is used to display a line of text or a string of characters on the terminal.

### Usage
```echo [options] [string...]```

## Options
-n: Do not output the trailing newline.

-e: Enable interpretation of backslash escapes (e.g., \n for newline).
## Examples
Display a simple message:

```echo "Hello, World!"```
Use with options:

```echo -n "Today is "
echo "Monday"
```

## 9. touch - Create Empty Files and Update Timestamps
The touch command creates empty files or updates the access and modification timestamps of existing files.

### Usage
```
touch [options] [file...]
```
### Options
-a: Change only the access time.
-m: Change only the modification time.
-c: Do not create any files.
-d: Use a specified time instead of the current time.
### Examples
Create a new empty file:

```
touch newfile.txt
```
Update the timestamp of an existing file:

```
touch -m existingfile.txt
Notes
```
touch is useful for creating placeholder files or updating timestamps for file management purposes.




## 10. man - Display Manual Pages
The man command displays the manual pages (documentation) for other commands in Linux.

### Usage

```man [command]```
## Example
Display manual page for ls command:


```man ls```
### Notes
Use man to get detailed information about command usage, options, and examples.
Press q to exit from the manual page viewer.
## 11. chmod - Change File Modes or Access Control
The chmod command changes the file mode (permissions) of files or directories.

### Usage

```chmod [options] mode file... ```
## Options
-R: Recursively change file modes of directories and their contents.

-v: Verbose mode, output a diagnostic for every file processed.

-c: Like verbose mode, but only print changes.

## Example
Change the permissions of a file:


```chmod u+x script.sh ```
Change permissions recursively:


```chmod -R 755 myfolder```
Notes
chmod is essential for controlling access to files and directories based on user, group, and others permissions.
Mode can be represented in symbolic notation (e.g., u+x, g-w) or numeric mode (e.g., 755, 644).



## Writing a File

- Use vi or vim: 

`vi filename.txt`

- Press i to enter insert mode, type content, press Esc to exit insert mode.
- type :w to write (save) the file.
- type :q to quit the editor.

## Difference between Touch and Vim

- touch: Creates an empty file or updates the timestamp of an existing file.
- vim: A text editor used to create and modify the content of a file.


## Shebang

- #!/bin/bash or #!/bin/sh specifies the interpreter to be used for executing the script.

## Ksh, Bash, and Dash

- ksh (KornShell): An advanced shell with scripting features and interactive use.
- bash (Bourne Again Shell): A widely-used shell that is backward-compatible with sh and includes many enhancements.
- dash (Debian Almquist Shell): A lightweight and fast POSIX-compliant shell.



## Executing a Shell Script

- Make the script executable and run it: 
 
`chmod +x script.sh `
`./script.sh`

## Granting Permissions

- Use the chmod command to change file permissions: 
`chmod 755 filename`

4-> read
3-> write
1-> execute

Checking Command History

- Use the history command: history

Creating Folders

- Use the mkdir command: mkdir new_folder

Changing Directory

- Use the cd command: cd /path/to/directory

Writing a Simple Shell Script

- A basic script example: #!/bin/bash echo "Hello, World!"

Checking CPU and RAM

- Use commands like top, htop, or free: top free -h

Top Command
