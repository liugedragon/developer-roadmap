# set -e

In a Bash script, `set -e` normally stops execution when a command returns a nonzero status. Commands used as `if` conditions are one exception. By default, a pipeline takes its exit status from the last command, so `false | true` succeeds. With `set -o pipefail`, the same pipeline fails.

Visit the following resources to learn more:

- [@official@The Set Builtin (Bash Reference Manual)](https://www.gnu.org/software/bash/manual/html_node/The-Set-Builtin.html)
- [@article@Executing Code after an Error Occurs with Bash When Using set e](https://nickjanetakis.com/blog/executing-code-after-an-error-occurs-with-bash-when-using-set-e)
- [@article@Allowing for Errors in Bash When You Have set -e Defined](https://nickjanetakis.com/blog/allowing-for-errors-in-bash-when-you-have-set-e-defined)
- [@video@Shell Script Error Handling: Master Bash Scripting for Robust Code](https://www.youtube.com/watch?v=uFJiDD1B5I4)