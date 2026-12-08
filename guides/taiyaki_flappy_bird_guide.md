# Let's Make Flappy Bird with JavaScript and KAPLAY.js

*Description - We're going to make a Flappy Bird game on the web using
JavaScript, or more specifically, a JavaScript game engine called
KAPLAY.js. And yes, by the very end of this guide, you'll have a game
that you can actually play.*

## Before we start

I read the way you wrote your original tutorial, and here's what makes
your style feel like *you*:

-   You talk directly to the reader. You use words like "we", "you" and
    "let's", so it feels like we're building the project together.
-   You explain what we're about to do before showing the code. You
    don't just throw a code block at someone and expect them to
    understand it.
-   You use simple, everyday explanations instead of making everything
    sound like a textbook.
-   You keep the energy up with little comments like "Let's goooooo!"
    and "don't worry".
-   You introduce a concept, show the code, and then explain the pieces
    one by one.
-   You sometimes use informal spelling and phrasing. I've kept the
    friendly, excited voice, but cleaned up spelling and punctuation so
    the guide is easier to read.

So that's the approach I'm using below: **your conversational tutorial
style, but with a clearer learning order, beginner-friendly
explanations, and a few technical corrections where the original code
could confuse someone.**

------------------------------------------------------------------------

## Assets

Don't worry about the assets, we've got them. They're available in the
`public` folder of the GitHub repository:

[Flappy Bird assets and project
repository](https://github.com/tharejarehan0-a11y/flappy)

The game will use these objects:

-   Background 1
-   Background 2
-   Ground 1
-   Ground 2
-   Pipe 1
-   Pipe 2
-   Bird

We will have two backgrounds that move to the left. Once one of them
disappears from the screen, we'll move it to the very right of the other
background. This makes it look like an infinite background. The exact
same idea applies to the ground.

For the pipes, we'll use something called a **parent object**. The top
pipe will be the parent, and the bottom pipe and an invisible scoring
area will be its children. This makes it much easier to position and
move all three objects together.

And finally, we have our bird. This is our main character, and we're
going to make it flap ayyayyay!

Let's goooooo!

------------------------------------------------------------------------

# 1. Initializing our project

First, we need to make sure that we have the tools, folders,
dependencies and code ready to build this amazing game.

## Step 1 --- Install Node.js

First, we need Node.js. It lets us run JavaScript outside the browser
and gives us access to tools that help us build our project.

Go to the official website:

<https://nodejs.org/en>

Download the version recommended for your operating system and follow
the installation instructions. If you're not sure how to install it, a
quick video tutorial can help.

Once it's installed, open your terminal and check that it works:

``` bash
node -v
npm -v
```

These commands print the installed Node.js and npm versions. If you see
version numbers, you're good to go.

## Step 2 --- Create a KAPLAY project

Now let's make our KAPLAY project.

Open a terminal in the folder where you want to build your game. You can
open that folder in VS Code before or after running the command.

Run:

``` bash
npx create-kaplay ./
```

Let's understand this command:

-   `npx` runs a package command without requiring you to install that
    command globally first.
-   `create-kaplay` is the project creation tool.
-   `./` means that we want to create the project in the current folder.

If you don't have VS Code, you can download it here:

<https://code.visualstudio.com/download>

## Step 3 --- Run the project

Once the project has been created, run:

``` bash
npm run dev
```

This starts the development server. It will print a local URL in your
terminal, usually something like:

``` text
http://localhost:5173
```

Open that URL in your browser. Keep the terminal running while you're
working on the game.

Vite is the tool that runs the development server and updates the page
when you save changes.

## Understanding the folders and files

Once you run the project, you'll notice that there are quite a few
folders and files. Don't worry, we'll go through the important ones.

### `node_modules`

Every package that we install has code and may depend on other packages.
npm stores the installed packages and their dependencies inside
`node_modules`.

For example, when we install KAPLAY, npm downloads the package so our
project can use it.

You normally don't need to edit anything inside this folder.

### `public`

This folder contains static assets, such as images and sounds.

Our spritesheet will be placed here. The code in this guide expects it
at:

``` text
public/
└── sprites/
    └── flappybird.png
```

Make sure the filename and folder match. If your repository has a
different filename or folder structure, change the path in the code
accordingly.

### `src`

This is where we'll write most of our code.

Our main game code will be in a file called `main.js`, usually inside
the `src` folder.

### `.gitignore`

Git is a tool used to track changes in your project and share code
through platforms such as GitHub.

`.gitignore` tells Git which files and folders it should ignore. For
example, we normally don't upload `node_modules` because it can be
recreated by running npm install.

### `index.html`

This is the HTML page that loads our game.

HTML provides the page structure. JavaScript and KAPLAY will make the
game run inside it.

### `package.json`

This file contains information about our project, including its
dependencies and the commands we can run.

For example, `npm run dev` works because the project defines a `dev`
script in `package.json`.

### `package-lock.json`

This file records the exact versions of installed packages and their
dependencies. It helps npm install a consistent set of packages later.

### `vite.config.js`

Vite is our build tool and development server. This file contains its
configuration.

### `README.md`

A README is a document that explains a project. It can contain setup
instructions, project information and other useful notes.

------------------------------------------------------------------------

# 2. A little JavaScript before we start

*I hope you've already studied some JavaScript beforehand. My advice is
to get comfortable with the basics before doing this guide. And when
you're following along, first read the explanation and then try the
code.*

Don't worry if some of these ideas are new. We'll keep them simple.

## Variables

A variable is like a container in which we store information.

``` javascript
let score = 0;
const minY = 30;
```

Here:

-   `let` creates a variable that we can reassign later.
-   `const` creates a variable that we cannot reassign.
-   `score` and `minY` are the variable names.
-   `=` assigns a value.
-   `0` and `30` are the values we're storing.

For example, our score changes during the game, so we'll use `let` for
it.

Our minimum pipe position is a setting that we don't intend to reassign,
so we'll use `const`.

## Functions

A function is a reusable block of code.

Imagine that we need to perform the same task many times. Instead of
writing the same instructions again and again, we can put them inside a
function and call that function whenever we need it.

``` javascript
function sayHello() {
    console.log("Hello!");
}

sayHello();
```

The first part creates the function. The line `sayHello();` runs it.

You'll also see arrow functions in this project:

``` javascript
const sayHello = () => {
    console.log("Hello!");
};
```

They are another way to write functions.

## Arrays

An array stores multiple values in one variable.

``` javascript
const fruits = ["Apple", "Mango", "Banana"];
```

We can access an item using its index:

``` javascript
console.log(fruits[0]);
```

This prints `Apple`.

Remember: JavaScript starts counting array positions from **zero**, not
one.

    Index Value
  ------- --------
        0 Apple
        1 Mango
        2 Banana

We'll use an array to keep track of the pipes that are currently in the
game.

## Objects

An object stores related information together.

``` javascript
const student = {
    name: "Alex",
    age: 17,
    country: "India"
};
```

We can access a property using a dot:

``` javascript
console.log(student.name);
```

This prints `Alex`.

KAPLAY uses **components** to give game objects their abilities and
properties. A sprite component displays an image, a position component
places an object, and a body component gives it physics behaviour.

## Events and callbacks

A callback is a function that we pass to another function so it can be
run later.

``` javascript
onClick(() => {
    console.log("You clicked!");
});
```

This means: when a click happens, run the function inside `onClick`.

Games use events all the time:

-   When the player clicks, the bird jumps.
-   When the bird hits a pipe, the game ends.
-   When the bird passes a pipe, the score increases.

------------------------------------------------------------------------

# 3. The code

Now let's get into the actual game. It might look like a lot of code at
first, but don't worry. We'll break it down piece by piece.

Create or open `src/main.js`.

> **A small KAPLAY note:** The original code mixes calls such as
> `k.add(...)` with unprefixed calls such as `sprite(...)`, `pos(...)`
> and `onUpdate(...)`. Depending on the KAPLAY setup and version, those
> unprefixed names may not exist. In the explanations below, I'll show
> the original idea and point out where using `k.` consistently is
> safer. The exact API should match the KAPLAY version installed by your
> project template.

## Part A --- Importing KAPLAY and setting our variables

``` javascript
import kaplay from "kaplay";

let speed = 50;
let speedIncrement = 0.01;
const minY = 30;
const maxY = 100;
const minGap = 40;
const maxGap = 100;
let isRunning = true;
let score = 0;
```

Let's go line by line.

### `import kaplay from "kaplay";`

Remember when we installed packages? Now we need to use the KAPLAY
package inside our JavaScript file.

`import` brings code from another module into this file.

`kaplay` is the name we're giving to the imported default export. We'll
use it to initialize the game engine.

### `let speed = 50;`

This variable controls how fast the ground and pipes move towards the
left.

We start at `50`. Later, we'll increase this value to make the game
harder.

### `let speedIncrement = 0.01;`

This is the amount by which we increase the speed during each game
update.

For example, the speed will go from `50` to `50.01`, then `50.02`, and
so on.

One thing to understand: this code increases the speed once per update,
not once per second. So the actual rate depends on how frequently the
game updates. A time-based increase using `dt` would behave more
consistently on different devices.

### `const minY = 30;` and `const maxY = 100;`

These values define the range from which we choose the vertical position
of a pipe.

We'll use them when generating a new pair of pipes.

### `const minGap = 40;` and `const maxGap = 100;`

These values define the range for the gap between the pipes.

A smaller gap makes the game harder because the bird has less room to
pass through.

### `let isRunning = true;`

This variable tells us whether the game is currently running.

-   `true` means the game is active.
-   `false` means the game has stopped.

We'll change it to `false` when the bird collides with something that
ends the game.

### `let score = 0;`

This is our score variable. The player starts with zero points.

Whenever the bird successfully passes through a scoring area, we'll
increase this value.

------------------------------------------------------------------------

## Part B --- Initializing KAPLAY

``` javascript
const k = kaplay({
    canvas: document.getElementById("canvas"),
    width: 144,
    height: 256,
    letterbox: true,
    scale: 8,
});

k.loadRoot("./");
k.setGravity(100);
```

This is where we initialize our game engine.

### `const k = kaplay({`

We call the `kaplay()` function and store the game context it returns
inside a constant named `k`.

Think of `k` as our connection to the KAPLAY engine. We'll use it to
create objects, load assets, set gravity and access other game
functions.

The `{ ... }` contains the configuration options.

### `canvas: document.getElementById("canvas"),`

A canvas is an HTML element on which graphics can be drawn.

`document.getElementById("canvas")` searches our HTML page for an
element whose ID is `canvas`.

Our HTML therefore needs a matching element, for example:

``` html
<canvas id="canvas"></canvas>
```

The `canvas` option tells KAPLAY where to render the game.

If your starter template already creates or configures a canvas, check
that setup before adding another one.

### `width: 144,` and `height: 256,`

These are the logical dimensions of our game.

Our game world is 144 units wide and 256 units tall. We're using a tall
aspect ratio similar to the original mobile game.

### `letterbox: true,`

This preserves the game's aspect ratio when the browser window has a
different shape.

For example, if someone opens the game on a wide computer screen, we
don't want to stretch the bird and pipes until they look distorted.
Letterboxing keeps the game proportions correct.

### `scale: 8,`

This asks KAPLAY to display the game at an enlarged scale.

Our logical resolution is still 144 by 256. Scaling affects how large
the game appears on the screen, subject to the available space and the
engine's display setup.

### `});`

This closes the configuration object and the `kaplay()` call.

### `k.loadRoot("./");`

This sets the root path used when resolving asset paths.

`"./"` means the configured current root. We'll use it when loading our
spritesheet.

### `k.setGravity(100);`

This sets the gravity in our game to `100`.

Gravity pulls physics-enabled objects downwards. Our bird will have a
physics body, so it will fall when we don't make it jump.

**Important:** Gravity changes the bird's velocity. The velocity then
changes its position. Gravity doesn't simply teleport the bird
downwards.

------------------------------------------------------------------------

## Part C --- Loading our spritesheet

``` javascript
k.loadSpriteAtlas("sprites/flappybird.png", {
    "bg_day": {
        x: 0,
        y: 0,
        width: 144,
        height: 256,
    },
    "bg_night": {
        x: 146,
        y: 0,
        width: 144,
        height: 256,
    },
    "ground": {
        x: 292,
        y: 0,
        width: 144,
        height: 56,
    },
    "pipe_green_top": {
        x: 56,
        y: 323,
        width: 26,
        height: 160,
    },
    "pipe_green_bottom": {
        x: 84,
        y: 323,
        width: 26,
        height: 160,
    },
    "bird_yellow": {
        x: 0,
        y: 483,
        width: 84,
        height: 23,
        sliceX: 3,
        anims: {
            "fly": {
                from: 0,
                to: 2,
                loop: true,
                speed: 10,
            }
        }
    },
    "get_ready": {
        x: 295,
        y: 59,
        width: 92,
        height: 25,
    },
    "game_over": {
        x: 395,
        y: 59,
        width: 96,
        height: 25,
    },
    "restart": {
        x: 354,
        y: 118,
        width: 52,
        height: 30,
    }
});
```

First, what is a spritesheet?

A spritesheet is one image that contains multiple smaller images.
Instead of loading every object as a separate image, we can load one
image and tell KAPLAY where each sprite is located.

### `k.loadSpriteAtlas(...)`

This tells KAPLAY to load a spritesheet atlas.

The first argument is the image path:

``` javascript
"sprites/flappybird.png"
```

The second argument is an object describing the individual sprites
inside that image.

The path is resolved relative to the asset root configured above. With a
Vite project, make sure the file is actually available at the expected
public URL. If the path doesn't load, check the browser's developer
console and network panel.

### Understanding `x`, `y`, `width` and `height`

Let's take the daytime background:

``` javascript
"bg_day": {
    x: 0,
    y: 0,
    width: 144,
    height: 256,
},
```

Imagine that the spritesheet is a big grid.

-   `x` is the horizontal starting coordinate of the sprite.
-   `y` is the vertical starting coordinate.
-   `width` is how wide the sprite is.
-   `height` is how tall the sprite is.

Our daytime background starts at `(0, 0)` and is 144 by 256 pixels.

### The night background

``` javascript
"bg_night": {
    x: 146,
    y: 0,
    width: 144,
    height: 256,
},
```

This works in exactly the same way. The difference is that the night
background starts at a different location in the spritesheet.

### The ground

``` javascript
"ground": {
    x: 292,
    y: 0,
    width: 144,
    height: 56,
},
```

The ground is 144 pixels wide and 56 pixels tall. It's shorter than the
background because it only occupies the bottom part of the screen.

### The pipes

``` javascript
"pipe_green_top": {
    x: 56,
    y: 323,
    width: 26,
    height: 160,
},
"pipe_green_bottom": {
    x: 84,
    y: 323,
    width: 26,
    height: 160,
},
```

These two entries extract the upper and lower green pipes.

Both are 26 pixels wide and 160 pixels tall, but they start at different
horizontal positions in the spritesheet.

### The bird

``` javascript
"bird_yellow": {
    x: 0,
    y: 483,
    width: 84,
    height: 23,
    sliceX: 3,
```

Our bird has three animation frames stored side by side.

The whole bird section is 84 pixels wide. By setting `sliceX: 3`, we
tell KAPLAY to divide that section into three horizontal frames.

Each frame is 28 pixels wide and 23 pixels tall.

### Defining the flying animation

``` javascript
anims: {
    "fly": {
        from: 0,
        to: 2,
        loop: true,
        speed: 10,
    }
}
```

`anims` lets us define animations for this sprite.

-   `"fly"` is the name we'll use to play the animation.
-   `from: 0` means start at frame zero.
-   `to: 2` means finish at frame two.
-   `loop: true` means repeat the animation continuously.
-   `speed: 10` sets the animation playback speed to 10 frames per
    second.

So KAPLAY will keep switching between the three frames, making the bird
flap its wings.

### The remaining UI sprites

``` javascript
"get_ready": {
    x: 295,
    y: 59,
    width: 92,
    height: 25,
},
```

This extracts the Get Ready image.

``` javascript
"game_over": {
    x: 395,
    y: 59,
    width: 96,
    height: 25,
},
```

This extracts the Game Over image.

``` javascript
"restart": {
    x: 354,
    y: 118,
    width: 52,
    height: 30,
},
```

This extracts the restart button.

We're loading these assets now, even though the supplied game logic only
uses the Game Over image. We can add a ready screen and restart button
later.

Finally, `});` closes the spritesheet configuration.

------------------------------------------------------------------------

## Part D --- Creating the two backgrounds

``` javascript
const bg1 = k.add([
    k.sprite("bg_day"),
    k.pos(0, 0)
]);

const bg2 = k.add([
    k.sprite("bg_day"),
    k.pos(144, 0)
]);
```

Now that our sprites are loaded, let's actually put them on the screen.

Remember, we want two backgrounds moving continuously.

### `const bg1 = ...`

We're creating a variable called `bg1`. It will store our first
background game object.

### `k.add([ ... ])`

`add()` creates a game object and adds it to the game.

The square brackets contain the components that we want to attach to
this object.

A KAPLAY game object is built from components. Each component gives it
some kind of property or behaviour.

### `k.sprite("bg_day")`

This component tells KAPLAY which sprite to display.

We're using the daytime background that we loaded earlier.

### `k.pos(0, 0)`

This sets the object's position.

The first number is its horizontal position (`x`), and the second is its
vertical position (`y`).

Our first background starts at `(0, 0)`, which is the top-left corner of
the game world.

### Creating `bg2`

``` javascript
const bg2 = k.add([
    k.sprite("bg_day"),
    k.pos(144, 0)
]);
```

This is almost the same as the first background.

The only difference is its x-coordinate: `144`.

Why 144? Because our background is 144 pixels wide. So the second
background starts exactly where the first one ends.

We now have two backgrounds next to each other:

``` text
Screen
┌────────────────┬────────────────┐
│                │                │
│      bg1       │      bg2       │
│                │                │
└────────────────┴────────────────┘
0               144              288
```

Later, we'll move both to the left and recycle whichever one leaves the
screen.

------------------------------------------------------------------------

## Part E --- Creating the ground

``` javascript
const ground1 = k.add([
    k.sprite("ground"),
    k.pos(0, 200),
    k.body({ isStatic: true }),
    k.z(2),
    k.area(),
    "kill"
]);

const ground2 = k.add([
    k.sprite("ground"),
    k.pos(144, 200),
    k.body({ isStatic: true }),
    k.z(2),
    k.area(),
    "kill"
]);
```

This is similar to creating the backgrounds, but now we have a few new
components.

### `k.sprite("ground")`

This displays the ground sprite we loaded earlier.

### `k.pos(0, 200)`

This places the first ground at x = 0 and y = 200.

Our game is 256 pixels tall, and the ground sprite is 56 pixels tall. So
placing it at y = 200 makes its bottom line up with the bottom of the
game:

`200 + 56 = 256`

The second ground starts at x = 144, so the two ground sprites sit side
by side.

### `k.body({ isStatic: true })`

This adds a physics body.

A static body is meant to be an immovable physics object. We use it for
things like the ground and pipes because they shouldn't fall due to
gravity.

We're manually scrolling the ground in our update code. If your KAPLAY
version or physics setup does not behave as expected when manually
moving a static body, check the engine's current guidance for moving
static colliders.

### `k.z(2)`

This sets the object's drawing layer, or z value.

Objects with higher z values are drawn in front of objects with lower z
values.

We use `2` so that the ground is drawn above the background.

### `k.area()`

This adds a collision area to the object.

Without a collision area, KAPLAY doesn't have the shape it should use to
detect collisions with this object.

### `"kill"`

This is a tag.

A tag is a name we can attach to a game object so we can identify it
later.

We're calling this tag `"kill"` because the bird should lose when it
collides with the ground.

The second ground is created in exactly the same way, but its
x-coordinate is 144.

------------------------------------------------------------------------

## Part F --- Creating the bird

``` javascript
const bird = k.add([
    k.sprite("bird_yellow"),
    k.pos(k.width() / 4, (k.height() - 56) / 2),
    k.body(),
    k.area({
        shape: new k.Rect(k.vec2(4, 8), 14, 12)
    })
]);
```

FINALLY, our main character!

Let's break this down.

### `const bird = k.add([...])`

We create a new game object and store it in the variable `bird`.

### `k.sprite("bird_yellow")`

This displays our yellow bird sprite.

### `k.pos(k.width() / 4, (k.height() - 56) / 2)`

This sets the starting position of the bird.

Let's break the calculation down.

`k.width()` returns the logical width of our game, which is 144.

`k.width() / 4` is 36.

So the bird starts at x = 36, one-quarter of the way across the screen.

`k.height()` returns 256.

We subtract 56 because the ground is 56 pixels tall:

`256 - 56 = 200`

Then we divide by 2:

`200 / 2 = 100`

So the bird starts at approximately `(36, 100)`.

### `k.body()`

This gives the bird a physics body.

Unlike the ground and pipes, we don't make the bird static. It needs to
move under gravity and respond to jumps.

### `k.area({ ... })`

This adds a collision area to the bird.

``` javascript
shape: new k.Rect(k.vec2(4, 8), 14, 12)
```

We're defining a rectangular collision shape.

-   `k.vec2(4, 8)` is the rectangle's offset from the object's origin.
-   `14` is its width.
-   `12` is its height.

Why not just use the entire bird image as the collision area?

Because the image may contain transparent pixels around the bird. A
smaller collision rectangle can make collisions feel fairer.

The best collision size is something you test by playing the game.

------------------------------------------------------------------------

## Part G --- Creating the score text

``` javascript
const scoretext = k.add([
    k.text("0", {
        size: 12,
        width: 100,
        font: "sans-serif"
    }),
    k.pos(120, 20),
    k.z(100)
]);
```

We want the score to be visible on the screen.

### `k.text("0", { ... })`

This creates a text component.

The first argument, `"0"`, is the text we want to display.

The options describe how the text should look:

-   `size: 12` sets the font size.
-   `width: 100` sets the text layout width.
-   `font: "sans-serif"` requests a sans-serif font.

### `k.pos(120, 20)`

This positions the score near the top-right of our game screen.

### `k.z(100)`

This gives the score a high drawing layer so it appears in front of the
scenery.

We'll update the text whenever the score changes.

------------------------------------------------------------------------

## Part H --- Preparing to store pipes

``` javascript
let pipes = [];
```

This creates an empty array called `pipes`.

Why do we need it?

Because we will create new pipes while the game is running. We need a
way to keep track of the pipes currently on the screen.

An array lets us store multiple pipe objects together.

------------------------------------------------------------------------

## Part I --- Creating the pipe generator

This is one of the most interesting parts of the game.

``` javascript
const generatepipe = () => {
    let y = k.rand(minY, maxY);
    let gap = k.rand(minGap, maxGap);

    const pipe1 = k.add([
        k.sprite("pipe_green_top"),
        k.anchor("botleft"),
        k.pos(k.width(), y),
        k.area(),
        k.body({ isStatic: true }),
        "kill"
    ]);

    pipe1.add([
        k.sprite("pipe_green_bottom"),
        k.pos(0, gap),
        k.area(),
        k.body({ isStatic: true }),
        "kill"
    ]);

    pipe1.add([
        k.rect(1, gap),
        k.pos(13, 0),
        k.opacity(0),
        k.area(),
        "score"
    ]);

    pipes.push(pipe1);

    if (pipes.length > 2) {
        pipes.shift().destroy();
    }
};
```

### `const generatepipe = () => {`

We're creating an arrow function named `generatepipe`.

Whenever we call `generatepipe()`, the function creates a new pair of
pipes.

### `let y = k.rand(minY, maxY);`

`k.rand()` generates a random number between the supplied limits.

We're choosing a random vertical position between `minY` and `maxY`.

This means the pipe pair won't always appear at exactly the same height.

### `let gap = k.rand(minGap, maxGap);`

This chooses a random gap value between the minimum and maximum gap
settings.

The value controls how far below the top pipe the lower pipe is placed.

### Creating the parent pipe

``` javascript
const pipe1 = k.add([
    k.sprite("pipe_green_top"),
    k.anchor("botleft"),
    k.pos(k.width(), y),
    k.area(),
    k.body({ isStatic: true }),
    "kill"
]);
```

This creates the top pipe. It will also become the parent object for the
lower pipe and scoring area.

Let's understand the components.

`k.sprite("pipe_green_top")` displays the top pipe image.

`k.anchor("botleft")` sets the object's anchor point to its bottom-left
corner.

An anchor controls which point of a sprite is aligned with its position.
With `"botleft"`, the position refers to the bottom-left of the top pipe
rather than its default anchor.

`k.pos(k.width(), y)` places the pipe at the right edge of the game, at
the randomly selected vertical position.

Our game width is 144, so `k.width()` returns 144.

`k.area()` adds a collision area.

`k.body({ isStatic: true })` gives the pipe a static physics body.

`"kill"` gives the pipe the tag that will end the game if the bird
collides with it.

### Adding the bottom pipe as a child

``` javascript
pipe1.add([
    k.sprite("pipe_green_bottom"),
    k.pos(0, gap),
    k.area(),
    k.body({ isStatic: true }),
    "kill"
]);
```

Here's where the parent-child idea becomes useful.

We're calling `.add()` on `pipe1`, not on the main game context.

That means we're adding this new object as a child of `pipe1`.

The bottom pipe's position is relative to its parent.

`k.sprite("pipe_green_bottom")` displays the lower pipe.

`k.pos(0, gap)` places it at the same horizontal position as the parent,
but `gap` units below the parent's origin.

`k.area()` adds collision detection.

`k.body({ isStatic: true })` gives it a static physics body.

`"kill"` means colliding with this pipe should end the game too.

Because it's a child, moving the parent moves this pipe along with it.

### Adding the invisible scoring area

``` javascript
pipe1.add([
    k.rect(1, gap),
    k.pos(13, 0),
    k.opacity(0),
    k.area(),
    "score"
]);
```

We don't just want to detect collisions with pipes. We also want to
detect when the bird successfully passes through them.

So we're adding an invisible rectangle between the pipes.

`k.rect(1, gap)` creates a rectangle that is 1 unit wide and `gap` units
tall.

`k.pos(13, 0)` positions it inside the gap. The x offset is 13, roughly
around the middle of a 26-pixel-wide pipe pair.

`k.opacity(0)` makes the rectangle completely transparent.

`k.area()` gives it a collision area.

`"score"` is its tag. We'll listen for collisions with this tag and
increase the score.

The rectangle is invisible, but its collision area still works.

### Storing the pipe

``` javascript
pipes.push(pipe1);
```

`push()` adds an item to the end of an array.

We're adding the parent pipe to our `pipes` array.

We only need to store the parent because its children move with it.

### Keeping the number of pipes under control

``` javascript
if (pipes.length > 2) {
    pipes.shift().destroy();
}
```

Let's understand this.

`pipes.length` tells us how many items are in the array.

`if` checks a condition. The code inside runs only when the condition is
true.

So if we have more than two pipe groups, we remove the oldest one.

`pipes.shift()` removes and returns the first item in the array.

`.destroy()` removes that game object from the game.

This helps us avoid keeping lots of old pipe objects around.

------------------------------------------------------------------------

## Part J --- Starting the bird animation and handling input

``` javascript
bird.play("fly");

k.onClick(() => {
    bird.jump(70);
});

k.onKeyPress("space", () => {
    bird.jump(70);
});
```

### `bird.play("fly");`

Remember the animation we defined in the spritesheet?

We called it `"fly"`.

This line tells the bird to start playing that animation.

### `k.onClick(...)`

This registers a click event.

When the player clicks, KAPLAY runs the callback function.

Inside it:

``` javascript
bird.jump(70);
```

This tells the bird to jump using the supplied jump force.

### `k.onKeyPress("space", ...)`

This registers a keyboard event.

When the player presses the Space key, the callback runs and the bird
jumps.

Now the player can control the bird using either the mouse or the
keyboard.

**A small improvement:** Once the game ends, we should stop accepting
normal jump input. We'll add an `isRunning` check in the improved
version later.

------------------------------------------------------------------------

## Part K --- Detecting a collision and ending the game

``` javascript
bird.onCollide("kill", () => {
    k.setGravity(0);

    k.onClick(() => {
        bird.jump(0.000001);
    });

    k.onKeyPress("space", () => {
        bird.jump(0.00001);
    });

    isRunning = false;
    bird.stop("fly");

    k.add([
        k.sprite("game_over"),
        k.pos(k.center()),
        k.anchor("center"),
        k.z(100)
    ]);
});
```

This code runs when the bird collides with an object tagged `"kill"`.

Remember, we gave that tag to the ground and pipes.

### `bird.onCollide("kill", ...)`

This registers a collision event on the bird.

When the bird collides with an object carrying the `"kill"` tag, KAPLAY
runs the callback.

### `k.setGravity(0);`

This sets gravity to zero.

The intention is to stop gravity from continuing to pull the bird down
after the game ends.

It doesn't necessarily stop every kind of movement by itself; it only
changes gravity.

### The tiny jump callbacks

``` javascript
k.onClick(() => {
    bird.jump(0.000001);
});

k.onKeyPress("space", () => {
    bird.jump(0.00001);
});
```

The original code registers new click and Space handlers after the
collision, using a very tiny jump force.

The intention seems to be preventing the bird from making a normal jump
after losing.

However, the original click and Space handlers are still registered too.
Adding new handlers doesn't remove the old ones. A cleaner approach is
to register the controls once and check `isRunning` before jumping.
We'll use that approach in the improvements section.

### `isRunning = false;`

This marks the game as stopped.

Our update loop checks this variable and returns early when it is false.

### `bird.stop("fly");`

This stops the bird's `"fly"` animation.

### Displaying Game Over

``` javascript
k.add([
    k.sprite("game_over"),
    k.pos(k.center()),
    k.anchor("center"),
    k.z(100)
]);
```

We're creating a new game object to display the Game Over sprite.

`k.sprite("game_over")` displays the image we loaded earlier.

`k.pos(k.center())` places the object at the centre of the game.

`k.anchor("center")` makes the centre of the image line up with that
position.

`k.z(100)` puts it in front of most other game objects.

And that's how we display the Game Over message!

------------------------------------------------------------------------

## Part L --- Detecting a score

``` javascript
bird.onCollide("score", () => {
    score++;
    scoretext.text = score;
});
```

Remember the invisible rectangle we added between the pipes?

We gave it the `"score"` tag.

Now we're listening for collisions with that tag.

### `bird.onCollide("score", ...)`

When the bird touches the scoring area, KAPLAY runs this callback.

### `score++;`

This increases the score by one.

`score++` is shorthand for:

``` javascript
score = score + 1;
```

### `scoretext.text = score;`

This updates the text component to show the new score.

So every successful pipe crossing adds one point.

------------------------------------------------------------------------

## Part M --- The update loop

This is where everything starts moving.

``` javascript
k.onUpdate(() => {
    if (!isRunning) {
        return;
    }

    bg1.move(-speed / 4, 0);
    bg2.move(-speed / 4, 0);

    if (bg1.pos.x <= -k.width()) {
        bg1.pos.x = bg2.pos.x + k.width();
    }

    if (bg2.pos.x <= -k.width()) {
        bg2.pos.x = bg1.pos.x + k.width();
    }

    ground1.move(-speed, 0);
    ground2.move(-speed, 0);

    if (ground1.pos.x <= -k.width()) {
        ground1.pos.x = ground2.pos.x + k.width();
        generatepipe();
    }

    if (ground2.pos.x <= -k.width()) {
        ground2.pos.x = ground1.pos.x + k.width();
        generatepipe();
    }

    pipes.forEach(pipe => {
        pipe.move(-speed, 0);
    });

    bird.angle = bird.vel.y / 10;
    speed += speedIncrement;
});
```

### What is an update loop?

A game needs to check and update things continuously.

For example:

-   Move the background.
-   Move the ground.
-   Move the pipes.
-   Check the bird's movement.
-   Update the game's difficulty.

The update loop runs repeatedly while the game is active.

### Checking whether the game is running

``` javascript
if (!isRunning) {
    return;
}
```

The `!` symbol means NOT.

So `!isRunning` means "is the game not running?"

If the game has ended, `return` exits the callback immediately. Nothing
below it runs during that update.

### Moving the backgrounds

``` javascript
bg1.move(-speed / 4, 0);
bg2.move(-speed / 4, 0);
```

`move()` changes an object's position.

It accepts horizontal and vertical movement values.

The first value is `-speed / 4`, which moves the background left.

Why divide by four?

Because we want the background to move more slowly than the ground and
pipes. This creates a simple parallax effect.

The second value is `0` because the background doesn't move vertically.

### Recycling the first background

``` javascript
if (bg1.pos.x <= -k.width()) {
    bg1.pos.x = bg2.pos.x + k.width();
}
```

This checks whether the first background has completely left the screen.

`bg1.pos.x` is its horizontal position.

`-k.width()` is `-144`.

Once the background's x position reaches or goes past `-144`, we move it
to the right of the second background.

`bg2.pos.x + k.width()` calculates the position immediately after the
second background.

This creates the infinite scrolling effect.

### Recycling the second background

``` javascript
if (bg2.pos.x <= -k.width()) {
    bg2.pos.x = bg1.pos.x + k.width();
}
```

This does exactly the same thing, but for the second background.

Now both backgrounds can take turns moving off-screen and reappearing on
the right.

### Moving the ground

``` javascript
ground1.move(-speed, 0);
ground2.move(-speed, 0);
```

This moves both ground objects to the left.

Notice that we're using `speed`, not `speed / 4`.

That means the ground moves faster than the background.

### Recycling the first ground

``` javascript
if (ground1.pos.x <= -k.width()) {
    ground1.pos.x = ground2.pos.x + k.width();
    generatepipe();
}
```

When the first ground has completely left the screen, we move it to the
right of the second ground.

We also call:

``` javascript
generatepipe();
```

This creates a new pair of pipes.

### Recycling the second ground

``` javascript
if (ground2.pos.x <= -k.width()) {
    ground2.pos.x = ground1.pos.x + k.width();
    generatepipe();
}
```

This is the same process for the second ground.

Every time a ground segment loops around, a new pipe pair is generated.

### Moving all pipes

``` javascript
pipes.forEach(pipe => {
    pipe.move(-speed, 0);
});
```

`forEach()` runs a function once for every item in an array.

We're going through the `pipes` array and moving every pipe group to the
left.

Remember that the lower pipe and scoring area are children of the parent
pipe. Moving the parent moves them too.

### Rotating the bird

``` javascript
bird.angle = bird.vel.y / 10;
```

`bird.vel.y` is the bird's vertical velocity.

-   When the bird is falling, its vertical velocity is positive.
-   When the bird is moving upwards, its vertical velocity is negative.

We're using that value to change the bird's angle.

This makes the bird point downwards when falling and upwards when
jumping.

The division by 10 reduces how much the bird rotates.

You can experiment with this value to change the rotation effect.

### Increasing the speed

``` javascript
speed += speedIncrement;
```

This is shorthand for:

``` javascript
speed = speed + speedIncrement;
```

Every update, we increase the speed by `0.01`.

As the game continues, the ground and pipes move faster.

And that's the end of our original update loop!

------------------------------------------------------------------------

# 5. A few things to fix or improve in the original code

The original code is a great starting point, but there are a few things
a beginner should know before assuming it will run exactly as written.

## 5.1 Be consistent with the KAPLAY context

The original code uses both forms:

``` javascript
k.add([...]);
sprite("bg_day");
pos(0, 0);
```

The safer and clearer style is to use the context consistently:

``` javascript
k.add([
    k.sprite("bg_day"),
    k.pos(0, 0)
]);
```

The same applies to functions such as `add`, `text`, `body`, `area`,
`onClick`, `onUpdate`, `width` and `height`.

Use the API provided by the KAPLAY version installed in your project. If
your starter template deliberately exposes global functions, follow that
template consistently instead.

## 5.2 Don't register new input handlers after every collision

The original collision handler adds more click and keyboard handlers
after the bird loses.

But the original handlers are still active. The tiny jump handlers don't
cancel them.

A better pattern is to register the controls once:

``` javascript
k.onClick(() => {
    if (!isRunning) return;
    bird.jump(70);
});

k.onKeyPress("space", () => {
    if (!isRunning) return;
    bird.jump(70);
});
```

Now the player can only jump while `isRunning` is true.

## 5.3 The first pipes appear after the ground loops

In the supplied code, `generatepipe()` is called when a ground segment
loops around.

That means the game begins without pipes and the first pipe pair appears
after a ground segment has travelled off-screen.

If you want pipes to appear sooner, call `generatepipe()` once during
setup, after defining the function.

## 5.4 Speed should ideally be time-based

The original code increases speed once per update:

``` javascript
speed += speedIncrement;
```

Different devices can update at different rates. This means the game can
become harder at different speeds.

A more consistent approach uses the frame's delta time (`dt`), which
represents the time since the previous update. For example, the idea is:

``` javascript
speed += speedIncrement * dt;
```

The exact tuning value will need adjusting because `dt` is measured in
seconds.

The same principle applies to movement: time-based movement is generally
more consistent than moving a fixed amount per update.

## 5.5 Make sure the spritesheet path is correct

The code loads:

``` javascript
"sprites/flappybird.png"
```

That path must match the location of the file relative to the asset
root.

If the image doesn't appear, check:

1.  Is the file named exactly `flappybird.png`?
2.  Is it inside the `public/sprites` folder?
3.  Does the configured KAPLAY root resolve to the expected location?
4.  Does the browser's developer console show a missing-file error?

------------------------------------------------------------------------

# 6. Your turn --- experiment with the game

Now that we've gone through the code, don't just leave it as it is. Try
changing a few values and see what happens.

### Experiment 1 --- Change the game speed

Find:

``` javascript
let speed = 50;
```

Try `30`, `70` or `100`.

What changes?

### Experiment 2 --- Change gravity

Find:

``` javascript
k.setGravity(100);
```

Try a smaller and a larger value.

What happens to the bird's falling speed?

### Experiment 3 --- Change the jump force

Find:

``` javascript
bird.jump(70);
```

Try a few different values.

Does the bird jump higher or lower?

### Experiment 4 --- Change the pipe gap

Find:

``` javascript
const minGap = 40;
const maxGap = 100;
```

Try reducing the range.

Does the game become harder?

### Experiment 5 --- Change the background speed

Find:

``` javascript
bg1.move(-speed / 4, 0);
bg2.move(-speed / 4, 0);
```

Try dividing by `2` instead of `4`.

Does the background move faster?