# Hope Spot Monitoring Station

```package
fwd-climate-action=github:Forward-Education/pxt-climate-action#v2.1.1
radio=radio
```

```template
// Button A turns on the monitoring station
input.onButtonPressed(Button.A, function () {
    stationOn = true
})
// Function to rotate the sonar sensor in increments of 10 degrees
function rotateSensor () {
    fwdMotors.setAngleAndWait(fwdBase.rightServo, angle)
    angle += 10
    if (angle >= 210) {
        angle = 0
    }
}
// Button B turns off the monitoring station
input.onButtonPressed(Button.B, function () {
    stationOn = false
})
let angle = 0
let stationOn = false
stationOn = false // Make sure the station starts off
angle = 0 // Start the servo at 0 degrees
fwdLights.ledRing1.setAllPixelsColor(0x000000)
// Main loop to monitor ships
basic.forever(function () {
    // The rest of the code only runs if stationOn is TRUE. This is how the buttons turn the station on and off.
    if (stationOn == true) {
        // Check if nothing is nearby (distance > 0.1 m)
        if (fwdSensors.sonar1.distance() > 0.1) {
            fwdLights.ledRing1.setAllPixelsColor(0x000000) // Turn off the LED ring (safe zone)
            rotateSensor() // Keep scanning the area
        } else {
            fwdLights.ledRing1.setAllPixelsColor(0xff0000) // Set the LED ring to red (danger zone)
        }
        basic.pause(100)
    } else {
        fwdBase.rightServo.setEnabled(false) // Turn off the servo when the station is off
    }
})
```

## Welcome! @showdialog

**Hope Spots** are areas of the ocean that are especially important for marine life. Many are protected, but ships can still damage them by entering, anchoring, or polluting.

Today you will code a **Hope Spot Monitoring Station** that scans the water for ships and sends out a warning when one gets too close.

Build your station before you start.

<img src="https://raw.githubusercontent.com/forward-education/pxt-climate-action/main/tutorial-assets/hs-hopespots-station-render.webp" alt="Hope Spot monitoring station" style="display: block; width: 60%; margin:auto;">

## Three Parts @showdialog

This tutorial has three parts:

1. **Use:** Your code is ready. Get your station scanning for ships.
2. **Modify:** Tune the scan and add warning levels.
3. **Create:** Invent something new on your own.

You can stop after any part. Your work is saved.

## Get Ready @showdialog

Turn on your Breakout Board. Plug your micro:bit into your computer.

<img src="https://raw.githubusercontent.com/forward-education/pxt-climate-action/main/tutorial-assets/pluganim.webp" alt="Plug micro:bit into USB port on computer" style="display: block; width: 40%; margin:auto;">

## Pair Your micro:bit @showdialog

Click the three dots beside the `|Download|` button. Click **Connect Device**. Follow the steps to pair your micro:bit.

<img src="https://raw.githubusercontent.com/forward-education/pxt-climate-action/main/tutorial-assets/pairmicrobitGIF.webp" alt="Pair your micro:bit" style="display: block; width: 60%; margin:auto;">

## Download

Click `|Download|` to send the starter code to your micro:bit.

## Part 1: Use @showdialog

Your station's code is already in the workspace. Let's find out how it works.

1. Follow the steps at the top of the screen.
2. Click **Tell me more!** for more detail.
3. Click the lightbulb for help with the code.
4. Click the speech bubble on a block to read its comment.

<img src="https://raw.githubusercontent.com/forward-education/pxt-climate-action/main/tutorial-assets/tellmore_hintbox_gif.webp" style="display: block; width: 80%; margin:auto;">

## Use Step 1

Look at your station. Which electronic components can you find? How do you think they work together?

~hint Tell me more!
- The **positional servo motor** turns to set angles, between 0° and 270°.
- The **sonar sensor** measures distance by sending out sound waves and timing how long the echo takes to come back.
- The **LED ring** can show different colours.
- These parts connect to the **Breakout Board** through cables.
- The **micro:bit** holds the code that tells each part what to do and when.
hint~

## Use Step 2

Read the code in the workspace, including the comments.

What do you predict will happen when you run the program? Which parts of the code led to your prediction?

## Use Step 3

Press **A** to turn on the station.

Did it behave as you predicted? If not, what was different? Try to explain why.

## Use Step 4

The servo motor turns the sonar sensor so it can scan the area for ships. Watch it closely. Which angles does it scan?

Which part of the program controls this movement?

~hint Tell me more!
- The ``||functions:rotateSensor||`` **function** moves the sonar sensor to the current ``||variables:angle||``, then adds 10°.
- When the angle reaches 210°, it resets to 0° and starts a new scan.
- It may help to watch the servo in the simulator too!
hint~

```blocks
function rotateSensor () {
    fwdMotors.setAngleAndWait(fwdBase.rightServo, angle)
    angle += 10
    if (angle >= 210) {
        angle = 0
    }
}
```

## Use Step 5

A **function** is a named group of blocks that you can run by **calling** it. Where in the code is ``||functions:rotateSensor||`` called?

~hint Tell me more!
- It's called inside a **conditional statement** in ``||basic:forever||``.
- It only runs when ``||fwdSensors:sonar1 distance (m)||`` is **greater than 0.1 m**. In other words, the sensor keeps scanning as long as no ship is close.
hint~

```blocks
// @hide
function rotateSensor () {
    fwdMotors.setAngleAndWait(fwdBase.rightServo, angle)
    angle += 10
    if (angle >= 210) {
        angle = 0
    }
}
basic.forever(function () {
    if (stationOn == true) {
        if (fwdSensors.sonar1.distance() > 0.1) {
            fwdLights.ledRing1.setAllPixelsColor(0x000000)
            // @highlight
            rotateSensor()
        } else {
            fwdLights.ledRing1.setAllPixelsColor(0xff0000)
        }
        basic.pause(100)
    } else {
        fwdBase.rightServo.setEnabled(false)
    }
})
```

## Use Step 6

Functions make code easier to read, and they can be **reused**.

What other projects could use a scanning function like this?

~hint Tell me more!
- Scanning is useful any time you need to search across a range, like [tracking sunlight with a solar panel](https://learn.forwardedu.com/make-your-solar-panel-look-like-the-real-world-version/).
hint~

## Use Step 7

Pretend an object is a ship. Move it slowly toward the sonar sensor while the station scans.

What happens? Which part of the program causes it?

~hint Tell me more!
- When something is **within 0.1 m**, the LED ring turns **red**.
- The sensor also stops scanning, so it stays pointed at the ship.
hint~

```blocks
// @hide
function rotateSensor () {
    fwdMotors.setAngleAndWait(fwdBase.rightServo, angle)
    angle += 10
    if (angle >= 210) {
        angle = 0
    }
}
basic.forever(function () {
    if (stationOn == true) {
        if (fwdSensors.sonar1.distance() > 0.1) {
            fwdLights.ledRing1.setAllPixelsColor(0x000000)
            rotateSensor()
        } else {
            // @highlight
            fwdLights.ledRing1.setAllPixelsColor(0xff0000)
        }
        basic.pause(100)
    } else {
        fwdBase.rightServo.setEnabled(false)
    }
})
```

## Use Step 8

Press **B** to turn off the station. What happens to the servo motor?

~hint Tell me more!
- When ``||variables:stationOn||`` is false, the code in the **else** section turns the servo off.
- This saves battery while the station isn't scanning.
hint~

## Use Step 9

Imagine this station is built on a reclaimed [oil rig](https://en.wikipedia.org/wiki/Oil_platform).

Why might old oil rigs be valuable for marine conservation? Do some quick research to support your answer.

## Checkpoint: You Did It! @showdialog

Your station scans for ships and sends a warning when one gets too close!

**Think:** How could systems like this be used at scale to protect many Hope Spots?

You can stop here. Or click **Next** to go on to **Part 2: Modify**.

## Part 2: Modify @showdialog

Now you will tune your station, then add more detailed warnings.

After each change, click `|Download|` and test your station.

## Modify Step 1

Let's start by changing how the ``||functions:rotateSensor||`` function scans.

Change the number in ``||variables:change angle by 10||``. Try **20**, then try **5**. How does the sensor's movement change?

~hint Tell me more!
- A **bigger** step scans the area more **quickly**, but might miss a ship between steps.
- A **smaller** step scans more **slowly**, but more **thoroughly**.
- Which would you choose for a real station? Why?
hint~

```blocks
function rotateSensor () {
    fwdMotors.setAngleAndWait(fwdBase.rightServo, angle)
    // @highlight
    angle += 20
    if (angle >= 210) {
        angle = 0
    }
}
```

## Modify Step 2

Right now, the scan resets to 0° when it reaches **210°**. Try a few different upper limits.

How does each change affect the scan? What limit would you want for a real station?

~hint Tell me more!
- A **bigger** limit makes the scan cover a **wider** area. A **smaller** one narrows it.
- The positional servo can turn up to **270°**. To cover as much of the Hope Spot as possible, try **270**.
hint~

```blocks
function rotateSensor () {
    fwdMotors.setAngleAndWait(fwdBase.rightServo, angle)
    angle += 20
    // @highlight
    if (angle >= 270) {
        angle = 0
    }
}
```

## Modify Step 3

Now change the detection distance. In the main **conditional statement**, change **0.1** in ``||fwdSensors:sonar1 distance (m)||`` **> 0.1**.

Try a few values. Which one works best?

~hint Tell me more!
- A **bigger** number warns about ships while they're farther away.
- What's the trade-off of warning too early, or too late?
hint~

```blocks
// @hide
function rotateSensor () {
    fwdMotors.setAngleAndWait(fwdBase.rightServo, angle)
    angle += 20
    if (angle >= 270) {
        angle = 0
    }
}
basic.forever(function () {
    if (stationOn == true) {
        // @highlight
        if (fwdSensors.sonar1.distance() > 0.3) {
            fwdLights.ledRing1.setAllPixelsColor(0x000000)
            rotateSensor()
        } else {
            fwdLights.ledRing1.setAllPixelsColor(0xff0000)
        }
        basic.pause(100)
    } else {
        fwdBase.rightServo.setEnabled(false)
    }
})
```

## Challenge Time! @showdialog

You've tuned the ``||functions:rotateSensor||`` function and the detection distance.

Now let's improve the station with **more detailed warnings**.

## Challenge Step 1

Right now the LED ring is either off or red. Can you add a **caution** level?

- **Off:** safe distance
- **Yellow:** caution (getting closer)
- **Red:** danger (very close)

Try it yourself first, then go to the next step to check.

## Challenge Step 2

Click the **+** at the bottom of the main **if** block to add an **else if**. Then set up three zones:

- **Off** when the distance is more than **1 m**
- **Yellow** when it's more than **0.1 m** and up to **1 m**
- **Red** when it's **0.1 m** or less

Keep calling ``||functions:rotateSensor||`` in the off and yellow zones, so the station keeps scanning. Adjust the distances to suit your station.

~hint Tell me more!
- The yellow zone uses a **compound condition** with ``||logic:and||``: both parts must be true.
hint~

```blocks
// @hide
function rotateSensor () {
    fwdMotors.setAngleAndWait(fwdBase.rightServo, angle)
    angle += 20
    if (angle >= 270) {
        angle = 0
    }
}
basic.forever(function () {
    if (stationOn == true) {
        if (fwdSensors.sonar1.distance() > 1) {
            fwdLights.ledRing1.setAllPixelsColor(0x000000)
            rotateSensor()
        } else if (fwdSensors.sonar1.distance() > 0.1 && fwdSensors.sonar1.distance() <= 1) {
            // @highlight
            fwdLights.ledRing1.setAllPixelsColor(0xffff00)
            rotateSensor()
        } else {
            fwdLights.ledRing1.setAllPixelsColor(0xff0000)
        }
        basic.pause(100)
    } else {
        fwdBase.rightServo.setEnabled(false)
    }
})
```

## Challenge Step 3

Time to test! Download your code, then unplug your station.

Use objects as "ships" at different distances and angles. Does the LED ring turn yellow as a ship gets closer, then red when it's very close?

Adjust your distances until each zone works the way you want.

## Checkpoint: Great Work! @showdialog

Your station now has three warning levels!

**Think:** Why is it helpful to warn ships early, before they reach the danger zone?

You can stop here. Or click **Next** to go on to **Part 3: Create**.

## Part 3: Create @showdialog

Now it's your turn to invent!

**Challenge:** How could your station protect its Hope Spot even better? Add your own idea to the code.

There are no steps this time. Test your ideas, change them, and test again. Click the lightbulb if you need ideas.

## Create

Add your own idea to your station. Download and test it.

~hint Need ideas?
- **Radio alerts:** use ``||radio:Radio||`` blocks to send an alert to a second micro:bit at a "patrol base" when a ship enters the danger zone.
- **Sound alarm:** play a warning sound when a ship is in the red zone.
- **Ship counter:** count how many ships have entered the danger zone, and show the total on the micro:bit.
- **Smarter scan:** make the sensor sweep back and forth, instead of jumping back to 0°.
hint~

## Reflection @showdialog

Think about your project:

- What was one challenge? How did you overcome it?
- How could systems like this help protect Hope Spots around the world?
- What is one thing you want to learn more about?

## Finished! @showdialog

Great work! Click `|Done|` to finish the tutorial.
