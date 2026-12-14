# Solar-Powered Compost Tumbler

```package
fwd-climate-action=github:Forward-Education/pxt-climate-action#v2.1.1
```

```template
// Keep checking for sunlight
basic.forever(function () {
    // While there is lots of sunlight, spin the tumbler, then rest
    while (fwdSensors.solar1.isPastThreshold(95, fwdEnums.OverUnder.Over)) {
        fwdMotors.setSpeed(fwdBase.leftServo, 50)
        basic.pause(2000)
        fwdMotors.setSpeed(fwdBase.leftServo, 0)
        basic.pause(5000)
    }
})
```

## Welcome! @showdialog

Food scraps don't have to be garbage! In a **compost tumbler**, tiny living things called **decomposers** break scraps down into rich soil. Turning the tumbler mixes in air, which helps them work faster.

Today you will use a **compost tumbler** that is powered by the sun.

Build your compost tumbler before you start.

<img src="https://raw.githubusercontent.com/forward-education/pxt-climate-action/main/tutorial-assets/es-compost-render.webp" alt="Compost tumbler" style="display: block; width: 60%; margin:auto;">

## Three Parts @showdialog

This tutorial has three parts:

1. **Use:** Your code is ready. See how your compost tumbler works.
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

Your compost tumbler code is ready. Let's see what it does!

Click **Tell me more!** for help. Click the lightbulb for help with code.

## Use Step 1

Look at your compost tumbler. Can you name all of its parts?

~hint Tell me more!
- **Building blocks:** one baseplate, one circle, three cube connectors, three medium white frames, two medium white frames with holes for the servo motor, and one thin green frame
- **Robotic parts:** a Breakout Board, a micro:bit, a servo motor and a solar sensor
hint~

## Use Step 2

How do you think the parts work together to turn scraps into soil?

~hint Tell me more!
- The **building blocks** make the tumbler that holds the scraps. The thin green frame is the door!
- The **servo motor** spins the tumbler to mix the scraps and let air in.
- The **solar sensor** checks if there is enough sunlight to power the motor.
- The **micro:bit** is the brain. It runs the code that tells the motor when to spin.
hint~

## Use Step 3

Read the code. When do you think the tumbler will spin?

Test it! Shine a flashlight on the solar sensor for 10 to 30 seconds. The flashlight is like the sun. Were you right?

~hint Tell me more!
- The tumbler only spins when the solar sensor detects **lots** of light (more than 95%).
- While the light is on, the tumbler spins for 2 seconds, then rests for 5 seconds. This repeats.
- When you take the light away, it stops.
hint~

```blocks
basic.forever(function () {
    // @highlight
    while (fwdSensors.solar1.isPastThreshold(95, fwdEnums.OverUnder.Over)) {
        fwdMotors.setSpeed(fwdBase.leftServo, 50)
        basic.pause(2000)
        fwdMotors.setSpeed(fwdBase.leftServo, 0)
        basic.pause(5000)
    }
})
```

## Use Step 4

The code uses two **loops**. A loop makes code happen more than once. Can you find both?

~hint Tell me more!
- ``||basic:forever||`` runs all the time. It keeps checking the sunlight.
- ``||loops:while||`` repeats the code inside it **while** something is true. Here, it spins the tumbler while there is lots of sunlight.
hint~

```blocks
// @highlight
basic.forever(function () {
    // @highlight
    while (fwdSensors.solar1.isPastThreshold(95, fwdEnums.OverUnder.Over)) {
        fwdMotors.setSpeed(fwdBase.leftServo, 50)
        basic.pause(2000)
        fwdMotors.setSpeed(fwdBase.leftServo, 0)
        basic.pause(5000)
    }
})
```

## Use Step 5

How much can your tumbler hold?

Use a ruler to measure the **length**, **width** and **height** of the inside of your tumbler in centimetres. Then work out its **volume**.

~hint Tell me more!
- Volume = length × width × height
- Your answer is in **cubic centimetres** (cm³).
- 1 cm³ holds the same amount as 1 millilitre (mL).
hint~

## Use Step 6

Your class has **720 mL** of food scraps to compost.

- How many tumblers like yours would you need?
- What if you built one **big** tumbler instead? What length, width and height could it have?

~hint Tell me more!
- Number of tumblers: divide 720 by your tumbler's volume. Round up!
- One big tumbler: pick a length and a width, like 10 cm and 6 cm. Then height = 720 ÷ (10 × 6) = 12 cm.
- Check: 10 × 6 × 12 = 720. There are many right answers!
hint~

## Checkpoint: You Did It! @showdialog

Your compost tumbler works!

**Think:** Why is it good for the planet to compost food scraps instead of throwing them away?

You can stop here. Or click **Next** to go on to **Part 2: Modify**.

## Part 2: Modify @showdialog

Now you will change the code to learn how it works.

After each change, click `|Download|` and test your tumbler.

## Modify Step 1

Change **95** in ``||fwdSensors:solar1 is over 95 %||`` to **50**. Download and test with and without the flashlight.

What changes?

~hint Tell me more!
- The number is called the **threshold**. It decides how much light is enough.
- With a lower threshold, the tumbler spins even in dimmer light.
- It might even spin with just the classroom lights on!
hint~

```blocks
basic.forever(function () {
    // @highlight
    while (fwdSensors.solar1.isPastThreshold(50, fwdEnums.OverUnder.Over)) {
        fwdMotors.setSpeed(fwdBase.leftServo, 50)
        basic.pause(2000)
        fwdMotors.setSpeed(fwdBase.leftServo, 0)
        basic.pause(5000)
    }
})
```

## Modify Step 2

Change the threshold back to **95**.

```blocks
basic.forever(function () {
    // @highlight
    while (fwdSensors.solar1.isPastThreshold(95, fwdEnums.OverUnder.Over)) {
        fwdMotors.setSpeed(fwdBase.leftServo, 50)
        basic.pause(2000)
        fwdMotors.setSpeed(fwdBase.leftServo, 0)
        basic.pause(5000)
    }
})
```

## Modify Step 3

Find the two ``||fwdMotors:set leftServo to||`` blocks. Which one starts the tumbler? Which one stops it?

Change **50** to **100**. Then try **-50**. What happens?

~hint Tell me more!
- **50%** starts the tumbler. **0%** stops it.
- **100%** spins it faster.
- A minus sign, like **-50%**, spins it the **other way**!
hint~

```blocks
basic.forever(function () {
    while (fwdSensors.solar1.isPastThreshold(95, fwdEnums.OverUnder.Over)) {
        // @highlight
        fwdMotors.setSpeed(fwdBase.leftServo, 100)
        basic.pause(2000)
        // @highlight
        fwdMotors.setSpeed(fwdBase.leftServo, 0)
        basic.pause(5000)
    }
})
```

## Modify Step 4

The two ``||basic:pause||`` blocks control **how long** the tumbler spins and how long it rests. 1000 ms is 1 second.

A tumbler needs to turn enough to mix the scraps, but turning too often wastes energy. Do some quick research: how often should a compost tumbler be turned? Change the pause numbers to match what you learn.

~hint Tell me more!
- The first pause is how long the tumbler **spins**.
- The second pause is how long it **rests**.
- A real tumbler might rest for hours or days! For testing, keep the numbers small, so you don't wait too long.
hint~

```blocks
basic.forever(function () {
    while (fwdSensors.solar1.isPastThreshold(95, fwdEnums.OverUnder.Over)) {
        fwdMotors.setSpeed(fwdBase.leftServo, 50)
        // @highlight
        basic.pause(3000)
        fwdMotors.setSpeed(fwdBase.leftServo, 0)
        // @highlight
        basic.pause(10000)
    }
})
```

## Challenge Time! @showdialog

**Challenge:** Let's show what the tumbler is doing on the micro:bit's screen.

We want:

- a **spinning** symbol while the tumbler turns
- a **resting** symbol while it waits

## Challenge Step 1

Open ``||basic:Basic||``. Drag a ``||basic:show leds||`` block **under** the block that starts the tumbler.

Draw a symbol that means "spinning" to you, like a wheel.

~hint Tell me more!
- Click the squares to turn LEDs on and off.
- The example shows a circle, like a wheel. Yours can be different!
hint~

```blocks
basic.forever(function () {
    while (fwdSensors.solar1.isPastThreshold(95, fwdEnums.OverUnder.Over)) {
        fwdMotors.setSpeed(fwdBase.leftServo, 50)
        // @highlight
        basic.showLeds(`
            . # # # .
            # . . . #
            # . . . #
            # . . . #
            . # # # .
            `)
        basic.pause(3000)
        fwdMotors.setSpeed(fwdBase.leftServo, 0)
        basic.pause(10000)
    }
})
```

## Challenge Step 2

Drag another ``||basic:show leds||`` block **under** the block that stops the tumbler.

Draw a symbol that means "resting".

Download and test with the flashlight. Does the screen change when the tumbler spins and rests?

```blocks
basic.forever(function () {
    while (fwdSensors.solar1.isPastThreshold(95, fwdEnums.OverUnder.Over)) {
        fwdMotors.setSpeed(fwdBase.leftServo, 50)
        basic.showLeds(`
            . # # # .
            # . . . #
            # . . . #
            # . . . #
            . # # # .
            `)
        basic.pause(3000)
        fwdMotors.setSpeed(fwdBase.leftServo, 0)
        // @highlight
        basic.showLeds(`
            . . . . .
            . . . . .
            # # # # #
            . . . . .
            . . . . .
            `)
        basic.pause(10000)
    }
})
```

## Checkpoint: Great Work! @showdialog

Your compost tumbler now shows what it's doing!

**Think:** Why is it useful for a machine to show people what it's doing?

You can stop here. Or click **Next** to go on to **Part 3: Create**.

## Part 3: Create @showdialog

Now it's your turn!

**Challenge:** How could your compost tumbler work even better? Add your own idea to the code.

There are no steps this time. Try your idea, test it, and change it. Click the lightbulb if you need ideas.

## Create

Add your own idea to the compost tumbler. Download and test it.

~hint Need ideas?
- Count how many times the tumbler spins. Press **A** to show the count.
- Play a sound when the tumbler starts spinning.
- Press **B** to show the light level from the solar sensor.
- Spin one way, then the other way, to mix the scraps better.
hint~

## Reflection @showdialog

Think about your project:

- What was one challenge? How did you solve it?
- What is one thing you want to learn more about?

## Finished! @showdialog

Great work! Click `|Done|` to finish the tutorial.
