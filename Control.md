In the realm of coding, mastering control flow is like wielding a magic wand that enables you to shape your project's behavior and responses. In Scrap, you'll find a range of control flow tools that give you precise control over your code. Let's explore these fundamental concepts.

## Conditional Statements: If, Else, Else If

Conditional statements are your trusty companions when you need your code to make decisions based on specific conditions. In Scrap, these statements take the form of **if**, **else**, and **else if** blocks.

[[images/if.png]]
[[images/else.png]]

Now, let's examine some JavaScript examples:

```javascript
// If statement
if (condition) {
	// Code to execute if the condition is true
}

// If-else statement
if (condition) {
	// Code to execute if the condition is true
} else {
	// Code to execute if the condition is false
}

// If-else if-else statement
if (condition1) {
	// Code to execute if condition1 is true
} else if (condition2) {
	// Code to execute if condition1 is false and condition2 is true
} else {
	// Code to execute if both condition1 and condition2 are false
}
```

## Loops: While, Do...While, For (Repeat)

Loops are essential when you want to repeat a set of instructions multiple times. In Scrap, you'll find the following loop constructs:

## While Loop

Repeats a block of code as long as a specified condition is true.

[[images/while.png]]

```javascript
while (condition) {
	// Code to execute as long as the condition is true
}
```

Set the condition to **true** to create an infinite loop.

[[images/whileTrue.png]]

## Do...While Loop

Similar to the while loop, but it always executes the code block at least once before checking the condition.

[[images/doWhile.png]]

```javascript
do {
	// Code to execute at least once, then checks the condition
} while (condition);
```

## For Loop (Repeat in Scrap)

Repeats a block of code a specified number of times.

[[images/for.png]]

```javascript
for (let i = 0; i < count; i++) {
	// Code to repeat 'count' times
}
```

## Exception Handling: Try, Catch, Finally, and Throw

Exception handling allows you to gracefully manage errors and unexpected situations in your code. Scrap incorporates **try**, **catch**, **finally**, and **throw** blocks for this purpose.

### JavaScript Exception Handling Examples

```javascript
try {
	// Code that may cause an exception
} catch (error) {
	// Code to handle the exception
} finally {
	// Code that runs whether there's an exception or not
}

try {
	throw "This is a custom error message.";
} catch (error) {
	// Handle the custom error
}
```

[[images/tryCatch.png]]
[[images/throw.png]]

Note that if you don't need a variable to store the error, you can omit it from the catch block.

[[images/tryCatchNoVar.png]]

```javascript
try {
	// Code that may cause an exception
} catch {
	// Code to handle the exception
}
```

Mastering control flow, as demonstrated with if/else/else if, loops, and exception handling, is essential for crafting robust and dynamic code in Scrap. Use these tools wisely to create complex interactions, handle errors gracefully, and iterate efficiently. Happy coding!
