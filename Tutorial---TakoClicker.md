# Part.1 - Tako Clicker

[TakoClicker](https://raw.githubusercontent.com/syun77/HaxeFlixelTutorial/master/docs/001/TakoClicker.swf)

## Create a new project
Open a command prompt / Terminal and run this command.

```
flixel tpl -n "TakoClicker"
```

You can enter any name you want inside the quotation marks.


## Main.hx
We'll start to edit our empty project. Open the Main.hx file and change some of arguments.

```hx
addChild(new FlxGame(0, 0, MenuState));
```

* The first argument is width of the game in pixels (If equal to 0, the window width specified in the 'Project.xml' is used)
* The second argument is width of the game in pixels (If equal to 0, the window width specified in the 'Project.xml' is used)
* The third argument is the FlxState the game will start in

Set the initial state to PlayState:

```hx
addChild(new FlxGame(0, 0, PlayState));
```

If you want to skip the flixel splash screen, modify the following code:

```hx
// skip the splash screen.
addChild(new FlxGame(0, 0, PlayState, 1, 60, 60, true));
```

## Exit the Game
Now, we will open the `PlayState.hx`. Let's move to `update()` function.

```hx
import flash.system.System;
// ...

  override public function update(elapsed:Float):Void {
    super.update(elapsed);

    if(FlxG.keys.justPressed.ESCAPE) {
      // Escape to exit the game.
      System.exit(0);
    }
  }
```

Run the game, then press **ESCAPE** key to quit the game.
We can quickly test and play our game.

## Display the FlxSprite
![](https://raw.githubusercontent.com/syun77/HaxeFlixelTutorial/master/docs/001/tako.png)
Download this image file as **tako.png**, then copy `assets/images` folder in your project.

We will open `PlayState.hx`, add the code in create() function.

```hx
  override public function create():Void {
    super.create();

    // load "assets/images/tako.png"
    var tako = new FlxSprite(0, 0, "assets/images/tako.png");
    this.add(tako);
  }
```

Run the game, and you see the **tako.png** as sprite.

![](https://raw.githubusercontent.com/syun77/HaxeFlixelTutorial/master/docs/001/001.png)

We can load the image with using `AssetPaths` class, you can replace the follow code if you use `AssetPaths` class.

```hx
    // use AssetPaths class
    var tako = new FlxSprite(0, 0, AssetPaths.tako__png);
```

The above code can check whether the image file exists, when you compile your project. But, in this case, you can't make the dynamical path.

## Move the Tako
Next, let's move the tako. In `PlayState.hx`, go to `create()` function.

```hx
  override public function create():Void {
    super.create();

    // load "assets/images/tako.png"
    var tako = FlxSprite(0, 0, AssetPaths.tako__png);
    var angle = FlxG.random.float(0, 360);
    var pt = FlxVelocity.velocityFromAngle(angle, 100);
    tako.velocity.set(pt.x, pt.y);
    pt.put(); // recycling pool
    this.add(tako);
  }
```

* `FlxG.random.float(Min, Max)`: return value between Min and Max. In this case, 0 to 360.
* `FlxVelocity.velocityFromAngle(Angle, Speed)`: return FlxPoint from given Angle and Speed
* `FlxPoint.put()`: recycling pool

Run the game, then the Tako move on screen.

## Bounce the Tako on screen area

You konw, the Tako leave the screen area. To fix this problem, we will bounce the Tako on screen area. Add the code in `PlayState.hx`:


```hx
class PlayState extends FlxState {
  var _tako:FlxSprite; // <- add.

  override public function create():Void {
    super.create(9;
    _tako = new FlxSprite(0, 0, AssetPaths.tako__png); // <- modify.
    var angle = FlxG.random.float(0, 360);
    var pt = FlxVector.velocityFromAngle(angle, 100);
    _tako.velocity.set(pt.x, pt.y); // <- modify.
    pt.put();
    this.add(_tako); // <- modify
  }

  override public function update():Void {
    super.update(elapsed);
  
    // add the following code.
    if(_tako.x < 0) {
      _tako.x = 0;
      _tako.velocity.x *= -1;
    }
    if(_tako.x > FlxG.width - _tako.width) {
      _tako.x = FlxG.width - _tako.width;
      _tako.velocity.x *= -1;
    }
    if(_tako.y < 0) {
      _tako.y = 0;
      _tako.velocity.y *= -1;
    }
    if(_tako.y > FlxG.height - _tako.height) {
      _tako.y = FlxG.height - _tako.height;
      _tako.velocity.y *= -1;
    }
    
    // ...
  }
```

Try and run the game, The Tako will be bounced back on the corner of screen area.


## `Tako` class & extending FlxSprite
Let's create new file called `Tako.hx` inside the `source` folder and put this code inside.

```hx
package ;
import flixel.FlxG;
import flixel.math.FlxVelocity;
import flixel.FlxSprite;

class Tako extends FlxSprite {
  public function new(X:Float, Y:Float) {
    super(X, Y);

    loadGraphic(AssetPaths.tako__png);
    var angle = FlxG.random.float(0, 360);
    var pt = FlxVelocity.velocityFromAngle(angle, 100);
    velocity.set(pt.x, pt.y);
    pt.put();
  }

  override public function update(elapsed:Float):Void {
    super.update(elapsed);

    if(x < 0) {
      x = 0;
      velocity.x *= -1;
    }
    if(x > FlxG.width - width) {
      x = FlxG.width - width;
      velocity.x *= -1;
    }
    if(y < 0) {
      y = 0;
      velocity.y *= -1;
    }
    if(y > FlxG.height - height) {
      y = FlxG.height - height;
      velocity.y *= -1;
    }
  }
}
```

As you can see, it's very similar to the code we have written in `PlayState.hx`.

We wiil replace the Tako definition in `PlayState.hx`. Let's go to the `create()` function in `PlaySate.hx`

```hx
  override public function create():Void {
    super.create();

    _tako = new Tako(0, 0);
    this.add(_tako);
  }
```

Remove the disused code in the `update()` function.

```.hx
  override public function update(elapsed:Float):Void {
    super.update(elapsed);

    if(FlxG.keys.justPressed.ESCAPE) {
      // ESCAPE key to exit the game.
      System.exit(0);
    }
  }
```

Run the game, then it should work the same one early.

## `FlxTypedGroup` (Object Group)
`FlxTypedGroup` is a way of grouping FlxSprites togather and run common operations on all of them at the same time. In our case, we will make a group of `Tako` class.

Now, let's create a `FlxGroup` in `PlayState.hx` to store all of out takos objects.

import the helper class first;

```hx
import flixel.group.FlxGroup;
```

Then, right under the class definition where we defined the `_tako` variable, replace:

```hx
// var _tako:FlxSprite; // <- remove
var _takos:FlxTypedGroup<Tako>;
var _totalElapsed:Float = 0.0;
```

The variable called `_totalElapsed` is to instantiate `Tako` to repeat many times.

In the `create()` function, instantiate the group:

```hx
  override public function create():Void {
    super.create();

    _takos = new FlxTypedGroup<Tako>();
    this.add(_takos);
  }
```

Now let's instantiate `Tako` in the `update()` function.

```hx
  override public function update(elapsed:Float):Void {
    super.update(elapsed);

    _totalElapsed += elapsed;
    if(_totalElapsed > 1) {
      _totalElapsed -= 1;
      var tako = new Tako(FlxG.random.int(0, FlxG.width), FlxG.random.int(0, FlxG.height));
      _takos.add(tako);
    }

    if(FlxG.keys.justPressed.ESCAPE) {
      // ESCAPE key to exit the game.
      System.exit(0);
    }
  }
```

It's to instantiate `Tako` object by intervals of a second.

![](https://raw.githubusercontent.com/syun77/HaxeFlixelTutorial/master/docs/001/002.png)

## Click the Tako

Next, we will kill the `Tako` when we click the one. Go to our `update()` function and add this section of code right after the instantiated `Tako`.

```hx
  override public function update(elapsed:Float):Void {
    super.update(elapsed);

    _totalElapsed += elapsed;
    if(_totalElapsed > 1) {
      _totalElapsed -= 1;
      var tako = new Tako(FlxG.random.int(0, FlxG.width), FlxG.random.int(0, FlxG.height));
      _takos.add(tako);
    }

    // add this section of code.
    if(FlxG.mouse.justPressed) {
      // just click.
      var pt = FlxPoint.get(FlxG.mouse.x, FlxG.mouse.y);
      _takos.forEachAlive(function(tako:Tako) {
        if(tako.overlapsPoint(pt)) {
          // under the mouse cursor.
          tako.kill();
        }
      });
      pt.put(); // recycling pool.
    }

    if(FlxG.keys.justPressed.ESCAPE) {
      // ESCAPE key to exit the game.
      System.exit(0);
    }
  }
```

`FlxGroup.forEachAlive()` applies a function all alive members. In this case, kill the `Tako` under the mouse cursor.
