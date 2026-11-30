# Optimizing Plant Growth with LED Grow Lights

```package
fwd-climate-action=github:Forward-Education/pxt-climate-action#v2.1.1
```

```template
input.onButtonPressed(Button.A, function () {
    fwdMotors.setAngleAndWait(fwdBase.rightServo, 10)
    basic.showLeds(`
        # . # . #
        . # # # .
        # # # # #
        . # # # .
        # . # . #
        `)
    fwdLights.ledRing1.setAllPixelsColor(0xff0000)
    basic.pause(5000)
    fwdLights.ledRing1.setAllPixelsColor(0x000000)
    basic.clearScreen()
    fwdMotors.setAngleAndWait(fwdBase.rightServo, 0)
    basic.pause(5000)
})
input.onButtonPressed(Button.B, function () {
    fwdMotors.setAngleAndWait(fwdBase.rightServo, 60)
    basic.showLeds(`
        # . # . #
        . # # # .
        # # # # #
        . # # # .
        # . # . #
        `)
    fwdLights.ledRing1.setAllPixelsColor(0x0000ff)
    basic.pause(5000)
    fwdLights.ledRing1.setAllPixelsColor(0x000000)
    basic.clearScreen()
    fwdMotors.setAngleAndWait(fwdBase.rightServo, 0)
    basic.pause(5000)
})
input.onButtonPressed(Button.AB, function () {
    fwdMotors.setAngleAndWait(fwdBase.rightServo, 120)
    basic.showLeds(`
        # . # . #
        . # # # .
        # # # # #
        . # # # .
        # . # . #
        `)
    fwdLights.ledRing1.setAllPixelsColor(0xffffff)
    basic.pause(5000)
    fwdLights.ledRing1.setAllPixelsColor(0x000000)
    basic.clearScreen()
    fwdMotors.setAngleAndWait(fwdBase.rightServo, 0)
    basic.pause(5000)
})
fwdMotors.setAngleAndWait(fwdBase.rightServo, 0)

// @collapsed
function lightPlant (location: number, colour: number) {
    fwdMotors.setAngleAndWait(fwdBase.rightServo, location)
    basic.showLeds(`
        # . # . #
        . # # # .
        # # # # #
        . # # # .
        # . # . #
        `)
    fwdLights.ledRing1.setAllPixelsColor(colour)
    basic.pause(5000)
    fwdLights.ledRing1.setAllPixelsColor(0x000000)
    basic.clearScreen()
    fwdMotors.setAngleAndWait(fwdBase.rightServo, 0)
    basic.pause(5000)
}

input.onLogoEvent(TouchButtonEvent.Pressed, function () {
    lightPlant(10, 16711680)
})
```

## Welcome! @showdialog

A **vertical farm** grows plants in stacked rows, often indoors. Each row gets light from **LED grow lights**. Different plants need different colours and amounts of light.

Today you will use a **vertical farm prototype**. An LED arm moves to each row and gives those plants the light they need.

Build your vertical farm before you start.

<img src="https://raw.githubusercontent.com/forward-education/pxt-climate-action/main/tutorial-assets/gr9-verticalfarm-thumbnail-render.webp" alt="Vertical farm prototype" style="display: block; width: 60%; margin:auto;">

## Three Parts @showdialog

This tutorial has three parts:

1. **Use:** Your code is ready. See how the vertical farm works, and learn about **functions**.
2. **Modify:** Change the code and store your plant data in **lists**.
3. **Create:** Try your own idea.

You can stop after any part. Your work is saved.

## Get Ready @showdialog

Turn on your Breakout Board. Plug your micro:bit into your computer.

<img src="https://raw.githubusercontent.com/forward-education/pxt-climate-action/main/tutorial-assets/pluganim.webp" style="display: block; width: 45%; margin:auto;">

## Pair Your micro:bit @showdialog

Click the three dots beside the `|Download|` button. Click **Connect Device**. Follow the steps to pair your micro:bit.

<img src="https://raw.githubusercontent.com/forward-education/pxt-climate-action/main/tutorial-assets/pairmicrobitGIF.webp" alt="Pair your micro:bit" style="display: block; width: 60%; margin:auto;">

## Download

Click `|Download|` to send the code to your micro:bit.

## Part 1: Use @showdialog

Your vertical farm code is ready. Let's see what it does!

Click **Tell me more!** for help. Click the lightbulb for help with code.

## Use Step 1

Look at your vertical farm. Can you name all of its parts?

~hint Tell me more!
- **Building blocks:** one baseplate, two long frames, one medium frame, four small frames, one circle, three cube connectors and three corner connectors
- **Robotic parts:** a micro:bit, a Breakout Board, a battery, a positional servo motor, an LED ring and one long cable
hint~

## Use Step 2

What does each part do? How do the parts work together?

~hint Tell me more!
- The **building blocks** make the rows that hold the plants, and the **LED arm** that lights them.
- The **micro:bit** stores the code that runs the farm.
- The **Breakout Board** sends instructions from the micro:bit to the **LED ring** and the **servo motor**.
- The **servo motor** turns the LED arm so it can reach each row.
hint~

## Use Step 3

Press **A**. Watch closely and list everything that happens, in order.

Wait for the arm to finish before pressing again.

~hint Tell me more!
1. The LED arm moves to the **top** row.
2. The micro:bit shows a sun.
3. The LED ring turns **red** for 5 seconds.
4. The LED ring turns off and the sun disappears.
5. The LED arm moves back to where it started.

This is the light treatment for the plants in the top row.
hint~

## Use Step 4

Now press **B**. Then press **A+B** together. What is the same? What is different?

~hint Tell me more!
- **B** moves the arm to the **middle** row and turns the LED ring **blue**.
- **A+B** moves the arm to the **bottom** row and turns the LED ring **white**.
- Everything else is the same! Only the **angle** of the servo and the **colour** of the LEDs change.
hint~

## Use Step 5

Look at the code under ``||input:on button A pressed||``, ``||input:on button B pressed||`` and ``||input:on button A+B pressed||``.

Each one has the same 8 blocks. Only two numbers are different. That's a lot of repeated code!

```blocks
input.onButtonPressed(Button.A, function () {
    fwdMotors.setAngleAndWait(fwdBase.rightServo, 10)
    basic.showLeds(`
        # . # . #
        . # # # .
        # # # # #
        . # # # .
        # . # . #
        `)
    fwdLights.ledRing1.setAllPixelsColor(0xff0000)
    basic.pause(5000)
    fwdLights.ledRing1.setAllPixelsColor(0x000000)
    basic.clearScreen()
    fwdMotors.setAngleAndWait(fwdBase.rightServo, 0)
    basic.pause(5000)
})
```

## Use Step 6

A **function** is a block of code with a name that does one job. You can use it again and again.

Find the ``||functions:function lightPlant||`` block in your workspace. Click the arrow to open it.

~hint Tell me more!
- It has the same 8 steps as each button.
- But instead of numbers for the angle and colour, it uses **location** and **colour**. These are placeholders that can change each time.
hint~

```blocks
function lightPlant (location: number, colour: number) {
    fwdMotors.setAngleAndWait(fwdBase.rightServo, location)
    basic.showLeds(`
        # . # . #
        . # # # .
        # # # # #
        . # # # .
        # . # . #
        `)
    fwdLights.ledRing1.setAllPixelsColor(colour)
    basic.pause(5000)
    fwdLights.ledRing1.setAllPixelsColor(0x000000)
    basic.clearScreen()
    fwdMotors.setAngleAndWait(fwdBase.rightServo, 0)
    basic.pause(5000)
}
```

## Use Step 7

To use a function, you **call** it.

Find ``||input:on logo pressed||``. It has a ``||functions:call lightPlant||`` block. Touch the **logo** on the front of the micro:bit.

What happens? Does it look like anything you've seen?

~hint Tell me more!
- It does the same thing as pressing **A**!
- **10** is the location (the angle) and **16711680** is the colour. The micro:bit stores red as the number 16711680.
hint~

```blocks
// @hide
function lightPlant (location: number, colour: number) {
    fwdMotors.setAngleAndWait(fwdBase.rightServo, location)
    basic.showLeds(`
        # . # . #
        . # # # .
        # # # # #
        . # # # .
        # . # . #
        `)
    fwdLights.ledRing1.setAllPixelsColor(colour)
    basic.pause(5000)
    fwdLights.ledRing1.setAllPixelsColor(0x000000)
    basic.clearScreen()
    fwdMotors.setAngleAndWait(fwdBase.rightServo, 0)
    basic.pause(5000)
}
input.onLogoEvent(TouchButtonEvent.Pressed, function () {
    lightPlant(10, 16711680)
})
```

## Use Step 8

Let's use the function to tidy up the code!

Delete all the blocks inside ``||input:on button A pressed||``, ``||input:on button B pressed||`` and ``||input:on button A+B pressed||``. Put a ``||functions:call lightPlant||`` block in each one, with these numbers:

- **A:** 10 and 16711680 (red)
- **B:** 60 and 255 (blue)
- **A+B:** 120 and 16777215 (white)

Then delete ``||input:on logo pressed||``.

~hint Tell me more!
- Tip: right-click the ``||functions:call lightPlant||`` block and click **Duplicate** to copy it.
- ``||functions:call lightPlant||`` is also in the ``||functions:Functions||`` drawer.
hint~

```blocks
// @hide
function lightPlant (location: number, colour: number) {
    fwdMotors.setAngleAndWait(fwdBase.rightServo, location)
    basic.showLeds(`
        # . # . #
        . # # # .
        # # # # #
        . # # # .
        # . # . #
        `)
    fwdLights.ledRing1.setAllPixelsColor(colour)
    basic.pause(5000)
    fwdLights.ledRing1.setAllPixelsColor(0x000000)
    basic.clearScreen()
    fwdMotors.setAngleAndWait(fwdBase.rightServo, 0)
    basic.pause(5000)
}
input.onButtonPressed(Button.A, function () {
    lightPlant(10, 16711680)
})
input.onButtonPressed(Button.B, function () {
    lightPlant(60, 255)
})
input.onButtonPressed(Button.AB, function () {
    lightPlant(120, 16777215)
})
```

## Use Step 9

Download your code. Press **A**, **B** and **A+B**.

Does your farm work the same way as before?

~hint Tell me more!
- It should work exactly the same!
- But now each button uses **1** block instead of **8**. The code is shorter and easier to read.
hint~

## Checkpoint: You Did It! @showdialog

You used a function to make your code shorter and easier to read!

**Think:** Why do you think programmers use functions instead of writing the same code again and again?

You can stop here. Or click **Next** to go on to **Part 2: Modify**.

## Part 2: Modify @showdialog

Now you will change the code to learn how it works.

After each change, click `|Download|` and test your farm.

## Modify Step 1

Change the **first** number in the ``||functions:call lightPlant||`` block under **A** to a number between 10 and 60. Download and press **A**.

What changed?

~hint Tell me more!
- The LED arm moves to a different spot.
- The first number is the **angle** of the servo. It controls which row the arm reaches.
hint~

```blocks
// @hide
function lightPlant (location: number, colour: number) {
    fwdMotors.setAngleAndWait(fwdBase.rightServo, location)
    basic.showLeds(`
        # . # . #
        . # # # .
        # # # # #
        . # # # .
        # . # . #
        `)
    fwdLights.ledRing1.setAllPixelsColor(colour)
    basic.pause(5000)
    fwdLights.ledRing1.setAllPixelsColor(0x000000)
    basic.clearScreen()
    fwdMotors.setAngleAndWait(fwdBase.rightServo, 0)
    basic.pause(5000)
}
input.onButtonPressed(Button.A, function () {
    // @highlight
    lightPlant(30, 16711680)
})
```

## Modify Step 2

Now change the **second** number under **A**. Download and press **A**.

What changed?

~hint Tell me more!
- The LED ring is a new colour!
- The second number is the **colour**. Try **65280** for green or **16776960** for yellow.
- Tip: you can type a hex colour code like **0x00ffff** (cyan) and MakeCode turns it into a number.
hint~

```blocks
// @hide
function lightPlant (location: number, colour: number) {
    fwdMotors.setAngleAndWait(fwdBase.rightServo, location)
    basic.showLeds(`
        # . # . #
        . # # # .
        # # # # #
        . # # # .
        # . # . #
        `)
    fwdLights.ledRing1.setAllPixelsColor(colour)
    basic.pause(5000)
    fwdLights.ledRing1.setAllPixelsColor(0x000000)
    basic.clearScreen()
    fwdMotors.setAngleAndWait(fwdBase.rightServo, 0)
    basic.pause(5000)
}
input.onButtonPressed(Button.A, function () {
    // @highlight
    lightPlant(30, 65280)
})
```

## Modify Step 3

Change both numbers under **A** back to **10** and **16711680**.

```blocks
// @hide
function lightPlant (location: number, colour: number) {
    fwdMotors.setAngleAndWait(fwdBase.rightServo, location)
    basic.showLeds(`
        # . # . #
        . # # # .
        # # # # #
        . # # # .
        # . # . #
        `)
    fwdLights.ledRing1.setAllPixelsColor(colour)
    basic.pause(5000)
    fwdLights.ledRing1.setAllPixelsColor(0x000000)
    basic.clearScreen()
    fwdMotors.setAngleAndWait(fwdBase.rightServo, 0)
    basic.pause(5000)
}
input.onButtonPressed(Button.A, function () {
    // @highlight
    lightPlant(10, 16711680)
})
```

## Modify Step 4

In the function, **location** and **colour** are called **parameters**. They are placeholders.

The numbers in each ``||functions:call lightPlant||`` block are called **arguments**. When the function runs, it swaps each parameter for its argument.

~hint Tell me more!
- When you press **A**, location becomes **10** and colour becomes **16711680**.
- When you press **B**, location becomes **60** and colour becomes **255**.
hint~

```blocks
// @highlight
function lightPlant (location: number, colour: number) {
    // @highlight
    fwdMotors.setAngleAndWait(fwdBase.rightServo, location)
    basic.showLeds(`
        # . # . #
        . # # # .
        # # # # #
        . # # # .
        # . # . #
        `)
    // @highlight
    fwdLights.ledRing1.setAllPixelsColor(colour)
    basic.pause(5000)
    fwdLights.ledRing1.setAllPixelsColor(0x000000)
    basic.clearScreen()
    fwdMotors.setAngleAndWait(fwdBase.rightServo, 0)
    basic.pause(5000)
}
input.onButtonPressed(Button.A, function () {
    // @highlight
    lightPlant(10, 16711680)
})
```

## Modify Step 5

A real vertical farm might have many rows, each with its own plants. We need a tidy way to store all that data.

A **list** stores many values in order. Let's make two lists: one for each row's **location** and one for each row's **colour**.

## Modify Step 6

Open ``||arrays:Arrays||``. Drag ``||arrays:set list to||`` into ``||basic:on start||``. Click **list**, choose **New variable**, and name it **locations**.

Put the location numbers in the list, in order: **10**, **60**, **120**.

~hint Tell me more!
- Click **+** on the block to add more spaces.
- The order matters! Top row first, then middle, then bottom.
hint~

```blocks
fwdMotors.setAngleAndWait(fwdBase.rightServo, 0)
// @highlight
let locations = [10, 60, 120]
```

## Modify Step 7

Do it again to make a list called **colours**. Put the colour numbers in the same order: **16711680**, **255**, **16777215**.

```blocks
fwdMotors.setAngleAndWait(fwdBase.rightServo, 0)
let locations = [10, 60, 120]
// @highlight
let colours = [16711680, 255, 16777215]
```

## Modify Step 8

Each item in a list has a number called its **index**. The first item is index **0**, the second is index **1**, and so on.

~hint Tell me more!
- Top row data is always at index **0**.
- Middle row data is always at index **1**.
- Bottom row data is always at index **2**.
hint~

## Modify Step 9

Now the function only needs to know **which row**. Let's change it to use one parameter called **index**.

Right-click the ``||functions:function lightPlant||`` block and click **Edit Function**. Delete the **colour** parameter. Rename **location** to **index**. Click **Done**.

~hint Tell me more!
- To delete a parameter, click it and then click the trash can.
- Some blocks may look broken now. We'll fix them in the next step!
hint~

## Modify Step 10

Make the function get its data from the lists.

Open ``||arrays:Arrays||`` and drag out two ``||arrays:list get value at 0||`` blocks.

- Put one in ``||fwdMotors:set rightServo to||``. Pick **locations**.
- Put one in ``||fwdLights:set all ledRing1 pixels to||``. Pick **colours**.
- Drag **index** from the function block into both of them.

```blocks
let locations = [10, 60, 120]
let colours = [16711680, 255, 16777215]
function lightPlant (index: number) {
    // @highlight
    fwdMotors.setAngleAndWait(fwdBase.rightServo, locations[index])
    basic.showLeds(`
        # . # . #
        . # # # .
        # # # # #
        . # # # .
        # . # . #
        `)
    // @highlight
    fwdLights.ledRing1.setAllPixelsColor(colours[index])
    basic.pause(5000)
    fwdLights.ledRing1.setAllPixelsColor(0x000000)
    basic.clearScreen()
    fwdMotors.setAngleAndWait(fwdBase.rightServo, 0)
    basic.pause(5000)
}
```

## Modify Step 11

Last, fix the ``||functions:call lightPlant||`` blocks. Each one now needs just **one** number: the index of the row.

What should **A**, **B** and **A+B** use? Try it, then check the lightbulb.

~hint Tell me more!
- **A** lights the top row, so it uses index **0**.
- **B** lights the middle row: index **1**.
- **A+B** lights the bottom row: index **2**.
hint~

```blocks
let locations = [10, 60, 120]
let colours = [16711680, 255, 16777215]
// @hide
function lightPlant (index: number) {
    fwdMotors.setAngleAndWait(fwdBase.rightServo, locations[index])
    basic.showLeds(`
        # . # . #
        . # # # .
        # # # # #
        . # # # .
        # . # . #
        `)
    fwdLights.ledRing1.setAllPixelsColor(colours[index])
    basic.pause(5000)
    fwdLights.ledRing1.setAllPixelsColor(0x000000)
    basic.clearScreen()
    fwdMotors.setAngleAndWait(fwdBase.rightServo, 0)
    basic.pause(5000)
}
input.onButtonPressed(Button.A, function () {
    // @highlight
    lightPlant(0)
})
input.onButtonPressed(Button.B, function () {
    // @highlight
    lightPlant(1)
})
input.onButtonPressed(Button.AB, function () {
    // @highlight
    lightPlant(2)
})
```

## Modify Step 12

Download and test. Press **A**, **B** and **A+B**.

Does your farm still work the same way?

~hint Tell me more!
- It should work just like before!
- The difference is that all the plant data is now stored in lists. To change a row's light, you only change the list.
hint~

## Challenge Time! @showdialog

**Challenge:** Plants need different **amounts** of light. Right now, every row gets 5 seconds.

Give each row its own time:

- **Top row:** 5 seconds
- **Middle row:** 10 seconds
- **Bottom row:** 7 seconds

## Challenge Step 1

Make a new list called **durations** in ``||basic:on start||``.

~hint Tell me more!
- The ``||basic:pause||`` block uses **milliseconds** (ms). 1 second is 1000 ms.
- So 5 seconds is 5000 ms.
hint~

```blocks
fwdMotors.setAngleAndWait(fwdBase.rightServo, 0)
let locations = [10, 60, 120]
let colours = [16711680, 255, 16777215]
// @highlight
let durations = [5000, 10000, 7000]
```

## Challenge Step 2

Change the function so the lights stay on for the right amount of time. Then download and test.

~hint Tell me more!
- Put a ``||arrays:list get value at||`` block in the **first** ``||basic:pause||`` block in the function. Pick **durations** and add **index**.
- That pause comes right after the LEDs turn on, so it controls how long they stay on.
hint~

```blocks
let locations = [10, 60, 120]
let colours = [16711680, 255, 16777215]
let durations = [5000, 10000, 7000]
function lightPlant (index: number) {
    fwdMotors.setAngleAndWait(fwdBase.rightServo, locations[index])
    basic.showLeds(`
        # . # . #
        . # # # .
        # # # # #
        . # # # .
        # . # . #
        `)
    fwdLights.ledRing1.setAllPixelsColor(colours[index])
    // @highlight
    basic.pause(durations[index])
    fwdLights.ledRing1.setAllPixelsColor(0x000000)
    basic.clearScreen()
    fwdMotors.setAngleAndWait(fwdBase.rightServo, 0)
    basic.pause(5000)
}
```

## Checkpoint: Great Work! @showdialog

Your vertical farm now gives each row its own light colour and time!

**Think:** Vertical farms can grow food indoors, all year. How could that help communities?

You can stop here. Or click **Next** to go on to **Part 3: Create**.

## Part 3: Create @showdialog

Now it's your turn!

**Challenge:** How could your vertical farm take even better care of its plants? Add your own idea to the code.

There are no steps this time. Try your idea, test it, and change it. Click the lightbulb if you need ideas.

## Create

Add your own idea to the vertical farm. Download and test it.

~hint Need ideas?
- Some plants need brighter light. Make a **brightness** list and use ``||fwdLights:set ledRing1 brightness to||`` in the function.
- Add a fourth row to your lists, and a new way to call it, like touching the logo.
- Show a different icon on the micro:bit for each row.
- Light all three rows, one after another, with a single button.
hint~

## Reflection @showdialog

Think about your project:

- What was one challenge? How did you solve it?
- What is one thing you want to learn more about?

## Finished! @showdialog

Great work! Click `|Done|` to finish the tutorial.
