* `print-stack` will list the number of items on the stack and print them with their indexes.
* `drop` will pop the top item from the stack.
* `drop-list` will pop the entire top list from the stack.
* `at` will push a list containing the stack index of the data following the given tag.
* `get` will push a list containing the value at the given index.
* `get-list` will push a copy of the list starting at the given index.
* `merge` will concatenate the top two lists on the stack.
* `merge-x` will take a list containing a single integer value, then concatenate that many lists on the top of the stack.
* `swap` will swap the top two items on the stack.
* `swap-list` will swap the top two lists on the stack, maintaining the order of the items in each list.
* `dup` will push a copy of the top item onto the stack.
* `dup-x` will take a list containing a single integer value, then duplicate the top item that many times.
* `dup-list` will push a copy of the top list on the stack, maintaining the order of the items in the new list.
* `len` will push a list containing the number of items in the top list on the stack.