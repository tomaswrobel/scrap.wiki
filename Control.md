# Navigating Control Flow in Scrap: if, while, try, and More

In the world of coding, control flow structures are the road signs that direct how your program behaves. In Scrap, these structures empower you to create dynamic and responsive projects. Let's explore some key control flow elements, and how they can be used to shape your code.

## Conditional Statements: if, else, and else if

Conditional statements are your decision-making tools in Scrap. They allow your program to take different paths based on specific conditions. Let's break down these key elements:

### if Statement

[[images/if.png]]]

The `if` statement checks a condition and executes a block of code if that condition is true. If the condition is false, the code within the `if` block is skipped.

```javascript
if (condition) {
	// Code to execute if the condition is true
} else {
	// Code to execute if the condition is false
}
```

### else and else if Statements

[[images/else.png]]

The `else` statement follows an `if` statement and provides an alternative code block to execute when the `if` condition is false. The `else if` statement allows you to specify additional conditions to check.

```javascript
if (condition1) {
	// Code to execute if condition1 is true
} else if (condition2) {
	// Code to execute if condition2 is true
} else {
	// Code to execute if neither condition1 nor condition2 is true
}
```

These control flow structures use Blockly's mutators, which are a visual way to configure conditional blocks in Scrap.

## Looping with while and do ... while

Loops are essential for repetitive tasks and iterative operations. Scrap provides two primary loop structures:

### while Loop

[[images/while.png]]

The `while` loop repeatedly executes a block of code as long as a specified condition remains true.

```javascript
while (condition) {
	// Code to execute while the condition is true
}
```

### do ... while Loop

[[images/doWhile.png]]

The `do ... while` loop executes a block of code first and then checks the condition. If the condition is true, it continues to execute the code.

```javascript
do {
	// Code to execute at least once
} while (condition);
```

## Handling Errors: try, catch, and finally

Error handling is crucial when coding, and Scrap equips you with tools to manage exceptions gracefully:

### try, catch, and finally

[[images/tryCatch.png]]

The `try` block encloses code that may cause exceptions. If an exception occurs, it's caught by the `catch` block, where you can define how to handle the error. The `finally` block, if provided, executes regardless of whether an exception occurred.

```javascript
try {
	// Code that may cause an exception
} catch (error) {
	// Code to handle the exception
} finally {
	// Code that always executes, regardless of exceptions
}
```

### throw Statement

[[images/throw.png]]

The `throw` statement allows you to create custom errors and throw them to the `catch` block for handling.

```javascript
throw "Error message";
```

> Please note that Scrap doesn't support Error objects, so you should throw strings instead.

These control flow structures ensure your code can gracefully handle errors and continue executing.

As you explore control flow in Scrap, remember that Blockly's mutators help you configure these blocks visually. Whether you're making decisions, looping through data, or handling exceptions, control flow is your trusted guide to creating dynamic and responsive Scrap projects.