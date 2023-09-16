Scrap introduces a powerful event-based programming model, similar to JavaScript, which sets it apart from Scratch's interval-based approach. Events play a central role in Scrap, shaping the flow and behavior of your projects. Let's dive into the world of Scrap events!

## Understanding Event Blocks

In Scrap, all blocks are connected to "hat" blocks, and events constitute the majority of these "hat" blocks. What are "hat" blocks, you ask? Well, they are special blocks with a distinct decoration that stands out. Unlike other blocks, "hat" blocks do not have a previous connection. They serve as the triggers for your code, executing it when specific conditions are met.

### Event Blocks in Scrap

Scrap primarily utilizes the following event blocks:

1. **"When loaded"**: This block serves as the entry point for an entity, be it a Sprite or the Stage. It runs after all costumes have been successfully loaded, ensuring it's a safe place to initiate your code.

2. **"When flag clicked"**: This event is triggered after you click the green flag. It's important to note that the green flag itself is not present in your code unless you use this block. Unlike Scratch, Scrap users should generally avoid this block in favor of other event triggers.

3. **"When key pressed"**: Similar to Scratch, this block executes code when a specified key is pressed. In Scrap, you'll find more options and flexibility with key events.

4. **"When mouse clicked / double-clicked / pressed / released / ..."**: These events are self-explanatory, responding to mouse actions within the bounds of the entity.

5. **"When I receive message"**: This block is a powerful communication tool between different sprites or even the Stage itself. For instance, if you want one sprite to react to a mouse click on the Stage, the Stage can "broadcast a message," and any sprite can listen for it. "Broadcast message and wait" is particularly useful when you want code to pause and wait for others to finish their tasks.

## Embrace the Event-Driven Approach

With Scrap's event-driven approach, you have the flexibility to control the behavior of your projects with precision. Whether you're responding to user input, coordinating actions between sprites, or initializing your project, understanding and utilizing Scrap's event blocks is fundamental.

So, as you embark on your Scrap coding journey, remember that events are your allies in creating interactive and dynamic projects. Harness the power of events, and let your imagination run wild in the world of Scrap!