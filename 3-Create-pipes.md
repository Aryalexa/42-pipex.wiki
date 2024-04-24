We create a pipe with the `pipe` function and it returns 2 file descriptors. It is like an internal nameless file, and the file descriptors are for reading from and writing to the pipe.
- fd[0] is the input/read end of the pipe
- fd[1] is the output/write end
```c
int fd[2];
if (pipe(fd) == -1) {
  print("error opening pipe");
  exit();
}
```
A pipe is a mechanism for interprocess communication; data written to the pipe by one process can be read by another process. In typical use, a process creates a pipe just before it forks one or more child processes. The pipe is then used for communication either between the parent or child processes, or between two sibling processes.

If we create a pipe and then fork a child process. There will be a copy of the pipe in both processes and we can close either of the 4 file descriptors independently. 
```c
// let's make a child process come up with a number and communicate it to the parent
// One process reads and the other reads. 
int fd[2];
if (pipe(fd) == -1) // pipe error
  exit();
int pid = fork();
if (pid == -1) // fork error
  exit();
if (pid == 0) { // child writes on pipe
  close(fd[0]); // the read fd is not used here
  int n = many_calculations();
  printf("new number %i\n", n);
  write(fd[1], &n, sizeof(int));
  close(fd[1]);
}
else { // parent reads from pipe
  close(fd[1]);
  int m;
  read(fd[0], &m, sizeof(int));
  close(fd[0]);
  printf("received number %i\n", m);
}

```


 
- The data is handled in a first-in, first-out (FIFO) order. 

- A pipe has to be open at both ends simultaneously. If you read from a pipe that doesn’t have any processes writing to it (perhaps because they have all closed the file, or exited), the read returns end-of-file. Writing to a pipe or FIFO that doesn’t have a reading process is treated as an error condition.

- Pipes do not allow file positioning. Both reading and writing operations happen sequentially; reading from the beginning of the file and writing at the end.

- The pipe has a built in "wait function": if we want to write to the pipe and the pipe isn't empty the OS waits for the pipe to be read out. It goes the same way for the read end, if we want to read from the pipe and the pipe doesn't have any data in it, it waits for the data to get there and then reads it.

- Normally, one process reads and the other reads from the pipe. If you want a two way communication between processes you need at least 2 pipes. (If you only use one it could not always work: the two reading functions will try to read from the same pipe, we cannot know which read will got first and if there is no content, the second read will keep waiting.)