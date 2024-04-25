What is a file descriptor? a unique number across a process, it's returned by `open`, `pipe` or of the sort functions. It represents a key or id to an i/o resource where we can read from or write to them (file, stdin, stdout, stderr, pipe, ...)

There are 3 opened file descriptors when starting a process: 0, 1, 2 (or STDIN_FILENO, STDOUT_FILENO, STDERR_FILENO) that are linked to the standard input, output and error output.

fd | file
---|-----
0 | STDIN
1 | STDOUT
2 | STDERR

When doing an `open`, a new fd is created.

fd | file
---|-----
0 | STDIN
1 | STDOUT
2 | STDERR
3 | text.txt

## Write an exec output into a file
If we want to execute a program and make its output to be written in a file, we need to redirect the output from STDOUT to text.txt. We achieve this by linking the fd 1 to the file stead of the STDOUT. For this type of file manipulation we use `dup` and `dup2`.
```c
int fd = open("text.txt", O_WRONLY | O_CREAT, 0777); // 0777 is a number in octal that represents the permissions when the file is created if it doesn't exist

// dup
int stdout_copy = dup(1); // creates fd:4, with file:STDOUT
int fd_copy = dup(fd); // creates fd:5, with file:text.txt
// not really useful right now, see dup2

// dup2
dup2(fd, 1); // closes 1, opens it again duplicating fd. resulting fd:1, with file:text.txt
```
The `dup2` takes in 2 arguments: the fd we want to duplicate, and the second is the value we want the fd to have.
`int  dup2(int fd_tocopy, int fd_tohave);`. It looks for `fd_tohave` in the list of open file descriptors. If it is there, it's going to close it and open it again duplicating `ft_tocopy`. It returns the fd we specified to have (`fd_tohave`).
- `dup2(fd, 1)` or `dup2(fd, STDOUT_FILENO)` duplicates `fd` using 1 as file descriptor, closing STDOUT beforehand. It returns 1. 

fd | file
---|-----
0 | STDIN
1 | text.txt ✨
2 | STDERR
3 | text.txt
4 | STDOUT
5 | text.txt

Now when we execute a `write` or any print, or execute a program using an `exec` function, the output is going to be printed using 1 that have the file linked, so the output is written in the file text.txt.

Don't forget to close the file descriptors that we are not using.
```c
close(stdout_copy);
close(fd_copy);
close(fd);
// exec(...)
```

fd | file
---|-----
0 | STDIN
1 | text.txt ✨
2 | STDERR





