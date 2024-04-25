- Memory allocation: malloc, free
- Error handling: perror, strerror
  - 🔹perror - `void perror(const char *s);`. It finds the error message corresponding to the current value of the global variable errno and writes it, followed by a newline, to the standard error file descriptor.  If the argument `s` is non-NULL and does not point to the null character, this string is prepended to the message string and separated from it by a colon and space (“: ”); otherwise, only the error message string is printed.
  - 🔹strerror - `char *strerror(int errnum);`. It accepts an error number argument `errnum` and returns a pointer to the corresponding message string.

- file control: open, close, 
  - 🔹open - `int open(const char *path, int oflag, ...);`. The file name specified by `path` is opened for reading and/or writing, as specified by the argument `oflag`; the file descriptor is returned to the calling process. The `oflag` argument may indicate that the file is to be created if it does not exist (by specifying the O_CREAT flag).  In this case, the function requires an additional argument `mode_t mode` (see `chmod`).
  - open flags: 
    - O_RDONLY        open for reading only
    - O_WRONLY        open for writing only
    - O_RDWR          open for reading and writing
    - O_CREAT         create file if it does not exist
  - 🔹close - `int close(int fildes);`
- file I/O: read, write, ft_printf (or libft equivalent)
- file handling: access, dup, dup2, unlink
  - 🔹access - `int access(const char *path, int mode);`. It checks the accessibility of the file named by the `path` argument for the access permissions indicated by the `mode` argument.  The value of mode is either the bitwise-inclusive OR of the access permissions to be checked (R_OK for read permission, W_OK for write permission, and X_OK for execute/search permission), or the existence test (F_OK).
  - 🔹dup - `int dup(int fildes);`. It duplicates an existing object descriptor and returns its value to the calling process
     (fildes2 = dup(fildes)). The object referenced by the descriptor does not distinguish between fildes and fildes2 in any
     way.  Thus if fildes2 and fildes are duplicate references to an open file, read(2), write(2)
     and lseek(2) calls all move a single pointer into the file, and append mode, non-blocking I/O
     and asynchronous I/O options are shared between the references.  If a separate pointer into
     the file is desired, a different object reference to the file must be obtained by issuing an
     additional open(2) call.  The close-on-exec flag on the new file descriptor is unset.
  - 🔹dup2 - `int dup2(int fildes, int fildes2);`. In dup2(), the value of the new descriptor `fildes2` is specified.
     If fildes and fildes2 are equal, then dup2() just returns fildes2; no other changes are made to the existing descriptor.
     Otherwise, if descriptor fildes2 is already in use, it is first deallocated as if a close(2)
     call had been done first.
    ```c
    /* sending the output to another file */
    int fd = open(file, O_RDWR | O_CREAT, S_IRUSR | S_IWUSR);
    dup2(fd, 1);   // make stdout go to file
    dup2(fd, 2);   // make stderr go to file - you may choose to not do this
                   // or perhaps send stderr to another file
    close(fd);
    exec(...);
    ```
  - 🔹unlink - `int unlink(const char *path);` It removes the link named by path from its directory and decrements the link count of the file which was referenced by the link.  If that decrement reduces the link count of the file to zero, and no process has the file open, then all resources associated with the file are reclaimed.  If one or more process have the file open when the last link is removed, the link is removed, but the removal of the file is delayed until all references to it have been closed.

- processes: fork, execve, exit, pipe, wait, waitpid
  - 🔹fork - `pid_t fork(void);`. [fork](https://www.gnu.org/software/libc/manual/html_node/Creating-a-Process.html). The fork function creates a new process. If the operation is successful, there are then both parent and child processes and both see fork return, but with different values: it returns a value of 0 in the child process and returns the child’s process ID in the parent process. The new process (child process) is an exact copy of the calling process (parent process) except for the following:
    - The child process has a unique process ID.
    - The child process has a different parent process ID (i.e., the process ID of the parent process).
    - The child process has its own copy of the parent's descriptors.  These descriptors reference the same underlying objects, so that, for instance, file pointers in file objects are shared between the child and the parent, so that an lseek(2) on a descriptor in the child process can affect a subsequent read or write by the parent. This descriptor copying is also used by the shell to establish standard input and output for newly created processes as well as to set up pipes. 
      - The child process gets its own copies of the parent process’s open file descriptors. Subsequently changing attributes of the file descriptors in the parent process won’t affect the file descriptors in the child, and vice versa. See [Control Operations on Files](https://www.gnu.org/software/libc/manual/html_node/Control-Operations.html). However, the file position associated with each descriptor is shared by both processes; see [File Position](https://www.gnu.org/software/libc/manual/html_node/File-Position.html).
    - The child processes resource utilizations are set to 0; see setrlimit(2)

  - 🔹execve - `int execve(const char *path, char *const argv[], char *const envp[]);` more: [Executing a File](https://www.gnu.org/software/libc/manual/html_node/Executing-a-File.html). You can use this function to make a child process execute a new program after it has been forked. 
    - executes the file named by filename as a new process image.
    - The argv argument is an array of null-terminated strings that is used to provide a value for the argv argument to the main function of the program to be executed. The last element of this array must be a null pointer. By convention, the first element of this array is the file name of the program sans directory names. [Program Arguments](https://www.gnu.org/software/libc/manual/html_node/Program-Arguments.html)
    - the env argument lets you specify the environment for the new program explicitly. This should be an array of strings in the same format as for the `environ` variable. See [Environment Variables](https://www.gnu.org/software/libc/manual/html_node/Environment-Variables.html), and  [Environment Access](https://www.gnu.org/software/libc/manual/html_node/Environment-Access.html).
    - As the execve() function overlays the current process image  with a new process image, the successful call has no process to return to.
  - 🔹pipe - `int pipe(int fildes[2]);`. The pipe function creates a pipe and puts the file descriptors for the reading and writing ends of the pipe (respectively) into `filedes[0]` and `filedes[1]`. This allows the output of one program to be sent to another program: the source's standard output is set up to be the write end of the pipe; the sink's standard input is set up to be the read end of the pipe.  The pipe itself persists until all of its associated descriptors are closed.

  - 🔹exit - `void exit(int status);` It terminate a process. It makes the low-order eight bits of the status argument available to a parent process which has called a wait(2)-family function. Before termination, it performs the following functions in the order listed:
    1.   Call the functions registered with the atexit(3) function, in the reverse order of their registration.(FILO)
    2.   Flush all open output streams. (ensuring that any pending data in output streams is written out before the program terminates)
    3.   Close all open streams.
    4.   Unlink all files created with the tmpfile(3) function.
  - 🔹wait - `pid_t wait(int *stat_loc);`. This is a simplified version of waitpid, and is used to wait until any one child process terminates. The call: `wait(&status)` is exactly equivalent to: `waitpid(-1, &status, 0)`. If wait() returns due to a stopped or terminated child process, the process ID of the child is returned to the calling process.  Otherwise, a value of -1 is returned and errno is set to indicate the error.
  - 🔹waitpid - `pid_t waitpid(pid_t pid, int *stat_loc, int options);`. 
