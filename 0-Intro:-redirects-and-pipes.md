## **Redirects**
- STDOUT
	- `>`: Redirects `stdout` to a file, overwriting its contents if it exists. 
		- `command > output.txt`
		- (`echo "Hello world" > hello.txt` redirects to a file)
		- (`cat > newfile.txt` expects an input and writes it to the file.)
	- `>>`: Redirects `stdout` to a file, _appending_ the output to the end of the file.
		- `command >> output.txt`
- STDERR
	- `2>`: Redirects `stderr` to a file, overwriting its contents if it exists.
		- `2>` redirects stderr.
	- `2>>`: Redirects `stderr` to a file, appending the output to the end of the file.
- BOTH
	- `&>` or `>&`: Redirects _both_ `stdout` and `stderr` to a file, overwriting its contents if it exists.
		- `command &> output_and_error.txt`
	- `&>>` or `>>&`: Redirects _both_ `stdout` and `stderr` to a file, _appending_ the output to the end of the file.
		- `command &>> output_and_error.txt`
- STDIN
	- `<`: Reads input from a _file_ and sends it to a command.
		- `command < input.txt`
- HEREDOC
	- `<<`: Allows input to be taken from the shell script itself or from the standard input _until a specified delimiter is encountered_. It is often used in conjunction with commands like `cat`.
		- (`cat << EOF` let's you write several lines and then executes cat)
		- (`cat << EOF > newfile.txt` expects an input and writes it to the file.)
- HERE STRING
	- `<<<`: Sends a string as input to a command.
		- `command <<< "this is a string"`

	
## **Piping**
PIPES
- `command1 | command2`
- In the shell, you can [pipe](https://en.wikipedia.org/wiki/Pipeline_%28Unix%29) the output of one program into the input of another program.
- Useful for incredibly powerful automation tasks.
- The pipe operator `|` takes the stdout of the program on the left and "pipes" it into the stdin of the program on the right.
	- most shell commands, can optionally read from stdin instead of a filepath.