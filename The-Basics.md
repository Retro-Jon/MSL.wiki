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

The values in a list are handled by all commands based on the order that you wrote them.
The order of the values in the list is handled behind the scenes to make things easier to track and provide consistency.

For example:

`["Hello" "World"] print` will print "HelloWorld".

`["Hello" "World" "Again"] print` will print "HelloWorldAgain".