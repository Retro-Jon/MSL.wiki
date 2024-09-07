# Basic Operations

MSL comes with the four basic operations: Addition, Subtraction, Multiplication, and Division. These operators as used as such:

`[1 2 3] + print` will print "6"

`[5 2] - print` will print "3"

`[2 3 4] * print` will print "24"

`[5 2] / print` will print "2.5"

These operators can accept as many numeric values as you wish to use.

If a tag marks the position of a numeric value, you may pass that tag directly like so:

`[<a> 3] [<a> 4] + print` will print 7

# Increment and Decrement

`++` and `--` can be used to increment and decrement a single numeric value. The value provided can also be passed by a tag.

`[1] ++ print` will print 2

`[<a> 1] [<a>] -- print` will print 0

# Comparisons

Comparison operators take a list of values and perform the given test on each value. If the comparison succeeds, a list containing `true` will be pushed to the stack and `false` otherwise.

## Available Comparisons
1. `==` Equal
> `[1 1 1] == println` will print `true`

> `[1 2 3] == println` will print `false`
2. `!=` Not Equal
3. `>` Greater Than
4. `>=` Greater Than or Equal
5. `<` Less Than
6. `<=` Less Than or Equal

