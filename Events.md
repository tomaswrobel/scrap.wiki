Scrap introduces a powerful event-based programming model, similar to JavaScript, which sets it apart from Scratch's interval-based approach. Events play a central role in Scrap, shaping the flow and behavior of your projects. Let's dive into the world of Scrap events!

## Understanding Event Blocks

In Scrap, all blocks are connected to "hat" blocks, and events constitute the majority of these "hat" blocks. What are "hat" blocks, you ask? Well, they are special blocks with a distinct decoration that stands out. Unlike other blocks, "hat" blocks do not have a previous connection. They serve as the triggers for your code, executing it when specific conditions are met.

### Event Blocks in Scrap
#### When loaded 

![whenLoaded](https://github.com/tomas-wrobel/scrap/assets/63869604/198ebed6-92b6-4155-a822-818bda690560)

This block serves as the entry point for an entity, be it a Sprite or the Stage. It runs after all costumes have been successfully loaded, ensuring it's a safe place to initiate your code.

#### When flag clicked

![whenFlag](https://github.com/tomas-wrobel/scrap/assets/63869604/7a00b1eb-4f3b-41c0-ba94-1ba97a816471)

This event is triggered after you click the green flag. It's important to note that the green flag itself is not present in your code unless you use this block. Unlike Scratch, Scrap users should generally avoid this block in favor of other event triggers.

#### When key pressed

![whenKey](https://github.com/tomas-wrobel/scrap/assets/63869604/cd1bab34-f458-4ed3-aed6-72bfff90ea64)

Similar to Scratch, this block executes code when a specified key is pressed. In Scrap, you'll find more options and flexibility with key events.

#### When mouse...

![whenMouse](https://github.com/tomas-wrobel/scrap/assets/63869604/b68e1c8d-6776-4724-a9eb-60c7beac58f2)

These events are self-explanatory, responding to mouse actions within the bounds of the entity.

#### When message

![broadcast](https://github.com/tomas-wrobel/scrap/assets/63869604/d031d832-7d4e-4395-988e-7589256ad705)

This block is a powerful communication tool between different sprites or even the Stage itself. For instance, if you want one sprite to react to a mouse click on the Stage, the Stage can broadcast a message, and any sprite can listen for it. Broadcast message and wait is particularly useful when you want code to pause and wait for others to finish their tasks.

![broadcast](https://github.com/tomas-wrobel/scrap/assets/63869604/1ad17ce4-68a6-443d-90bd-e6cacc6d8058)

## Embrace the Event-Driven Approach

With Scrap's event-driven approach, you have the flexibility to control the behavior of your projects with precision. Whether you're responding to user input, coordinating actions between sprites, or initializing your project, understanding and utilizing Scrap's event blocks is fundamental.

So, as you embark on your Scrap coding journey, remember that events are your allies in creating interactive and dynamic projects. Harness the power of events, and let your imagination run wild in the world of Scrap!