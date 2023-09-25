Scrap introduces a powerful event-based programming model, similar to JavaScript, which sets it apart from Scratch's interval-based approach. Events play a central role in Scrap, shaping the flow and behavior of your projects. Let's dive into the world of Scrap events!

## Understanding Event Blocks

In Scrap, all blocks are connected to "hat" blocks, and events constitute the majority of these "hat" blocks. What are "hat" blocks, you ask? Well, they are special blocks with a distinct decoration that stands out. Unlike other blocks, "hat" blocks do not have a previous connection. They serve as the triggers for your code, executing it when specific conditions are met.

### Event Blocks in Scrap
#### When loaded 

[[/images/whenLoaded.png]]

This block serves as the entry point for an entity, be it a Sprite or the Stage. It runs after all costumes have been successfully loaded, ensuring it's a safe place to initiate your code.

```javascript
this.whenLoaded(function () {
    // Your code here
});
```

#### When flag clicked

[[/images/whenFlag.png]]

This event is triggered after you click the green flag. It's important to note that the green flag itself is not present in your code unless you use this block. Unlike Scratch, Scrap users should generally avoid this block in favor of other event triggers.

```javascript
this.whenFlag(function () {
    // Your code here
});
```

#### When key pressed

[[/images/whenKey.png]]

Similar to Scratch, this block executes code when a specified key is pressed. In Scrap, you'll find more options and flexibility with key events.

```javascript
this.whenKeyPressed("F1", function () {
    // Your code here
});
```

#### When mouse...

[[/images/whenMouse.png]]

These events are self-explanatory, responding to mouse actions within the bounds of the entity.

```javascript
this.whenMouse("clicked", function () {
    // Your code here
});
```

#### When message

[[/images/whenReceiveMessage.png]]

This block is a powerful communication tool between different sprites or even the Stage itself. For instance, if you want one sprite to react to a mouse click on the Stage, the Stage can **broadcast a message**, and any sprite can listen for it. **Broadcast message and wait** is particularly useful when you want code to pause and wait for others to finish their tasks.

```javascript
this.whenReceiveMessage("hello", function () {
    // Your code here
});
```

[[/images/broadcast.png]]

```javascript
this.broadcastMessage("hello");
this.broadcastMessageWait("hello"); // Wait for others to finish
```

## Embrace the Event-Driven Approach

With Scrap's event-driven approach, you have the flexibility to control the behavior of your projects with precision. Whether you're responding to user input, coordinating actions between sprites, or initializing your project, understanding and utilizing Scrap's event blocks is fundamental.

So, as you embark on your Scrap coding journey, remember that events are your allies in creating interactive and dynamic projects. Harness the power of events, and let your imagination run wild in the world of Scrap!