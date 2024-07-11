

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

```
man [command]
```
## Example
Display manual page for ls command:


```
man ls
```
### Notes
Use man to get detailed information about command usage, options, and examples.
Press q to exit from the manual page viewer.

## 11. chmod - Change File Modes or Access Control
The chmod command changes the file mode (permissions) of files or directories.

### Usage

```
chmod [options] mode file...
 ```
## Options
-R: Recursively change file modes of directories and their contents.

-v: Verbose mode, output a diagnostic for every file processed.

-c: Like verbose mode, but only print changes.

## Example
Change the permissions of a file:

```
chmod u+x script.sh
```

Change permissions recursively:

```
chmod -R 755 myfolder
```
### Notes
chmod is essential for controlling access to files and directories based on user, group, and others permissions.
Mode can be represented in symbolic notation (e.g., u+x, g-w) or numeric mode (e.g., 755, 644).

In the context of the chmod command in Linux and Unix-like operating systems, "modes" refer to the permissions that define who can read, write, or execute a file or directory. These permissions are crucial for controlling access to files and ensuring security on a multi-user system. Here's an explanation of the modes used with chmod:
###  Symbolic Modes
Symbolic modes allow you to modify permissions in a symbolic and human-readable way. Each permission is represented by a letter, and they can be combined to set or modify permissions for users (owner, group, others).

### User Types:

* u: User/Owner
* g: Group
* o: Others (everyone else)
* a: All (equivalent to ugo)

### Permission Types:

* r: Read
* w: Write
* x: Execute (for files, it means the file is executable; for directories, it means access to contents)
* X: Special execute (applies execute permission only if the file is a directory or already has execute permission for some user)

### Operators:

* +: Adds the specified permissions.
* -: Removes the specified permissions.
* =: Sets the exact permissions specified, overriding the existing ones.

### Examples of Symbolic Modes
Grant execute permission to the owner of a file:


``` 
chmod u+x myfile
 ```

Remove write permission from all (owner, group, others):


```
chmod a-w myfile
```
Set read and execute permissions for the owner and group:


```
chmod ug+rx myfile
```
Numeric Modes (Octal Representation)
Numeric modes provide a compact representation of permissions using a three-digit octal number. Each digit corresponds to permissions for owner, group, and others, respectively:

### Permissions:

* 4: Read (r)
* 2: Write (w)
* 1: Execute (x)
### Octal Values:

* 0: No permission
* 1: Execute only
* 2: Write only
* 3: Write and execute
* 4: Read only
* 5: Read and execute
* 6: Read and write
* 7: Read, write, and execute
Examples of Numeric Modes
Set read, write, and execute permissions for the owner, and read-only for group and others:


```
chmod 755 myfile
```

Set read and write permissions for owner, and read-only for group and others:


```
chmod 644 myfile
```
Understanding Permissions
* Read (r): Allows viewing the contents of a file or listing contents of a directory.
* Write (w): Allows modifying the contents of a file or creating, renaming, or deleting files within a directory.
* Execute (x): Allows executing a file as a program or accessing files and directories within a directory.
These permissions can be combined and manipulated using chmod to control access to files and directories on your system, ensuring security and proper management of resources.

## 11.Writing a File

- Use vi or vim: 

`vi filename.txt`

- Press i to enter insert mode, type content, press Esc to exit insert mode.
- type :w to write (save) the file.
- type :q to quit the editor.

## 12.Difference between Touch and Vim

- touch: Creates an empty file or updates the timestamp of an existing file.
- vim: A text editor used to create and modify the content of a file.


## 13.Shebang

- #!/bin/bash or #!/bin/sh specifies the interpreter to be used for executing the script.

###Ksh, Bash, and Dash

- ksh (KornShell): An advanced shell with scripting features and interactive use.
- bash (Bourne Again Shell): A widely-used shell that is backward-compatible with sh and includes many enhancements.
- dash (Debian Almquist Shell): A lightweight and fast POSIX-compliant shell.



## 14.Executing a Shell Script

- Make the script executable and run it: 
 

```
./script.sh

```
## 15. find - Search for Files and Directories
The find command searches for files and directories in a directory hierarchy.

### Usage

`find [path] [expression]`
### Examples
Find all .txt files in the current directory and its subdirectories:


`find . -name "*.txt"`

Find files larger than 100MB:


`find / -size +100M`

## 16. top - Display System Processes
The top command provides a dynamic, real-time view of running system processes.

### Usage

`top`

### Notes
* Press q to quit the top interface.

* Use h within top to get help.

## 17. free - Display Memory Usage
The free command shows the amount of free and used memory in the system.

### Usage

`free [options]`

Options
-h: Display the output in human-readable format.
-m: Show memory in megabytes.
-g: Show memory in gigabytes.
### Example

`free -h`

## 18. curl - Transfer Data from URLs
The curl command transfers data from or to a server using various protocols.

### Usage

`curl [options] [URL]`

### Options
-O: Save the file with the same name as the remote file.
-L: Follow redirects.
-d: Send POST data.
### Examples
Download a file:


`curl -O http://example.com/file.txt`

Send POST data:


`curl -d "param1=value1&param2=value2" http://example.com/resource`
## 19. wget - Download Files
The wget command retrieves files from the web.

### Usage

`wget [options] [URL]`
Options
-O: Specify the output file name.
-q: Quiet mode (no output).
-r: Recursive download.
### Examples
Download a file:


`wget http://example.com/file.txt`
Download a file and save it with a different name:


`wget -O newname.txt http://example.com/file.txt`

## 19. awk - Pattern Scanning and Processing Language
The awk command is a powerful text processing language.

### Usage

`awk 'pattern { action }' [file]`
Examples
Print the second column of a file:

`awk '{print }' file.txt`
Sum the values in the first column:

`awk '{sum += } END {print sum}' file.txt`
## 20. grep - Search Text
The grep command searches for patterns in files.

### Usage

`grep [options] pattern [file...]`
Options
-i: Ignore case.
-r: Recursive search.
-v: Invert match (select non-matching lines).
### Examples
Search for a pattern in a file:


`grep "pattern" file.txt`
Search recursively in a directory:


`grep -r "pattern" /path/to/directory`

## 20. set - Shell Built-in to Modify Environment
The set command is used to set or unset values of shell options and positional parameters.

### Usage

`set [options] [--] [arguments]`
### Options
-e: Exit immediately if a command exits with a non-zero status.
-x: Print commands and their arguments as they are executed.
-o: Enable or disable specific shell options.
### Examples
Exit on error:

`set -e`
Enable debugging mode:


`set -x`
Enable a specific shell option:


`set -o nounset ` 

# Treat unset variables as an error
## 22. Pipe (|) - Pass Output to Another Command
The pipe operator (|) is used to pass the output of one command as input to another command.

### Usage

command1 | command2
### Examples
List files and pass the output to grep to filter results:


`ls -l | grep "pattern"`
Count the number of lines in a file:

`cat file.txt | wc -l`
Notes
Pipes are useful for chaining commands and performing complex data processing.
### 3. Signal - Process Management
Signals are used to communicate with processes, often to instruct them to terminate or perform specific actions. The kill command is commonly used to send signals.

Usage

`kill [options] <pid>`
Common Signals
* SIGINT (2): Interrupt (usually generated by pressing Ctrl+C).
* SIGTERM (15): Terminate gracefully.
* SIGKILL (9): Forcefully kill a process (cannot be caught or ignored).
* SIGHUP (1): Hang up (can be used to restart a process).
``Examples
Send SIGTERM to a process:


`kill 1234`  # where 1234 is the process ID (PID)
Forcefully kill a process:


`kill -9 1234`
Send a specific signal to a process:

`kill -s SIGHUP 1234`
### Notes
Use ps or top to find process IDs (PIDs) if needed.