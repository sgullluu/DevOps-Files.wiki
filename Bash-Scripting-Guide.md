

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

## Creating a File

- Use the **touch** command:

 `touch filename.txt`


## Man Command

- Displays manual pages of other commands:
 
`man ls`

The man ls command outputs the manual page for the ls command in Linux. It provides detailed information about how to use the ls command, including its various options and arguments

## Writing a File

- Use vi or vim: 

`vi filename.txt`

- Press i to enter insert mode, type content, press Esc to exit insert mode.
- type :w to write (save) the file.
- type :q to quit the editor.

## Difference between Touch and Vim

- touch: Creates an empty file or updates the timestamp of an existing file.
- vim: A text editor used to create and modify the content of a file.

**Copying Content**

- Use the **cp **command: cp source_file destination_file
- For directories, use the -r option: cp -r source_directory destination_directory

## Shebang

- #!/bin/bash or #!/bin/sh specifies the interpreter to be used for executing the script.

## Ksh, Bash, and Dash

- ksh (KornShell): An advanced shell with scripting features and interactive use.
- bash (Bourne Again Shell): A widely-used shell that is backward-compatible with sh and includes many enhancements.
- dash (Debian Almquist Shell): A lightweight and fast POSIX-compliant shell.

## Echo Command

- Outputs text to the terminal: 

`echo "Hello, World!"`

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
