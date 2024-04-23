After forking a child process, both the parent and child processes continue to execute normally. If you want your program to wait for a child process to finish executing before continuing, you must do this explicitly after the fork operation, by calling `wait` or `waitpid`.
```c
// count from 1 to 10, first the child and then the parent
int pid = fork();
int n;
if (pid == 0)
  n = 1;
else {
  n = 6;
  wait(NULL); // without the wait the numbers would be intertwined
}
printfromto(n, n+5); // child:1 2 3 4 5, parent:6 7 8 9 10
if (n != 0)
  printf("\n");
```
- `wait` waits for any child process
- `waitpid` waits for a specific child process

Both returns the pid of the child process that we waited for.
See [Process Completion](https://www.gnu.org/software/libc/manual/html_node/Process-Completion.html).