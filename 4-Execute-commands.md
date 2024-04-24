Having several processes run the same program is only occasionally useful. But the child can execute another program using one of the `exec` functions; see [Executing a File](https://www.gnu.org/software/libc/manual/html_node/Executing-a-File.html). 

The program that the process is executing is called its *process image*. Starting execution of a new program causes the process to forget all about its previous process image; when the new program exits, the process exits too, instead of returning to the previous process image.
A successful `exec` call does not return. If it returns, something went wrong and it returns a -1.

```c
execlp("ping", "ping", "-c", "2",  "google.com", NULL);
printf("This message means the exec went wrong\n"); // ignored if the execution successes
```

There's a family of `exec` functions:
- `v`/`l` - for the format the parameters are given: vector or list
- `p` - path
- `e` - env

## `exec`
## `exec`
## `execve`