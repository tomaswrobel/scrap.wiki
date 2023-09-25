## if Block

The **if** block is your go-to tool for creating conditional statements in Scrap. It allows you to execute specific code blocks based on conditions. Here's how to use it:

[[/images/if.png]]

### Block Functionality

The **if** block checks a specified condition, and if the condition evaluates to true, it executes the code within the block.

```javascript
if (condition) {
    // Your code here
}
```

## else Block

The **else** block is used in conjunction with the **if** block to create conditional statements. When the condition in the **if** block is false, the code within the **else** block is executed.

[[/images/else.png]]

### Block Functionality

The **else** block executes its code if the condition in the preceding **if** block is false.

```javascript
if (condition) {
    // Your code here
} else {
    // Code to execute if condition is false
}
```

## else if Block

To create more complex decision trees in Scrap, you can use the **else if** block. It allows you to add multiple conditions to be checked sequentially.

[[/images/elseif.png]]

### Block Functionality

The **else if** block lets you add additional conditions and code blocks to your decision-making process.

```javascript
if (condition1) {
    // Your code here
} else if (condition2) {
    // Code to execute if condition1 is false and condition2 is true
}
```

## while Block

The **while** block is essential for creating loops in Scrap. It enables you to repeat a block of code as long as a specified condition remains true.

[[/images/while.png]]

### Block Functionality

The **while** block continually checks a condition. If the condition is true, it executes the enclosed code block.

```javascript
while (condition) {
    // Your code here
}
```

## do ... while Block

Similar to the **while** block, the **do ... while** block creates a loop. However, it guarantees that the code block runs at least once before checking the condition.

[[/images/doWhile.png]]

### Block Functionality

The **do ... while** block runs its code block first and then checks the condition for subsequent iterations.

```javascript
do {
    // Your code here
} while (condition);
```

## repeat Block (Equivalent to for Loop)

In Scrap, the equivalent of a "for" loop is the **repeat** block. It allows you to specify the number of times you want a code block to repeat.

[[/images/for.png]]

### Block Functionality

The **repeat** block repeats its code block a specified number of times.

```javascript
for (let i = 0; i < numberOfTimes; i++) {
    // Your code here
}
```

## try Block

The **try** block is used for exception handling in Scrap. It encloses code that might throw an exception.

[[/images/try.png]]

### Block Functionality

The **try** block is your way of saying, "I'm going to attempt this code."

```javascript
try {
    // Your code here
} catch (error) {
    // Code to handle the error
}
```

Try blocks require a **catch** or **finally** block to handle the exception.

## catch Block

When an exception occurs within a **try** block, the **catch** block handles it. You can specify how to handle different types of exceptions within **catch** blocks.

[[/images/tryCatch.png]]

### Block Functionality

The **catch** block defines what to do when a specific type of exception is thrown.

```javascript
try {
    // Your code here
} catch (error) {
    // Code to handle specific error types
}
```

## finally Block

The **finally** block is used to execute code regardless of whether an exception was thrown. It's often employed for cleanup operations.

[[/images/finally.png]]

### Block Functionality

The **finally** block ensures that certain code executes no matter what happens within a **try** block.

```javascript
try {
    // Your code here
} catch (error) {
    // Code to handle the error
} finally {
    // Cleanup code
}
```

## throw Block

The **throw** block allows you to generate custom exceptions when something unexpected happens in your code.

[[/images/throw.png]]

### Block Functionality

The **throw** block is your tool for creating and raising custom exceptions.

```javascript
throw "This is a custom exception";
```

---

With this comprehensive guide to control flow blocks in Scrap, you have the knowledge and tools to create responsive projects, handle errors gracefully, and iterate through code efficiently. Each block serves a unique purpose, empowering you to craft dynamic and reliable Scrap projects. So, let's dive into these control flow constructs, one block at a time, and explore their power in shaping your code!
