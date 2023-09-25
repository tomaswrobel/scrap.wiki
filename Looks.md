## think / say

[[/images/bubble.png]]

These blocks display a speech bubble with the specified text.

```javascript
this.think("Hello!");
this.say("Hello!");
```

If you pass an empty string to these blocks, it will destroy the speech bubble:

[[/images/bubble-empty.png]]

```javascript
this.think("");
this.say("");
```

## think for secs / say for secs

[[/images/bubble-duration.png]]

These blocks display a speech bubble with the specified text for the specified number of seconds.

```javascript
this.thinkWait("Hello!", 2);
this.sayWait("Hello!", 2);
```

## show / hide

[[/images/show.png]]
[[/images/hide.png]]

These blocks show or hide the sprite.

```javascript
this.show();
this.hide();
```

> **Note:** The Stage does not have these blocks.

## switch costume

[[/images/switchCostumeTo.png]]

This block switches the sprite's costume to the specified costume.

```javascript
this.switchCostumeTo("scrappy.svg");
```

> **Note:** The Stage does not have this block.

## next costume

[[/images/nextCostume.png]]

This block switches the sprite's costume to the next costume.

```javascript
this.nextCostume();
```

> **Note:** The Stage does not have this block.

## switch backdrop

[[/images/switchBackdropTo.png]]

This block switches the Stage's backdrop to the specified backdrop.

```javascript
this.switchBackdropTo("backdrop.svg");
```

> **Note:** Sprites do not have this block.

## next backdrop

[[/images/nextBackdrop.png]]

This block switches the Stage's backdrop to the next backdrop.

```javascript
this.nextBackdrop();
```

> **Note:** Sprites do not have this block.

## change size by

[[/images/changeSize.png]]

This block changes the sprite's size by the specified number of percent.

```javascript
this.changeSize(10);
```

> **Note:** The Stage does not have this block.

## set size to

[[/images/setSize.png]]

This block sets the sprite's size to the specified percent.

```javascript
this.setSize(100);
```

> **Note:** The Stage does not have this block.

## Graphic Effects

[[/images/getEffect.png]]

[[/images/setEffect.png]]

[[/images/changeEffect.png]]

These blocks get, set, or change the specified graphic effect by the specified amount.

```javascript
var effect;

this.setEffect("color", 100);
this.changeEffect("color", 10);

effect = this.effects["color"];
```

> **Note:** These effects are not the same as Scratch's effects. Scrap's effects use the CSS `filter` property.

## visible?

[[/images/showing.png]]

This block returns true if the sprite is visible and false if it is hidden.

```javascript
var isVisible;

isVisible = this.visible;
```