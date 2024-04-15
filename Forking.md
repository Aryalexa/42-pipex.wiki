# Forking

How to create a process and make it run another program.

A new processes is created when `fork` is called. Due to the name of the fork function, the act of creating a new process is sometimes called forking a process. Each new process (the child process or subprocess) is allocated a process ID, distinct from the process ID of the parent process.

After forking a child process, both the parent and child processes continue to execute normally. If you want your program to wait for a child process to finish executing before continuing, you must do this explicitly after the fork operation, by calling `wait` or `waitpid` (see [Process Completion](https://www.gnu.org/software/libc/manual/html_node/Process-Completion.html)). These functions give you limited information about why the child terminated—for example, its exit status code.

A newly forked child process continues to execute the same program as its parent process, at the point where the `fork` call returns. You can use the return value from `fork` to tell whether the program is running in the parent process or the child.

Having several processes run the same program is only occasionally useful. But the child can execute another program using one of the exec functions; see [Executing a File](https://www.gnu.org/software/libc/manual/html_node/Executing-a-File.html). The program that the process is executing is called its *process image*. Starting execution of a new program causes the process to forget all about its previous process image; when the new program exits, the process exits too, instead of returning to the previous process image.

## Resources
- https://www.gnu.org/software/libc/manual/html_node/Process-Creation-Concepts.html