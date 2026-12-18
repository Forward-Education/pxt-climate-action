# Smart Warehouse Vehicles

```package
fwd-climate-action=github:Forward-Education/pxt-climate-action#v2.1.1
```

```template
// Press A to stop driving
input.onButtonPressed(Button.A, function () {
    IsDrivingEnabled = false
})
// Press B to start driving
input.onButtonPressed(Button.B, function () {
    IsDrivingEnabled = true
})
let IsDrivingEnabled = false
// Light up the path so the line follower can see the black line
fwdLights.ledRing1.setAllPixelsColor(0xffffff)
fwdMotors.setupDriving(
fwdBase.leftServo,
fwdBase.rightServo
)
basic.forever(function () {
    // Not driving: stop and show an X
    if (IsDrivingEnabled == false) {
        fwdMotors.stop()
        basic.showIcon(IconNames.No)
    }
    if (IsDrivingEnabled == true) {
        // The line is under the middle sensor: drive forward
        if (fwdSensors.line1.isLineSensorState(fwdEnums.OnOff.Off) && fwdSensors.line3.isLineSensorState(fwdEnums.OnOff.Off)) {
            basic.showArrow(ArrowNames.North)
            fwdMotors.drive(20, -20)
        } else if (fwdSensors.line1.isLineSensorState(fwdEnums.OnOff.Off) && fwdSensors.line2.isLineSensorState(fwdEnums.OnOff.On) || fwdSensors.line1.isLineSensorState(fwdEnums.OnOff.Off) && fwdSensors.line3.isLineSensorState(fwdEnums.OnOff.On)) {
            // The line is to the right: turn right a little
            basic.showLeds(`
                . . # . .
                . . . # .
                . . . . #
                . . . # .
                . . # . .
                `)
            fwdMotors.driveTimed(60, 60, 67)
            // Still not centred: turn right a little more
            if (fwdSensors.line1.isLineSensorState(fwdEnums.OnOff.On) && (fwdSensors.line2.isLineSensorState(fwdEnums.OnOff.On) && fwdSensors.line3.isLineSensorState(fwdEnums.OnOff.On))) {
                basic.showArrow(ArrowNames.East)
                fwdMotors.driveTimed(60, 60, 33)
            }
        } else if (fwdSensors.line3.isLineSensorState(fwdEnums.OnOff.Off) && fwdSensors.line2.isLineSensorState(fwdEnums.OnOff.On) || fwdSensors.line3.isLineSensorState(fwdEnums.OnOff.Off) && fwdSensors.line1.isLineSensorState(fwdEnums.OnOff.On)) {
            // The line is to the left: turn left a little
            basic.showLeds(`
                . . # . .
                . # . . .
                # . . . .
                . # . . .
                . . # . .
                `)
            fwdMotors.driveTimed(-60, -60, 67)
            // Still not centred: turn left a little more
            if (fwdSensors.line1.isLineSensorState(fwdEnums.OnOff.On) && (fwdSensors.line2.isLineSensorState(fwdEnums.OnOff.On) && fwdSensors.line3.isLineSensorState(fwdEnums.OnOff.On))) {
                basic.showArrow(ArrowNames.West)
                fwdMotors.driveTimed(-60, -60, 33)
            }
        } else {
            // All three sensors see black: end of the path, so stop
            fwdMotors.stop()
            basic.showIcon(IconNames.Square)
        }
    }
})
```

## Welcome! @showdialog

Big warehouses move thousands of products every day. Many use **automated guided vehicles (AGVs)**: robots that follow a path on the floor to carry products from place to place.

Today you will code a **smart warehouse vehicle** that follows a black line and shows which way it's turning.

Build your vehicle before you start.

<img src="https://raw.githubusercontent.com/forward-education/pxt-climate-action/main/tutorial-assets/hs-autodelivery-render.webp" alt="Smart warehouse vehicle" style="display: block; width: 60%; margin:auto;">

## Three Parts @showdialog

This tutorial has three parts:

1. **Use:** Your code is ready. Get your vehicle following a line.
2. **Modify:** Tune the speed and lighting, then teach your vehicle to stop for obstacles.
3. **Create:** Invent something new on your own.

You can stop after any part. Your work is saved.

## Get Ready @showdialog

Turn on your Breakout Board. Plug your micro:bit into your computer.

<img src="https://raw.githubusercontent.com/forward-education/pxt-climate-action/main/tutorial-assets/pluganim.webp" alt="Plug micro:bit into USB port on computer" style="display: block; width: 50%; margin:auto;">

## Pair Your micro:bit @showdialog

Click the three dots beside the `|Download|` button. Click **Connect Device**. Follow the steps to pair your micro:bit.

<img src="https://raw.githubusercontent.com/forward-education/pxt-climate-action/main/tutorial-assets/pairmicrobitGIF.webp" alt="Pair your micro:bit" style="display: block; width: 60%; margin:auto;">

## Download

Click `|Download|` to send the starter code to your micro:bit.

## Part 1: Use @showdialog

Your vehicle's code is already in the workspace. Let's find out how it works.

1. Follow the steps at the top of the screen.
2. Click **Tell me more!** for more detail.
3. Click the lightbulb for help with the code.

You'll need a course: a black line on white paper or a white floor. Electrical tape works well. Put a short black strip **across** the end of the line.

## Use Step 1

Your vehicle is an example of an [automated guided vehicle (AGV)](https://youtu.be/qahujJ-8vdk?si=2v8G7Mf5MFFAhvWM).

What should a warehouse vehicle be able to do?

~hint Tell me more!
To move products around a warehouse, the vehicle should be able to:

1. **Follow** a set path, like a black line
2. **Show** which way it's going, so people nearby know what to expect

Real warehouse vehicles can do more, but these are the basics.
hint~

## Use Step 2

Look at your vehicle. Which electronic parts can you find? How do you think they work together?

~hint Tell me more!
- Two **continuous servo motors** spin all the way around. They turn the wheels.
- The **line follower** has three sensors underneath. Each one tells if it sees **black** or **white**.
- The **LED ring** lights up the path so the line follower can see the line clearly.
- The **sonar sensor** can measure how far away things are. You'll use it later!
- These parts connect to the **Breakout Board** with cables.
- The **micro:bit** holds the code that tells each part what to do.
hint~

## Use Step 3

Let's test it! Unplug your vehicle and place it on a straight part of your line, with the line under the middle sensor.

Press **B** to start. Press **A** to stop. What happens?

~hint Tell me more!
- **B** sets ``||variables:IsDrivingEnabled||`` to **true**, so the vehicle drives.
- **A** sets it to **false**, so the vehicle stops and shows an **X**.
hint~

```blocks
input.onButtonPressed(Button.A, function () {
    IsDrivingEnabled = false
})
input.onButtonPressed(Button.B, function () {
    IsDrivingEnabled = true
})
```

## Use Step 4

How does the vehicle know when to drive straight?

Find the first **if** inside ``||basic:forever||``.

~hint Tell me more!
- The line follower has a **left** (line1), **middle** (line2) and **right** (line3) sensor.
- **On** means a sensor sees black. **Off** means it sees white.
- If the left and right sensors **both** see white, the line must be under the middle. The vehicle shows an up arrow and uses ``||fwdMotors:set left to 20 % and right to -20 %||`` to drive forward.
- The motors face opposite ways. That's why "forward" uses a positive and a negative number.
hint~

```blocks
basic.forever(function () {
    if (IsDrivingEnabled == true) {
        // @highlight
        if (fwdSensors.line1.isLineSensorState(fwdEnums.OnOff.Off) && fwdSensors.line3.isLineSensorState(fwdEnums.OnOff.Off)) {
            basic.showArrow(ArrowNames.North)
            fwdMotors.drive(20, -20)
        }
    }
})
```

## Use Step 5

Watch the micro:bit screen while your vehicle drives. Sometimes it shows a **right** or **left** arrow. What is the vehicle doing then?

~hint Tell me more!
- When the vehicle drifts, one side of the line follower sees black.
- The vehicle shows an arrow and uses ``||fwdMotors:set left to 60 % and right to 60 % for 67 ms||`` to turn a little toward the line.
- If it still isn't centred, it turns a little more.
- These are **nested conditionals**: an **if** inside another **if**. They give the vehicle a different action for each situation.
hint~

```blocks
basic.forever(function () {
    if (IsDrivingEnabled == true) {
        if (fwdSensors.line1.isLineSensorState(fwdEnums.OnOff.Off) && fwdSensors.line3.isLineSensorState(fwdEnums.OnOff.Off)) {
            basic.showArrow(ArrowNames.North)
            fwdMotors.drive(20, -20)
        } else if (fwdSensors.line1.isLineSensorState(fwdEnums.OnOff.Off) && fwdSensors.line2.isLineSensorState(fwdEnums.OnOff.On) || fwdSensors.line1.isLineSensorState(fwdEnums.OnOff.Off) && fwdSensors.line3.isLineSensorState(fwdEnums.OnOff.On)) {
            basic.showLeds(`
                . . # . .
                . . . # .
                . . . . #
                . . . # .
                . . # . .
                `)
            // @highlight
            fwdMotors.driveTimed(60, 60, 67)
        }
    }
})
```

## Use Step 6

Let the vehicle drive to the end of your line. What happens when it reaches the black strip?

~hint Tell me more!
- At the strip, **all three** sensors see black.
- None of the other conditions are true, so the code in the last **else** runs.
- The vehicle uses ``||fwdMotors:stop driving||`` and shows a square. Delivery complete!
hint~

## Use Step 7

Let's see what kinds of paths your vehicle can follow. Predict how it will do on each of these:

1. A straight line
2. A line with a 45° turn
3. A wide curve

Then test each one **3 times**. Write down how many times the vehicle made it to the end.

~hint Tell me more!
- Long, straight lines are usually easiest.
- Tight curves and sharp turns are harder, because the vehicle can drift off the line before it corrects.
- Does your vehicle get "stuck" in the same spot every time? Why do you think that is?
hint~

## Checkpoint: You Did It! @showdialog

Your vehicle follows a line and shows which way it's going!

**Think:** Why do you think warehouses use vehicles that follow a set path, instead of vehicles that drive anywhere?

You can stop here. Or click **Next** to go on to **Part 2: Modify**.

## Part 2: Modify @showdialog

Now you will tune your vehicle, then add a new safety feature.

After each change, click `|Download|` and test your vehicle on a straight line.

## Modify Step 1

Faster deliveries sound better! Change the speeds in ``||fwdMotors:set left to 20 % and right to -20 %||`` to **40** and **-40**.

Download and test on your straight line. How many times does the vehicle have to correct itself?

~hint Tell me more!
- The vehicle drives twice as fast.
- It may drift off the line more often. The micro:bit needs time to read the sensors, and at high speed the vehicle moves farther between each reading.
hint~

```blocks
basic.forever(function () {
    if (IsDrivingEnabled == true) {
        if (fwdSensors.line1.isLineSensorState(fwdEnums.OnOff.Off) && fwdSensors.line3.isLineSensorState(fwdEnums.OnOff.Off)) {
            basic.showArrow(ArrowNames.North)
            // @highlight
            fwdMotors.drive(40, -40)
        }
    }
})
```

## Modify Step 2

Faster isn't always better. How could you make your vehicle follow the line well again, while still moving quickly?

Try an idea, then test it. Count how many times the vehicle corrects itself.

~hint Tell me more!
You could:

- Try a speed between 20 and 40, like **30**.
- Add a short ``||basic:pause (ms)||`` after a turn, so the vehicle settles before it reads the sensors again.

Find the best balance between **speed** and **accuracy**.
hint~

```blocks
basic.forever(function () {
    if (IsDrivingEnabled == true) {
        if (fwdSensors.line1.isLineSensorState(fwdEnums.OnOff.Off) && fwdSensors.line3.isLineSensorState(fwdEnums.OnOff.Off)) {
            basic.showArrow(ArrowNames.North)
            // @highlight
            fwdMotors.drive(30, -30)
        }
    }
})
```

## Modify Step 3

Find ``||fwdLights:set all ledRing1 pixels to||`` in ``||basic:on start||``. Why do you think the vehicle turns on the LED ring?

~hint Tell me more!
- The line follower works by sensing the difference between black and white.
- The LED ring lights up the path, so the line follower can see the line clearly in any room.
hint~

```blocks
// @highlight
fwdLights.ledRing1.setAllPixelsColor(0xffffff)
```

## Modify Step 4

Let's run an experiment! How do you think your vehicle will do in each of these conditions?

1. LED ring **white**
2. LED ring **red**
3. LED ring **off** (black)
4. LED ring **off** and the room lights **off**

Write down your predictions.

```blocks
// @highlight
fwdLights.ledRing1.setAllPixelsColor(0xff0000)
```

## Modify Step 5

Now test your predictions. Run your vehicle **5 times** on the straight line in each condition. Record your results in a table.

Remember to click `|Download|` each time you change the LED ring.

~hint Tell me more!
You could record:

1. How long the vehicle takes to reach the end
2. How many times it corrects itself
3. How many times it makes it to the end

Which condition worked best? Was your prediction right?
hint~

## Challenge Time! @showdialog

Your vehicle has a **sonar sensor** that it isn't using yet.

In a real warehouse, people and other vehicles cross the path all the time. Let's make the vehicle **stop and wait** when something is in the way, then keep going when the path is clear.

## Challenge Step 1

Where should the sonar check go in your code?

Open ``||logic:Logic||`` and drag out an ``||logic:if then else||`` block. Open ``||fwdSensors:Sensors||`` and put ``||fwdSensors:sonar1 is over 0 m||`` in its slot.

Try it yourself first, then go to the next step to check.

~hint Tell me more!
The vehicle should only follow the line if:

- driving is turned on, **and**
- the path in front of it is clear.

So the sonar check goes **inside** the **if IsDrivingEnabled = true** block, **around** all the line-following code.
hint~

## Challenge Step 2

Put all the line-following code inside the **if** part of your new block. In the **else** part, add ``||fwdMotors:stop driving||`` and ``||basic:show icon||`` with a sad face.

Set the distance to **0.3 m** (30 cm). Download and test: put your hand or a box in front of the vehicle while it drives.

~hint Tell me more!
- The sonar measures in **metres**. 30 cm is 0.3 m.
- Use a ruler to check where your vehicle stops.
hint~

```blocks
basic.forever(function () {
    if (IsDrivingEnabled == true) {
        // @highlight
        if (fwdSensors.sonar1.isPastThreshold(0.3, fwdEnums.OverUnder.Over)) {
            if (fwdSensors.line1.isLineSensorState(fwdEnums.OnOff.Off) && fwdSensors.line3.isLineSensorState(fwdEnums.OnOff.Off)) {
                basic.showArrow(ArrowNames.North)
                fwdMotors.drive(20, -20)
            }
        } else {
            // @highlight
            fwdMotors.stop()
            // @highlight
            basic.showIcon(IconNames.Sad)
        }
    }
})
```

## Challenge Step 3

Test your vehicle on the straight line again, with and without an obstacle.

Does it still follow the line well? Does it stop at a safe distance, then keep going when you move the obstacle away?

~hint Tell me more!
- Try a few distances. Too short, and the vehicle might bump the obstacle. Too long, and it might stop for things that aren't in its way.
- Make sure the line following still works as well as before.
hint~

## Checkpoint: Great Work! @showdialog

Your warehouse vehicle now stops for obstacles and waits until the path is clear!

**Think:** Why is it important for warehouse vehicles to be safe around people?

You can stop here. Or click **Next** to go on to **Part 3: Create**.

## Part 3: Create @showdialog

Now it's your turn to invent!

**Challenge:** How could your vehicle work even better in a real warehouse? Add your own idea to the code.

There are no steps this time. Test your ideas, change them, and test again. Click the lightbulb if you need ideas.

## Create

Add your own idea to your vehicle. Download and test it.

~hint Need ideas?
- **Warning sound:** play a sound when the vehicle stops for an obstacle.
- **Slow zone:** slow down when something is getting close, and only stop when it's very close.
- **Signal lights:** change the LED ring colour to show when the vehicle is turning or stopped. Test that it can still see the line!
- **Delivery counter:** count how many times the vehicle reaches the end of the line, and show the total.
hint~

## Reflection @showdialog

Think about your project:

- How did making predictions and collecting data help you understand your code?
- What surprised you about how the vehicle followed the line?
- What else would you change to make your vehicle even better?

## Finished! @showdialog

Great work! Click `|Done|` to finish the tutorial.
