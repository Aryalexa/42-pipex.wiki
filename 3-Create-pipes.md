- `command1 | command2`
- In the shell, you can [pipe](https://en.wikipedia.org/wiki/Pipeline_%28Unix%29) the output of one program into the input of another program.
- Useful for incredibly powerful automation tasks.
- The pipe operator `|` takes the stdout of the program on the left and "pipes" it into the stdin of the program on the right.
	- most shell commands, can optionally read from stdin instead of a filepath.

A pipe is a mechanism for interprocess communication; data written to the pipe by one process can be read by another process. 
- The data is handled in a first-in, first-out (FIFO) order. 
- The pipe has no name; it is created for one use and both ends must be inherited from the single process which created the pipe.

A pipe has to be open at both ends simultaneously. If you read from a pipe that doesn’t have any processes writing to it (perhaps because they have all closed the file, or exited), the read returns end-of-file. Writing to a pipe or FIFO that doesn’t have a reading process is treated as an error condition.

Pipes do not allow file positioning. Both reading and writing operations happen sequentially; reading from the beginning of the file and writing at the end.

### Creating a pipe
The primitive for creating a pipe is the `pipe` function. This creates both the reading and writing ends of the pipe. 

In typical use, a process creates a pipe just before it forks one or more child processes. The pipe is then used for communication either between the parent or child processes, or between two sibling processes.

## Resources
- https://www.gnu.org/software/libc/manual/html_node/Pipes-and-FIFOs.html
- https://www.geeksforgeeks.org/c-program-demonstrate-fork-and-pipe/
- https://stackoverflow.com/questions/2605130/redirecting-exec-output-to-a-buffer-or-file