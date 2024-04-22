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






## Resources
- https://www.gnu.org/software/libc/manual/html_node/Process-Creation-Concepts.html