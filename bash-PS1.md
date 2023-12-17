## example

![Screenshot 2023-12-18 at 11 04 17 AM](https://github.com/Serbipunk/notes/assets/150638547/b0b36868-75ee-4f9f-9036-847c1d70f5ca)

`export PS1="\[\033[0;32m\]MLS \[\033[0;33m\]\w \[\033[0m\]"`

green word : `\[\033[0;32m\]`

brown word : `\[\033[0;33m\]`

`export PS1="\[\033[0;32m\]\u \[\033[0;33m\]\w \[\033[0m\]"`

 if you run ahead of conda, then conda setting is also works.

## gpt answer:

The `PS1` environment variable in a shell, like Bash, represents the primary prompt string, which is displayed at the start of each new command line in the terminal. This prompt is typically visible when the terminal is waiting for input from the user.

### Common Elements in `PS1`

1. **Username**: Displayed with `\u`.
2. **Hostname**: Displayed with `\h`. Shows the name of the machine.
3. **Working Directory**: Displayed with `\w`. Shows the full path of the current directory.
4. **Basename of Working Directory**: Displayed with `\W`. Shows only the current directory name, not the full path.
5. **Date and Time**: Various formats, e.g., `\d` for the date.
6. **Command Number**: Displayed with `\!`. Shows the history number of the current command.
7. **Exit Status of Last Command**: Can be shown using a custom script or function.
8. **Root or Normal User**: Displayed with `\$`. Shows `#` for root and `$` for normal users.

### Common Modifications of `PS1`

- **Changing Appearance**: Users often customize `PS1` to change the color and format of the prompt for better readability or personal preference. For example, adding color codes like `\[\033[0;32m\]` and `\[\033[0m\]` around elements to make the username green.
- **Adding Information**: Including additional information like the current Git branch, command execution time, or system information.
- **Simplifying**: Some users prefer a minimalistic prompt, showing only essential information to keep the display clean.
- **Dynamic Content**: Using functions to dynamically update parts of the prompt based on the current context, such as changing colors or information displayed based on the current directory or the success of the last command.

### Example

A simple `PS1` modification might look like this:
```bash
export PS1="\[\033[0;32m\]\u@\h \[\033[0;34m\]\W\[\033[0m\]\$ "
```
This sets the prompt to display the username in green, the hostname, and the basename of the working directory in blue, followed by a `$` for a normal user or `#` for the root, with each part separated by spaces.

Each user's preference for their `PS1` configuration can greatly vary based on their workflow, the information they need, and their aesthetic choices.