# Flood Protection: Sump Pump

```package
fwd-climate-action=github:Forward-Education/pxt-climate-action#v2.1.1
```

```template
// Press A+B to turn the pump off right away
input.onButtonPressed(Button.AB, function () {
    fwdMotors.pump.setActive(false)
})
// Touch the logo to run the pump by hand
input.onLogoEvent(TouchButtonEvent.Pressed, function () {
    fwdMotors.pump.timedRun(500)
})
// Keep checking how full the sump pit is
basic.forever(function () {
    if (fwdSensors.moisture1.isPastThreshold(20, fwdEnums.OverUnder.Over)) {
        fwdMotors.pump.timedRun(500)
        for (let index = 0; index < 2; index++) {
            music.play(music.tonePlayable(262, music.beat(BeatFraction.Whole)), music.PlaybackMode.UntilDone)
            music.play(music.tonePlayable(392, music.beat(BeatFraction.Whole)), music.PlaybackMode.UntilDone)
        }
    }
})
```

## Welcome! @showdialog

When it rains a lot, water soaks into the ground and can leak into basements. A **sump pump** sits in a pit at the lowest part of a home. When the pit fills with water, the pump moves the water away before it can flood the house.

Today you will use a **sump pump model** to protect a home from flooding!

Build your sump pump model before you start.

<img src="https://raw.githubusercontent.com/forward-education/pxt-climate-action/main/tutorial-assets/ms-sumppump-render.webp" alt="Sump pump model" style="display: block; width: 60%; margin:auto;">

## Three Parts @showdialog

This tutorial has three parts:

1. **Use:** Your code is ready. See how your sump pump works.
2. **Modify:** Change the code so you can adjust the pump.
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

Your sump pump code is ready. Let's see how it works **before** we add any water.

Click **Tell me more!** for help. Click the lightbulb for help with code.

## Use Step 1

Look at your sump pump model. What do you think each part represents in a real home?

~hint Tell me more!
- The **container** with the moisture sensor and pump is the **sump pit**, where water collects.
- The **moisture sensor** measures how full the sump pit is.
- The **pump** moves water out of the pit.
- The **second container** is where the water goes, like a **storm sewer** or a grassy area away from the home.
- The **micro:bit** is the brain. It decides when to turn on the pump and sound the alarm.
- The **Breakout Board** connects everything and powers it with its battery.
hint~

## Use Step 2

What do you think will happen when you touch the **logo** on the front of the micro:bit? Try it!

~hint Tell me more!
- The pump runs for half a second, then turns off.
- 500 ms is half a second.
- This lets a person run the pump by hand.
hint~

```blocks
input.onLogoEvent(TouchButtonEvent.Pressed, function () {
    // @highlight
    fwdMotors.pump.timedRun(500)
})
```

## Use Step 3

Now find ``||input:on button A+B pressed||``. What do you think it does?

~hint Tell me more!
- It turns the pump **off** right away.
- It's like an **emergency off switch**. You can use it any time the pump is running and you want it to stop.
hint~

```blocks
input.onButtonPressed(Button.AB, function () {
    // @highlight
    fwdMotors.pump.setActive(false)
})
```

## Use Step 4

With the sensor cable plugged in, **gently** hold the moisture sensor in your fist.

What happens?

~hint Tell me more!
- The sensor feels the moisture in your hand.
- The pump turns on and the micro:bit plays an alarm!
- Let go, and it stops.
hint~

## Use Step 5

Look at the code in the ``||basic:forever||`` loop.

How full does the sump pit need to be before the pump turns on?

~hint Tell me more!
- The **if** block checks ``||fwdSensors:moisture1 is over 20 %||``.
- When the pit is **more than 20% full**, the code inside runs.
hint~

```blocks
basic.forever(function () {
    // @highlight
    if (fwdSensors.moisture1.isPastThreshold(20, fwdEnums.OverUnder.Over)) {
        fwdMotors.pump.timedRun(500)
        for (let index = 0; index < 2; index++) {
            music.play(music.tonePlayable(262, music.beat(BeatFraction.Whole)), music.PlaybackMode.UntilDone)
            music.play(music.tonePlayable(392, music.beat(BeatFraction.Whole)), music.PlaybackMode.UntilDone)
        }
    }
})
```

## Use Step 6

Which block controls **how long** the pump runs each time?

~hint Tell me more!
- ``||fwdMotors:run pump for 500 ms||`` turns the pump on for 500 ms, which is half a second.
hint~

```blocks
basic.forever(function () {
    if (fwdSensors.moisture1.isPastThreshold(20, fwdEnums.OverUnder.Over)) {
        // @highlight
        fwdMotors.pump.timedRun(500)
        for (let index = 0; index < 2; index++) {
            music.play(music.tonePlayable(262, music.beat(BeatFraction.Whole)), music.PlaybackMode.UntilDone)
            music.play(music.tonePlayable(392, music.beat(BeatFraction.Whole)), music.PlaybackMode.UntilDone)
        }
    }
})
```

## Use Step 7

Find the ``||loops:repeat||`` loop. What does it do?

~hint Tell me more!
- A ``||loops:repeat||`` loop runs the blocks inside it a set number of times. This one repeats **2** times.
- Inside, two ``||music:play tone||`` blocks make an alarm sound.
- The alarm tells people in the home that the sump pump is working.
hint~

```blocks
basic.forever(function () {
    if (fwdSensors.moisture1.isPastThreshold(20, fwdEnums.OverUnder.Over)) {
        fwdMotors.pump.timedRun(500)
        // @highlight
        for (let index = 0; index < 2; index++) {
            music.play(music.tonePlayable(262, music.beat(BeatFraction.Whole)), music.PlaybackMode.UntilDone)
            music.play(music.tonePlayable(392, music.beat(BeatFraction.Whole)), music.PlaybackMode.UntilDone)
        }
    }
})
```

## Water Safety @showdialog

**Important!** Water and electronics don't mix. Before you use any water:

- Keep containers of water **away from your computer**.
- Keep water away from the **micro:bit**, **Breakout Board**, **battery** and **cables**. Only the moisture sensor's tip, the tubing and a black pump should touch water.
- Put your model on a tray or paper towel to catch spills.
- If water spills, unplug the micro:bit from the computer, turn off the Breakout Board, and tell your teacher.

## Use Step 8

Get your model ready for water:

- Put the moisture sensor back in the **sump pit** container.
- **Black pump:** put the pump in the sump pit container.
- **White pump:** do **not** put the pump in the water. Keep it outside the container.
- Make sure the tubing is firmly attached to the pump. Put the other end in the **second** container.

## Use Step 9

Slowly pour water into the sump pit container.

What happens when it's **more than 20% full**?

~hint Tell me more!
- The pump turns on and the alarm plays.
- The pump keeps moving water to the second container until the pit is under 20% full.
- If you need to stop the pump, press **A+B**.
hint~

## Use Step 10

Think about a real home. What does the water you poured into the sump pit represent?

~hint Tell me more!
- The water is like a **rainy day**!
- Rain soaks into the soil and raises the **water table**. The water drains into the sump pit.
- The sump pump moves it away before it can flood the home.
hint~

## Checkpoint: You Did It! @showdialog

Your sump pump protects the home from flooding!

**Think:** Our model uses **sound** to tell people the pump is on. How else could it let them know?

You can stop here. Or click **Next** to go on to **Part 2: Modify**.

## Part 2: Modify @showdialog

Now you will change the code to make your sump pump your own.

After each change, click `|Download|` and test your model. You can test with your hand or with water.

## Modify Step 1

Let's make the pump remove **more** water each time it turns on.

Change ``||fwdMotors:run pump for 500 ms||`` in the ``||basic:forever||`` loop so the pump runs **twice as long**.

~hint Tell me more!
- 500 ms is half a second. Twice as long is **1000 ms**, or 1 second.
hint~

```blocks
basic.forever(function () {
    if (fwdSensors.moisture1.isPastThreshold(20, fwdEnums.OverUnder.Over)) {
        // @highlight
        fwdMotors.pump.timedRun(1000)
        for (let index = 0; index < 2; index++) {
            music.play(music.tonePlayable(262, music.beat(BeatFraction.Whole)), music.PlaybackMode.UntilDone)
            music.play(music.tonePlayable(392, music.beat(BeatFraction.Whole)), music.PlaybackMode.UntilDone)
        }
    }
})
```

## Modify Step 2

Different homes might need the pump to turn on at different levels. Let's store the level in a **variable** so it's easy to change.

Open ``||variables:Variables||`` and click **Make a Variable**. Name it **threshold**.

Drag ``||variables:set threshold to||`` into ``||basic:on start||``. Set it to **25**.

~hint Tell me more!
- A **variable** stores a value that your code can use and change.
- **Threshold** means the level where something starts to happen.
hint~

```blocks
let threshold = 0
// @highlight
threshold = 25
```

## Modify Step 3

Now use the variable in the **if** block.

Drag a ``||variables:threshold||`` block into ``||fwdSensors:moisture1 is over 20 %||``, in place of **20**.

Download and test. When does the pump turn on now?

~hint Tell me more!
- The pump now turns on when the pit is more than **25%** full.
- Now the code gets the level from the variable, so we can change it while the code is running!
hint~

```blocks
let threshold = 0
threshold = 25
basic.forever(function () {
    // @highlight
    if (fwdSensors.moisture1.isPastThreshold(threshold, fwdEnums.OverUnder.Over)) {
        fwdMotors.pump.timedRun(1000)
        for (let index = 0; index < 2; index++) {
            music.play(music.tonePlayable(262, music.beat(BeatFraction.Whole)), music.PlaybackMode.UntilDone)
            music.play(music.tonePlayable(392, music.beat(BeatFraction.Whole)), music.PlaybackMode.UntilDone)
        }
    }
})
```

## Challenge Time! @showdialog

**Challenge:** Let a homeowner change the threshold **without** changing the code!

We want:

- Button **A** to **lower** the threshold by 5
- Button **B** to **raise** the threshold by 5
- The micro:bit to **show** the new threshold each time

## Challenge Step 1

Open ``||input:Input||``. Drag out an ``||input:on button A pressed||`` block.

Add ``||variables:change threshold by||`` inside it. Change **1** to **-5**.

~hint Tell me more!
- **-5** makes the threshold go **down** by 5 each time you press A.
hint~

```blocks
let threshold = 0
input.onButtonPressed(Button.A, function () {
    // @highlight
    threshold += -5
})
```

## Challenge Step 2

Now show the new threshold. Add these blocks under ``||variables:change threshold by||``, in order:

1. ``||basic:show number||``, with a ``||variables:threshold||`` block inside it
2. ``||basic:pause (ms)||`` set to **1000**
3. ``||basic:clear screen||``

Download and press A. Do you see the threshold?

```blocks
let threshold = 0
input.onButtonPressed(Button.A, function () {
    // @highlight
    threshold += -5
    // @highlight
    basic.showNumber(threshold)
    // @highlight
    basic.pause(1000)
    // @highlight
    basic.clearScreen()
})
```

## Challenge Step 3

Now do the same for button **B**, but make it go **up**.

Right-click ``||input:on button A pressed||`` and click **Duplicate**. Change **A** to **B**. Change **-5** to **5**.

```blocks
let threshold = 0
input.onButtonPressed(Button.B, function () {
    // @highlight
    threshold += 5
    // @highlight
    basic.showNumber(threshold)
    // @highlight
    basic.pause(1000)
    // @highlight
    basic.clearScreen()
})
```

## Challenge Step 4

Download and test with water. Press **A** a few times, then **B**.

How does changing the threshold change when the pump turns on?

~hint Tell me more!
- A **lower** threshold turns the pump on sooner, when there is less water. It runs **more often**.
- A **higher** threshold waits until there is more water. It runs **less often**.
hint~

## Checkpoint: Great Work! @showdialog

Your sump pump can now be adjusted with the buttons!

**Think:** Why might a homeowner want to change when the sump pump turns on?

You can stop here. Or click **Next** to go on to **Part 3: Create**.

## Part 3: Create @showdialog

Now it's your turn!

**Challenge:** How could your sump pump protect a home even better? Add your own idea to the code.

There are no steps this time. Try your idea, test it, and change it. Click the lightbulb if you need ideas.

## Create

Add your own idea to the sump pump. Download and test it.

~hint Need ideas?
- Stop the threshold from going below 0 or above 100.
- Use an LED ring to show how full the sump pit is.
- Make a different alarm sound, or flash the micro:bit screen.
- Show the moisture level when you touch the logo.
hint~

## Reflection @showdialog

Think about your project:

- What was one challenge? How did you solve it?
- How could sump pumps help keep a city safe during big storms?

## Finished! @showdialog

Great work! Click `|Done|` to finish the tutorial.
