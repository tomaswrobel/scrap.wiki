Scrap empowers you to create dynamic and interactive projects using two core entities: **Stage** and **Sprites**. Understanding these entities is essential for crafting your code and bringing your ideas to life.

# The Stage: The Foundation of Your Project

The **Stage** is where your project begins, serving as the backdrop for all your creative endeavors. Here are some key characteristics of the Stage:

- **Multiple Backgrounds**: The Stage can have multiple backgrounds, allowing you to set the scene for your project. You can easily switch between these backgrounds to create different environments.

- **Limited Interactivity**: Unlike Sprites, the Stage doesn't possess many interactive capabilities. It cannot move, draw, or be cloned. Its primary role is to provide a static foundation for your project.

- **One and Only**: In any Scrap project, there is always one Stage, and it cannot be renamed. Its name is fixed as "Stage."

# Sprites: The Dynamic Actors

**Sprites** are the dynamic actors of your project, bringing it to life with movement, interaction, and animation. Here's what you need to know about Sprites:

- **Costumes**: Sprites can wear different costumes, allowing them to change their appearance throughout your project.

- **Interactivity**: Sprites are highly interactive. They can move, rotate, draw on the stage, and even be cloned to create multiple instances of the same character.

- **Renameable**: You can personalize Sprites by renaming them. A simple double-click on their icon, found below the Stage in the Integrated Development Environment (IDE), allows you to give them unique names.

Both Sprites and the Stage share common building blocks in Scrap, including functions, variables, operators, sounds, and control flow elements like loops, if-else-elseif statements, and try-catch-finally blocks. These fundamental programming elements enable you to craft complex and engaging interactions within your projects.

# JavaScript in Scrap: The Power of "this"

When you dive into the JavaScript code of your Scrap project, you'll notice that `this` is a vital element. In Scrap, `this` always points to the current entity, whether it's the Stage or a Sprite. As a result, most blocks, when translated into JavaScript, begin with "this", signifying the entity the action should be applied to. For example, `this.move(10)` signifies that the current entity (Sprite) should move by 10 pixels.

Moreover, inside functions within Scrap, `this` continues to reference the current entity. Scrap doesn't support constructor functions, so `this` remains a reliable reference within functions. Here's an example of how `this` functions in Scrap's JavaScript code:

```javascript
function magic() {
    this.move(10); // Safe `this`
}

this.whenLoaded(function () {
    this.goTo(-10, 0);
    magic(); // Without typing `this`
});
```

In this example, `this` maintains its association with the current entity, ensuring seamless and predictable coding experiences in Scrap's JavaScript environment.

With a solid understanding of Stage, Sprites, and the power of "this" in Scrap, you're well-equipped to embark on your creative coding journey. Let your imagination run wild, and start crafting amazing projects with Scrap's versatile entities!