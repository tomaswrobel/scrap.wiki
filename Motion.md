Motion blocks are used to move and rotate sprites. They are not available for the stage.

## move

[[/images/move.png]]

This block moves the sprite forward by the specified number of steps.

```javascript
this.move(10);
```

It's important to note that the sprite will move in the direction it's facing.

## turn left / turn right

[[/images/turn.png]]

These blocks rotate the sprite by the specified number of degrees.

```javascript
this.turnLeft(15);
this.turnRight(15);
```

## point in direction

[[/images/pointInDirection.png]]

This block rotates the sprite to face the specified direction.

```javascript
this.pointInDirection(90);
```

## point towards

[[/images/pointTowards.png]]

This block rotates the sprite to face the specified sprite.

```javascript
this.pointTowards(Sprite1);
```

## go to

[[/images/goTo.png]]

This block moves the sprite to the specified position.

```javascript
this.goTo(0, 0);
```

## go towards

[[/images/goTowards.png]]

This block moves the sprite towards the specified sprite.

```javascript
this.goTowards(Scrappy1);
```

## glide

[[/images/glide.png]]

This block glides the sprite to the specified position over the specified duration.

```javascript
this.glide(2, 0, 0);
```

## change x / change y

[[/images/change.png]]

These blocks move the sprite by the specified number of steps in the x or y direction.

```javascript
this.changeX(10);
this.changeY(10);
```

It's important to note that the sprite does not take into account its direction when using these blocks.

## set x / set y

[[/images/set.png]]

These blocks move the sprite to the specified position in the x or y direction.

```javascript
this.setX(0);
this.setY(0);
```