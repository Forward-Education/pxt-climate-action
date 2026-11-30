# Coral Reef Bleaching Model

```package
fwd-climate-action=github:Forward-Education/pxt-climate-action#v2.1.1
```

```template
// Turn the dial left to cool the ocean by 1 degree
fwdButtons.dial1.onRotated(fwdEnums.ClockwiseCounterclockwise.Counterclockwise, function () {
    temperature += -1
})
// Turn the dial right to warm the ocean by 1 degree
fwdButtons.dial1.onRotated(fwdEnums.ClockwiseCounterclockwise.Clockwise, function () {
    temperature += 1
})
// The ocean starts at 28°C
let temperature = 28
// Always show the temperature on the micro:bit
basic.forever(function () {
    basic.showNumber(temperature)
})
// Check the temperature and set the coral colour
basic.forever(function () {
    if (temperature > 30) {
        fwdLights.ledRing1.setAllPixelsColor(0xffffff)
    } else {
        fwdLights.ledRing1.setAllPixelsColor(0xff0080)
    }
    basic.pause(100)
})
```

## Welcome! @showdialog

Coral reefs are home to about a quarter of all ocean animals. When the ocean gets too warm, coral can lose its colour and turn white. This is called **coral bleaching**.

Today you will use a **coral reef model** to see how ocean temperature affects coral.

Build your coral reef model before you start.

<img src="https://raw.githubusercontent.com/forward-education/pxt-climate-action/main/tutorial-assets/es-coralreef-render.webp" alt="Coral reef model" style="display: block; width: 60%; margin:auto;">

## Three Parts @showdialog

This tutorial has three parts:

1. **Use:** Your code is ready. See how your coral reef model works.
2. **Modify:** Change the code to see what each part does.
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

Your coral reef code is ready. Let's see what it does!

Click **Tell me more!** for help.

## Use Step 1

Look at your coral reef model. Can you name the parts you used to make it?

~hint Tell me more!
- **Building blocks:** a baseplate, a circle, four cube connectors and two medium white frames
- **Craft supplies:** tissue paper
- **Robotic parts:** a Breakout Board, a micro:bit, a dial and an LED ring
hint~

## Use Step 2

What do you think each part of your model represents?

~hint Tell me more!
- The **LED ring** represents the coral. Its colour shows if the coral is healthy or bleached.
- The **tissue paper** makes the LED ring look like the coral's tentacles.
- The **dial** controls the ocean temperature.
hint~

## Use Step 3

Slowly turn the dial **one notch to the right**. What do you notice?

~hint Tell me more!
- The number on the micro:bit goes up by 1.
- This number is the **ocean temperature** in °C. It starts at 28°C.
hint~

```blocks
let temperature = 28
fwdButtons.dial1.onRotated(fwdEnums.ClockwiseCounterclockwise.Clockwise, function () {
    temperature += 1
})
basic.forever(function () {
    basic.showNumber(temperature)
})
```

## Use Step 4

Now turn the dial **one notch to the left**. What happens?

The code stores the temperature in a **variable** called **temperature**.

~hint Tell me more!
- The temperature goes down by 1.
- A **variable** is like a box that holds information. Turning the dial changes what's in the box.
- The micro:bit keeps checking the box and shows the number on its screen.
hint~

```blocks
let temperature = 28
fwdButtons.dial1.onRotated(fwdEnums.ClockwiseCounterclockwise.Counterclockwise, function () {
    temperature += -1
})
```

## Use Step 5

Keep turning the dial to the right until the temperature is **above 30°C**.

What happens to the coral?

~hint Tell me more!
- The LED ring turns **white**. The coral has bleached!
- Real coral also turns white when the ocean gets too warm.
hint~

## Use Step 6

The coral changes colour because of a **conditional**. A conditional is a rule: **if** something is true, do this. **Else**, do that.

Can you find the conditional in your code?

~hint Tell me more!
- **If** the temperature is above 30°C, the coral bleaches (white).
- **Else** (30°C or lower), the coral stays healthy (pink).
hint~

```blocks
let temperature = 28
basic.forever(function () {
    if (temperature > 30) {
        fwdLights.ledRing1.setAllPixelsColor(0xffffff)
    } else {
        fwdLights.ledRing1.setAllPixelsColor(0xff0080)
    }
    basic.pause(100)
})
```

## Use Step 7

How is your model like a real coral reef? How is it **different**?

~hint Tell me more!
How it's alike:
- Warmer water makes the coral bleach.
- Coral starts out coloured and turns white, just like the LED ring.

How it's different:
- In our model, the coral bleaches all at once. Real coral bleaches slowly.
- Real coral can also bleach from pollution or too much sunlight.
- Our model doesn't show the fish and other animals that depend on the reef.
hint~

## Checkpoint: You Did It! @showdialog

Your coral reef model works!

**Think:** We can't turn a dial to cool the ocean. What could people do to help protect coral reefs?

You can stop here. Or click **Next** to go on to **Part 2: Modify**.

## Part 2: Modify @showdialog

Now you will change the code to learn how it works.

After each change, click `|Download|` and test your model.

## Modify Step 1

Some corals can handle warmer water than others.

Change the **30** in the conditional to **32**. Download your code and turn the dial.

Does the coral bleach sooner or later?

~hint Tell me more!
- The coral now bleaches **later**, when the temperature is above 32°C.
- Changing this number changes **when** the conditional is true.
hint~

```blocks
let temperature = 28
basic.forever(function () {
    // @highlight
    if (temperature > 32) {
        fwdLights.ledRing1.setAllPixelsColor(0xffffff)
    } else {
        fwdLights.ledRing1.setAllPixelsColor(0xff0080)
    }
    basic.pause(100)
})
```

## Modify Step 2

Change the number back to **30**. We'll use 30°C for the rest of the tutorial.

```blocks
let temperature = 28
basic.forever(function () {
    // @highlight
    if (temperature > 30) {
        fwdLights.ledRing1.setAllPixelsColor(0xffffff)
    } else {
        fwdLights.ledRing1.setAllPixelsColor(0xff0080)
    }
    basic.pause(100)
})
```

## Modify Step 3

Corals can be many colours! The pink in the **else** part of the conditional is your **healthy** coral.

Click the pink colour and try a different one. Download and test. Then change it back to **pink**.

~hint Tell me more!
- Don't pick white. White means bleached!
- We'll use pink for healthy coral in the rest of the tutorial.
hint~

```blocks
let temperature = 28
basic.forever(function () {
    if (temperature > 30) {
        fwdLights.ledRing1.setAllPixelsColor(0xffffff)
    } else {
        // @highlight
        fwdLights.ledRing1.setAllPixelsColor(0xff0080)
    }
    basic.pause(100)
})
```

## Challenge Time! @showdialog

**Challenge:** Real coral bleaches **slowly**, not all at once. Let's make the model more realistic!

We want:

- **2** white LEDs at **29°C**
- **4** white LEDs at **30°C**
- **all 8** white LEDs **above 30°C**

## Challenge Step 1

Click the **+** at the bottom of the ``||logic:if then else||`` block. This adds an **else if** section.

Then make the new condition say **temperature = 30**.

~hint Tell me more!
- Right-click **temperature > 30** and click **Duplicate**. Drag the copy into the **else if**.
- Click **>** and change it to **=**.
hint~

```blocks
let temperature = 28
basic.forever(function () {
    if (temperature > 30) {
        fwdLights.ledRing1.setAllPixelsColor(0xffffff)
    } else if (temperature == 30) {

    } else {
        fwdLights.ledRing1.setAllPixelsColor(0xff0080)
    }
    basic.pause(100)
})
```

## Challenge Step 2

First, make all the coral healthy. Open ``||fwdLights:Lights||``. Drag ``||fwdLights:set all ledRing1 pixels to||`` into the **else if**. Set it to **pink**, your healthy colour.

```blocks
let temperature = 28
basic.forever(function () {
    if (temperature > 30) {
        fwdLights.ledRing1.setAllPixelsColor(0xffffff)
    } else if (temperature == 30) {
        // @highlight
        fwdLights.ledRing1.setAllPixelsColor(0xff0080)
    } else {
        fwdLights.ledRing1.setAllPixelsColor(0xff0080)
    }
    basic.pause(100)
})
```

## Challenge Step 3

Now bleach **4** LEDs. Drag four ``||fwdLights:set ledRing1 pixel||`` blocks under it. Set them to pixels **1**, **3**, **5** and **7**, all **white**.

~hint Tell me more!
- ``||fwdLights:set ledRing1 pixel||`` changes **one** LED. The LEDs are numbered 1 to 8 around the ring.
- ``||fwdLights:set all ledRing1 pixels to||`` changes **all** of them at once.
- So first we make all 8 healthy, then we turn 4 of them white.
hint~

```blocks
let temperature = 28
basic.forever(function () {
    if (temperature > 30) {
        fwdLights.ledRing1.setAllPixelsColor(0xffffff)
    } else if (temperature == 30) {
        fwdLights.ledRing1.setAllPixelsColor(0xff0080)
        // @highlight
        fwdLights.ledRing1.setPixelColor(fwdLights.LEDRingPixels.Pixel1, 0xffffff)
        // @highlight
        fwdLights.ledRing1.setPixelColor(fwdLights.LEDRingPixels.Pixel3, 0xffffff)
        // @highlight
        fwdLights.ledRing1.setPixelColor(fwdLights.LEDRingPixels.Pixel5, 0xffffff)
        // @highlight
        fwdLights.ledRing1.setPixelColor(fwdLights.LEDRingPixels.Pixel7, 0xffffff)
    } else {
        fwdLights.ledRing1.setAllPixelsColor(0xff0080)
    }
    basic.pause(100)
})
```

## Challenge Step 4

Download your code. Turn the dial to **30°C**.

Are half of your LEDs white?

## Challenge Step 5

Now add another **else if** so **2** LEDs turn white at **29°C**.

Try it on your own first. Then check the lightbulb.

~hint Tell me more!
- Click **+** again to add another **else if**.
- Use the same steps as before, but with **29** and only **two** white pixels.
hint~

```blocks
let temperature = 28
basic.forever(function () {
    if (temperature > 30) {
        fwdLights.ledRing1.setAllPixelsColor(0xffffff)
    } else if (temperature == 30) {
        fwdLights.ledRing1.setAllPixelsColor(0xff0080)
        fwdLights.ledRing1.setPixelColor(fwdLights.LEDRingPixels.Pixel1, 0xffffff)
        fwdLights.ledRing1.setPixelColor(fwdLights.LEDRingPixels.Pixel3, 0xffffff)
        fwdLights.ledRing1.setPixelColor(fwdLights.LEDRingPixels.Pixel5, 0xffffff)
        fwdLights.ledRing1.setPixelColor(fwdLights.LEDRingPixels.Pixel7, 0xffffff)
    } else if (temperature == 29) {
        fwdLights.ledRing1.setAllPixelsColor(0xff0080)
        fwdLights.ledRing1.setPixelColor(fwdLights.LEDRingPixels.Pixel1, 0xffffff)
        fwdLights.ledRing1.setPixelColor(fwdLights.LEDRingPixels.Pixel5, 0xffffff)
    } else {
        fwdLights.ledRing1.setAllPixelsColor(0xff0080)
    }
    basic.pause(100)
})
```

## Challenge Step 6

Download your code. Slowly turn the dial from **28°C** up to **31°C**, then back down.

Does your coral bleach a little at a time?

~hint Tell me more!
- 28°C: all healthy
- 29°C: 2 white
- 30°C: 4 white
- 31°C: all white
- Turning the dial back down makes the coral healthy again.
hint~

## Checkpoint: Great Work! @showdialog

Your coral now bleaches a little at a time, just like real coral!

**Think:** Why is it important for scientists to spot coral bleaching early?

You can stop here. Or click **Next** to go on to **Part 3: Create**.

## Part 3: Create @showdialog

Now it's your turn!

**Challenge:** How else could your model show what happens to a coral reef? Add your own idea to the code.

There are no steps this time. Try your idea, test it, and change it. Click the lightbulb if you need ideas.

## Create

Add your own idea to the coral reef model. Download and test it.

~hint Need ideas?
- Add another stage, like 6 white LEDs at 31°C. You'll need to change **temperature > 30** too.
- Show a sad face on the micro:bit when the coral is fully bleached.
- Press button A to **reduce pollution** and cool the ocean by 2°C.
- Make bleached coral slowly turn healthy again when the water cools.
hint~

## Reflection @showdialog

Think about your project:

- What was one challenge? How did you solve it?
- What is one thing you want to learn more about?

## Finished! @showdialog

Great work, scientist! Click `|Done|` to finish the tutorial.
