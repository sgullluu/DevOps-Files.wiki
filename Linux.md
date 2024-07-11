
# Bash Scripting Guide

Basic Commands:
## 1. ls - List Directory Contents

The `ls` command lists information about files and directories in the current directory.

### Usage

```bash
ls [options] [file/directory]
```

**Options**

-l: Long listing format, showing detailed information about files.

-a: Include hidden files and directories (those starting with .).

-h: Show file sizes in a human-readable format.

-t: List files sorted by modification time

- ls / - List the contents of the root directory

Example
```bash
ls -l
ls -a /home/user
```

```csharp
public class HelloWorld {
    public static void main(String[] args) {
        System.out.println("Hello, World!");
    }
}
```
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
