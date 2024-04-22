A new processes is created when `fork` is called. Due to the name of the fork function, the act of creating a new process is sometimes called forking a process. 

Each new process (the child process or subprocess) is allocated a process ID, distinct from the process ID of the parent process.

A newly forked child process continues to execute the same program as its parent process, at the point where the `fork` call returns. 
```c
int pid = fork();
printf("hi\n"); // this is printed twice: once by the parent, once by the child
```

You can use the return value from `fork` to tell whether the program is running in the parent process or the child.
```c
int pid = fork();
if (pid == -1)
  printf("error\n");
else if (pid == 0) // 0 identifies the child
  printf("Hi. I'm the child %i. My parent is %i\n", getpid(), getppid());
else
  printf("Hi. I'm the parent %i and my child is %i\n", getpid(), pid);
printf("bye from both sides\n");
```

After forking a child process, both the parent and child processes continue to execute normally. If you want your program to wait for a child process to finish executing before continuing, you must do this explicitly after the fork operation, by calling `wait` or `waitpid` (see [Process Completion](https://www.gnu.org/software/libc/manual/html_node/Process-Completion.html)). These functions give you limited information about why the child terminated—for example, its exit status code.




## Resources
- https://www.gnu.org/software/libc/manual/html_node/Process-Creation-Concepts.html