# Hello World
As is tradition when learning a new programming language, this is how to write Hello World in MSL!

`["Hello World!"] print`

## So, what does any of this mean?

`[]` allows us to push a new list of items to the stack.

`print` pops the top list from the stack and prints every item.

## How do we push multiple items to the stack?

`["Hello" "World"]` will push "Hello" and "World" as two separate strings in the same list.

`["Hello"] {"World"}` will push "Hello" in one list, then push "World" but append it to the top list.

`{}` works exactly like `[]` but a new list is not created on the stack and the items are appended to the top list on the stack.

## What order are values evaluated?

The values in a list are handled by all commands based on the order that you wrote them (left to right).

For example:

`["Hello" "World"] print` will print "HelloWorld".

`["Hello" "World" "Again"] print` will print "HelloWorldAgain".

# Valid statements

Almost anything goes.

Things like indentation don't matter. We also don't need semicolons, newlines, or similar symbols to end a statement. As long as the stack contains valid items for the command to be executed, MSL couldn't care less about your style of code. You could write every command, list item, and operator on a separate line and MSL still wouldn't care! (I might judge a little but you do you)

# What does the stack look like?

`print-stack` will print the number of items on the stack, followed by the each item and its index (starting from 0) on the stack.

You will notice the `LIST_START` item on the stack after you have pushed a list. This marks the beginning of a list and allows MSL to know how many items to pop from the stack when executing a command. For this reason, you will occasionally use commands that require multiple lists for separate arguments as this also allows multiple values to be passed in the same argument for some commands.

# Errors

Sometimes things don't work properly the first time and you get an error. MSL will report clear and concise error messages and display the stack contents when something goes wrong to make debugging easier. Feedback on error messages will be crucial to help maintain clarity for users. Error messages also tell you the file, line number, and the command that failed to execute. Since MSL cannot report the exact position in a line where the error occurred, I recommend splitting a line with multiple occurrences of a command into multiple lines.