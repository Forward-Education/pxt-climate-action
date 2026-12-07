# Data-Driven Smart Farming

```package
fwd-climate-action=github:Forward-Education/pxt-climate-action#v2.1.1
```

```template
let pumpStart = 0
let pumpStop = 0
input.onButtonPressed(Button.A, function () {
    pumpStart = input.runningTime()
    while (fwdSensors.moisture1.isPastThreshold(20, fwdEnums.OverUnder.Under)) {
        fwdMotors.pump.timedRun(500)
        basic.pause(1000)
    }
    pumpStop = input.runningTime()
})
input.onButtonPressed(Button.B, function () {
    basic.showLeds(`
        # # # # #
        # . # . #
        # . # # #
        # . . . #
        # # # # #
        `)
    basic.clearScreen()
    basic.showNumber(Math.round((pumpStop - pumpStart) / 1000))
    basic.pause(2000)
    basic.clearScreen()
})
```

## Welcome! @showdialog

Farmers need to give plants the right amount of water. Too little and the plants dry out. Too much wastes water. A **smart farm** uses sensors to water plants only when they need it.

Today you will use a **smart farming system** with a moisture sensor and a water pump.

Build your smart farm before you start.

<img src="https://raw.githubusercontent.com/forward-education/pxt-climate-action/main/tutorial-assets/gr8-smartfarm-projectrender.webp" alt="Smart farm project" style="display: block; width: 60%; margin:auto;">

## Three Parts @showdialog

This tutorial has three parts:

1. **Use:** Your code is ready. See how your smart farm works.
2. **Modify:** Change the code so the farm waters plants by itself.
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

Your smart farm code is ready. Let's see what it does!

Click **Tell me more!** for help. Click the lightbulb for help with code.

## Use Step 1

Look at your smart farm. Can you name all of its parts?

~hint Tell me more!
- **Building blocks:** one baseplate, three long white frames, two cube connectors and two corner connectors
- **Robotic parts:** a micro:bit, a Breakout Board, a battery, a water pump with tubing, a moisture sensor, an LED ring and two long cables
hint~

## Use Step 2

What does each part do? How do the parts work together?

~hint Tell me more!
- The **building blocks** are the skeleton. They hold everything up.
- The **micro:bit** is the brain. It stores the code that tells the farm what to do.
- The **Breakout Board** sends instructions from the micro:bit to the **pump**, **moisture sensor** and **LED ring**.
- The **moisture sensor** measures how wet the soil is, from 0% to 100%.
- The **pump** moves water to the plant.
hint~

## Use Step 3

Read the code under ``||input:on button A pressed||``.

When do you think the pump will turn **on**? When will it turn **off**?

```blocks
let pumpStart = 0
let pumpStop = 0
input.onButtonPressed(Button.A, function () {
    pumpStart = input.runningTime()
    // @highlight
    while (fwdSensors.moisture1.isPastThreshold(20, fwdEnums.OverUnder.Under)) {
        fwdMotors.pump.timedRun(500)
        basic.pause(1000)
    }
    pumpStop = input.runningTime()
})
```

## Water Safety @showdialog

**Important!** Water and electronics don't mix. Before you use any water:

- Keep cups of water **away from your computer**.
- Keep water away from the **micro:bit**, **Breakout Board**, **battery** and **cables**. Only the moisture sensor's tip, the tubing and a black pump should touch water.
- Put the cups on a tray or paper towel to catch spills.
- If water spills, unplug the micro:bit from the computer, turn off the Breakout Board, and tell your teacher.

## Use Step 4

Let's test it! Get ready:

- Fill a cup with water.
- **Black pump:** put the pump in the cup of water.
- **White pump:** do **not** put the pump in the water. Keep it outside the cup.
- Put the **moisture sensor** in an **empty** cup.
- Put the end of the tubing in the moisture sensor's cup.

Press **A** and watch. Were your predictions right?

~hint Tell me more!
- The pump turns on and fills the sensor's cup with water.
- It keeps going **while** the moisture is under 20%. A ``||loops:while||`` loop repeats its code for as long as something is true.
- When the moisture reaches 20%, the loop ends and the pump stops.
hint~

```blocks
let pumpStart = 0
let pumpStop = 0
input.onButtonPressed(Button.A, function () {
    pumpStart = input.runningTime()
    while (fwdSensors.moisture1.isPastThreshold(20, fwdEnums.OverUnder.Under)) {
        // @highlight
        fwdMotors.pump.timedRun(500)
        basic.pause(1000)
    }
    pumpStop = input.runningTime()
})
```

## Use Step 5

When the pump stops, press **B**. What do you see?

What do you think the number means?

~hint Tell me more!
- First you see a clock. Then you see a number.
- The number is **how long the pump ran**, in seconds.
hint~

```blocks
let pumpStart = 0
let pumpStop = 0
input.onButtonPressed(Button.B, function () {
    basic.showLeds(`
        # # # # #
        # . # . #
        # . # # #
        # . . . #
        # # # # #
        `)
    basic.clearScreen()
    // @highlight
    basic.showNumber(Math.round((pumpStop - pumpStart) / 1000))
    basic.pause(2000)
    basic.clearScreen()
})
```

## Use Step 6

How does the micro:bit know how long the pump ran? Find the blocks that work it out.

~hint Tell me more!
- The micro:bit always knows how long it has been on. This is ``||input:running time (ms)||``.
- When A is pressed, it saves the running time in a **variable** called **pumpStart**.
- When the pump stops, it saves the running time in **pumpStop**.
- When B is pressed, it does **pumpStop minus pumpStart**, then divides by 1000 to turn milliseconds into seconds.
hint~

```blocks
let pumpStart = 0
let pumpStop = 0
input.onButtonPressed(Button.A, function () {
    // @highlight
    pumpStart = input.runningTime()
    while (fwdSensors.moisture1.isPastThreshold(20, fwdEnums.OverUnder.Under)) {
        fwdMotors.pump.timedRun(500)
        basic.pause(1000)
    }
    // @highlight
    pumpStop = input.runningTime()
})
input.onButtonPressed(Button.B, function () {
    basic.showLeds(`
        # # # # #
        # . # . #
        # . # # #
        # . . . #
        # # # # #
        `)
    basic.clearScreen()
    // @highlight
    basic.showNumber(Math.round((pumpStop - pumpStart) / 1000))
    basic.pause(2000)
    basic.clearScreen()
})
```

## Use Step 7

Why does the **order** of these blocks matter? What would happen if ``||variables:set pumpStop||`` came **before** the ``||loops:while||`` loop?

~hint Tell me more!
- pumpStop would be saved before the pump even started.
- pumpStart and pumpStop would be almost the same, so B would show **0**.
- Like the order of operations in math, changing the order of code changes the answer.
hint~

## Checkpoint: You Did It! @showdialog

Your smart farm waters the plant and times the pump!

**Think:** Why would a farmer want to know how long the pump ran?

You can stop here. Or click **Next** to go on to **Part 2: Modify**.

## Part 2: Modify @showdialog

Now you will change the code to learn how it works.

After each change, click `|Download|` and test your farm.

## Modify Step 1

Some plants need wetter soil. Change **20** in the ``||loops:while||`` loop to **40**.

Empty the sensor's cup, then download and press **A**. What changes? Press **B** too.

~hint Tell me more!
- The pump runs **longer**, until the moisture reaches 40%.
- B shows a bigger number.
hint~

```blocks
let pumpStart = 0
let pumpStop = 0
input.onButtonPressed(Button.A, function () {
    pumpStart = input.runningTime()
    // @highlight
    while (fwdSensors.moisture1.isPastThreshold(40, fwdEnums.OverUnder.Under)) {
        fwdMotors.pump.timedRun(500)
        basic.pause(1000)
    }
    pumpStop = input.runningTime()
})
```

## Modify Step 2

Change the number back to **20**.

Now lift the moisture sensor **out** of the water and hold it in the air. What happens?

~hint Tell me more!
- Nothing happens! The sensor only checks the moisture when you press **A**.
- A real farmer can't stand by the farm pressing a button all day.
hint~

```blocks
let pumpStart = 0
let pumpStop = 0
// @highlight
input.onButtonPressed(Button.A, function () {
    pumpStart = input.runningTime()
    // @highlight
    while (fwdSensors.moisture1.isPastThreshold(20, fwdEnums.OverUnder.Under)) {
        fwdMotors.pump.timedRun(500)
        basic.pause(1000)
    }
    pumpStop = input.runningTime()
})
```

## Modify Step 3

Let's make the farm check the moisture **by itself**.

Open ``||loops:Loops||``. Drag out an ``||loops:every 500 ms||`` block. Move all the code from ``||input:on button A pressed||`` into it. Change **500** to **10000**. Then delete the empty ``||input:on button A pressed||``.

Download, then lift the sensor out of the water. Wait up to 10 seconds. What happens?

~hint Tell me more!
- 10000 ms is **10 seconds**. Now the farm checks the moisture every 10 seconds.
- When the sensor is dry, the pump turns on by itself!
- 10 seconds is good for testing. A real farm might check every few minutes, or every hour.
hint~

```blocks
let pumpStart = 0
let pumpStop = 0
// @highlight
loops.everyInterval(10000, function () {
    pumpStart = input.runningTime()
    while (fwdSensors.moisture1.isPastThreshold(20, fwdEnums.OverUnder.Under)) {
        fwdMotors.pump.timedRun(500)
        basic.pause(1000)
    }
    pumpStop = input.runningTime()
})
```

## Modify Step 4

Put the sensor back in the water. Wait 10 seconds, then press **B**.

What number do you see? Is that right?

~hint Tell me more!
- B shows **0**, even though the pump ran before!
- Every 10 seconds, the code sets pumpStart and pumpStop, even when the soil is already wet.
- So pumpStart and pumpStop are almost the same, and the time is lost.
hint~

## Modify Step 5

Let's fix this bug. We only want to time the pump when the soil is **dry**.

Open ``||logic:Logic||``. Drag an ``||logic:if then||`` block into ``||loops:every 10000 ms||``. Move all the code inside it.

For the condition, right-click ``||fwdSensors:moisture1 is under 20 %||`` and click **Duplicate**. Put the copy in the **if**.

~hint Tell me more!
- Now the timer code only runs when the soil is dry.
- Download and test: water the plant, wait 10 seconds, then press B. The time is saved!
hint~

```blocks
let pumpStart = 0
let pumpStop = 0
loops.everyInterval(10000, function () {
    // @highlight
    if (fwdSensors.moisture1.isPastThreshold(20, fwdEnums.OverUnder.Under)) {
        pumpStart = input.runningTime()
        while (fwdSensors.moisture1.isPastThreshold(20, fwdEnums.OverUnder.Under)) {
            fwdMotors.pump.timedRun(500)
            basic.pause(1000)
        }
        pumpStop = input.runningTime()
    }
})
```

## Challenge Time! @showdialog

**Challenge:** A farmer can't see what the code is doing. Let's add sounds and lights so they know the farm is working!

We want:

- a **beep** each time the farm checks the soil
- a **red dot** that spins around the LED ring **while** watering
- the LED ring to turn **green** when the plant is watered

## Challenge Step 1

Open ``||music:Music||``. Drag ``||music:play tone Middle C for 1 beat until done||`` into ``||loops:every 10000 ms||``. Put it at the very top, above the **if**.

Download. Do you hear a beep every 10 seconds?

```blocks
let pumpStart = 0
let pumpStop = 0
loops.everyInterval(10000, function () {
    // @highlight
    music.play(music.tonePlayable(262, music.beat(BeatFraction.Whole)), music.PlaybackMode.UntilDone)
    if (fwdSensors.moisture1.isPastThreshold(20, fwdEnums.OverUnder.Under)) {
        pumpStart = input.runningTime()
        while (fwdSensors.moisture1.isPastThreshold(20, fwdEnums.OverUnder.Under)) {
            fwdMotors.pump.timedRun(500)
            basic.pause(1000)
        }
        pumpStop = input.runningTime()
    }
})
```

## Challenge Step 2

At the start of watering, clear the LED ring and turn on one red LED.

Open ``||fwdLights:Lights||``. Inside the **if**, above ``||variables:set pumpStart||``, add:

- ``||fwdLights:set all ledRing1 pixels to||`` **black**
- ``||fwdLights:set ledRing1 pixel||`` **1** to **red**

```blocks
let pumpStart = 0
let pumpStop = 0
loops.everyInterval(10000, function () {
    music.play(music.tonePlayable(262, music.beat(BeatFraction.Whole)), music.PlaybackMode.UntilDone)
    if (fwdSensors.moisture1.isPastThreshold(20, fwdEnums.OverUnder.Under)) {
        // @highlight
        fwdLights.ledRing1.setAllPixelsColor(0x000000)
        // @highlight
        fwdLights.ledRing1.setPixelColor(fwdLights.LEDRingPixels.Pixel1, 0xff0000)
        pumpStart = input.runningTime()
        while (fwdSensors.moisture1.isPastThreshold(20, fwdEnums.OverUnder.Under)) {
            fwdMotors.pump.timedRun(500)
            basic.pause(1000)
        }
        pumpStop = input.runningTime()
    }
})
```

## Challenge Step 3

Now make the red dot move **while** the plant is watered.

Drag ``||fwdLights:rotate ledRing1 pattern by||`` **1** into the ``||loops:while||`` loop, under ``||basic:pause||``.

~hint Tell me more!
- **Rotate** moves every LED one spot around the ring.
- Because it's inside the while loop, the dot moves each time the pump runs.
hint~

```blocks
let pumpStart = 0
let pumpStop = 0
loops.everyInterval(10000, function () {
    music.play(music.tonePlayable(262, music.beat(BeatFraction.Whole)), music.PlaybackMode.UntilDone)
    if (fwdSensors.moisture1.isPastThreshold(20, fwdEnums.OverUnder.Under)) {
        fwdLights.ledRing1.setAllPixelsColor(0x000000)
        fwdLights.ledRing1.setPixelColor(fwdLights.LEDRingPixels.Pixel1, 0xff0000)
        pumpStart = input.runningTime()
        while (fwdSensors.moisture1.isPastThreshold(20, fwdEnums.OverUnder.Under)) {
            fwdMotors.pump.timedRun(500)
            basic.pause(1000)
            // @highlight
            fwdLights.ledRing1.rotate(1)
        }
        pumpStop = input.runningTime()
    }
})
```

## Challenge Step 4

Last, turn the ring **green** when watering is done.

Drag ``||fwdLights:set all ledRing1 pixels to||`` under ``||variables:set pumpStop||``, inside the **if**. Set it to **green**.

Download and test: lift the sensor out, then watch!

~hint Tell me more!
- The ring stays green until the next time the soil is dry.
- A farmer can tell at a glance that the plant was watered.
hint~

```blocks
let pumpStart = 0
let pumpStop = 0
loops.everyInterval(10000, function () {
    music.play(music.tonePlayable(262, music.beat(BeatFraction.Whole)), music.PlaybackMode.UntilDone)
    if (fwdSensors.moisture1.isPastThreshold(20, fwdEnums.OverUnder.Under)) {
        fwdLights.ledRing1.setAllPixelsColor(0x000000)
        fwdLights.ledRing1.setPixelColor(fwdLights.LEDRingPixels.Pixel1, 0xff0000)
        pumpStart = input.runningTime()
        while (fwdSensors.moisture1.isPastThreshold(20, fwdEnums.OverUnder.Under)) {
            fwdMotors.pump.timedRun(500)
            basic.pause(1000)
            fwdLights.ledRing1.rotate(1)
        }
        pumpStop = input.runningTime()
        // @highlight
        fwdLights.ledRing1.setAllPixelsColor(0x00ff00)
    }
})
```

## Checkpoint: Great Work! @showdialog

Your smart farm now waters plants by itself and shows the farmer what it's doing!

**Think:** How could smart farms like this help save water?

You can stop here. Or click **Next** to go on to **Part 3: Create**.

## Part 3: Create @showdialog

Now it's your turn!

**Challenge:** How could your smart farm help farmers even more? Add your own idea to the code.

There are no steps this time. Try your idea, test it, and change it. Click the lightbulb if you need ideas.

## Create

Add your own idea to the smart farm. Download and test it.

~hint Need ideas?
- Press **A+B** to show the moisture level on the micro:bit.
- Show a happy plant when the soil is wet, and a sad plant when it's dry.
- Use buttons to raise or lower the moisture target.
- Change the LED ring's colour as the moisture level changes.
hint~

## Reflection @showdialog

Think about your project:

- What was one challenge? How did you solve it?
- What is one thing you want to learn more about?

## Finished! @showdialog

Great work! Click `|Done|` to finish the tutorial.
