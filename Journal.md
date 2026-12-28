# Dual-Claw Servo Gripper

A small gripper with two claws that open and close together using only one servo motor. An SG90 micro servo turns the first claw, and a pair of 14-tooth gears makes the second claw turn the opposite way, so the two claws close on an object like tongs. I designed it in Onshape, and all the parts are made to be 3D printed.

**Onshape:** https://cad.onshape.com/documents/2dcc66914793121e444a615e/w/9211ecd6236145960f2da6f8/e/026d1836b604bc0402451308

# 25 November, 2026

I wanted to build a claw that could grab small things, using a tiny servo motor. I had an **SG90 micro servo**, so I decided to design the whole claw around it. <br>
But before starting, I had a lot of questions in my head.

So then I started **brainstorming**.
- How would I hold the servo motor in place?
- How could one servo move two claws at the same time?
- How big should everything be so that it actually fits?

## Making the motor mount

I created a new document in Onshape called **Servo Claw**. The first thing I did was import a CAD model of the SG90 servo, so that I could design the mount around the real motor instead of guessing its size. <br>
Then I sketched the mount on the Top plane. The servo sits in a rectangular pocket, which I made **12.5 mm** wide. I extruded it into a block and added a round post with a pin on top. The second claw would sit on this pin and turn around it. I also added two fillets to smooth the edges.

<img width="500" alt="Mount on 25 November" src="images/01-mount-nov25.jpg" />

After that, I made **Assembly 1** and put the mount and the servo into it. I fixed the mount in place and tried a Fastened mate to put the servo into the pocket, but I removed it for now.

<img width="750" alt="Mount and servo in Assembly 1" src="images/02-mount-and-servo-nov25.jpg" />

**Timelapse:**
* https://lapse.hackclub.com/timelapse/T8WFb0kfVFDD

# 3 December, 2026

## Fitting the servo into the mount

When I tried to put the servo into the mount, it didn't fit. The pocket was too narrow! <br>
So I went back to Sketch 1 and changed the pocket width from **12.5 mm to 12.86 mm**. After that, the servo dropped right in, and I used a **Fastened mate** to fix it in place. I also renamed the part studio to **Servo Mount**.

<img width="500" alt="Servo fastened in the mount" src="images/03-servo-in-mount-dec3.jpg" />

## Starting the claw

Now the big question was: how do I make two claws move with only one motor? <br>
I thought, "What if the claw on the servo has a gear, and it turns a second gear on the pin?" That way, when one claw moves, the other one moves the opposite way, and they close together like tongs.

To get ideas, I imported two models into my document: a claw with a servo horn, and an MG90S servo. Then I made a new Part Studio for my own claw. I used Onshape's **Spur Gear** feature to make a gear with **25 teeth**, and then sketched and extruded an arm coming out of it.

<img width="600" alt="First claw with a 25-tooth gear" src="images/04-first-claw-25-teeth-dec3.jpg" />

**Timelapse:**
* https://lapse.hackclub.com/timelapse/cIHIcx8u957c

# 13 December, 2026

This was my longest day on the project.

## Cleaning up

First I deleted the two reference models I had imported, since I didn't need them anymore. I renamed my claw's Part Studio to **Servo motor Claw**.

## Finding the center of the servo shaft

I wanted to put a mate connector on the center of the servo's shaft, but the servo model is a mesh, so Onshape didn't show any points on it. <br>
To get around this, I made a **plane** on the servo model, sketched on it, and used that to find the exact center of the shaft. Then I could put a mate connector there.

## Measuring the distance between the shaft and the pin

The two gears have to touch each other, so their size depends on how far apart the servo shaft and the pin are. I used the **Measure** tool between the shaft and the pin:

* Minimum distance: 10.920 mm
* Maximum distance: 15.840 mm

The center distance is halfway between these two: (10.920 + 15.840) ÷ 2 = **13.38 mm**.

## Calculating the gears

My 25-tooth gear was way too big for this distance, so I first changed it to **16 teeth**, with a **Ø4.92 mm** hole to fit the pin.

<img width="600" alt="Claw with a 16-tooth gear" src="images/05-claw-16-teeth-dec13.jpg" />

Then I worked out the exact size the gears needed to be. Both gears are the same size, so the distance between their centers is equal to one gear's pitch diameter.

* Pitch diameter = module × number of teeth
* I took 0.15 mm off 13.38 as a little play, so the teeth don't jam when printed: 13.38 − 0.15 = **13.23 mm**
* With **14 teeth**: module = 13.23 ÷ 14 = **0.945**
* Outer diameter = module × (teeth + 2) = 0.945 × 16 = **15.12 mm**
* Root diameter = module × (teeth − 2.5) = 0.945 × 11.5 = **10.87 mm**

I picked 14 teeth because two equal gears with fewer than about 13 teeth can get stuck on each other, and more teeth would make each tooth smaller and weaker when printed.

## Making the gears turn together

I put two claws into the assembly, one on the servo shaft and one on the pin, and gave each one a **Revolute mate**. Then I added a **Gear relation** (ratio 1) between them. It took me a few tries to get this right. I had to add the Gear relation four times before it worked! <br>
At first both gears turned the same way, so I ticked **Reverse direction**. But the teeth were still crashing into each other, because both gears had a tooth in the same spot. I fixed this by rotating the mate connectors: **11°** on one claw and **−8°** on the other. After that, the teeth fit into each other's gaps, and turning one claw turns the other.

I also tried adding a few more features to the mount (a new sketch, a plane and an extrude), but I removed them because I didn't need them. At the end, I made two more copies of the claw (**Servo motor Claw Copy 1** and **Servo motor Claw v2**) to try out changes to the arm.

<img width="600" alt="Gripper with both 14-tooth claws" src="images/06-gripper-14-teeth-dec13.jpg" />

**Timelapse:**
* https://lapse.hackclub.com/timelapse/7LR_MC0ljrku
* https://lapse.hackclub.com/timelapse/JWXLFBmjykpa

# 14 December, 2026

## Trying out drawings and checking the gears

I tried making an engineering **drawing** of the gripper, and I also tried an app called **Cadasio** inside Onshape. I deleted both of them later. <br>
In the evening, I went back to the gears and tested **14, 15 and 16 teeth** again, and adjusted the revolute mates and the gear relation. In the end, I kept **14 teeth**, since that was what my calculation said.

# 19 December, 2026

## Rounding the claw

I added a **fillet** to the claw and tried a few different sizes for it, so that the hook at the end of the arm is smooth instead of sharp.

<img width="650" alt="Claw with the fillet" src="images/07-claw-fillet-dec19.jpg" />

# 26 December, 2026

## Checking the size of the claw

I opened the arm's sketch and extrude again to see if I should make the arm longer, but I kept the design the same for now. This is what the gripper looks like right now.

<img width="650" alt="Gripper on 26 December" src="images/09-gripper-final-dec26.jpg" />
<img width="400" alt="Gripper from the top" src="images/08-gripper-top-view-dec26.jpg" />

# 28 December, 2026

## Fixing the design before printing

The gripper worked in Onshape, but Onshape lets parts pass through each other, so I wanted to know if it would still work once it was printed. I used Claude (an AI assistant) to check my parts, and it found some problems I hadn't noticed. It also made the corrected parts, which were imported into my document as new tabs. My original parts are still there, and I saved a version before anything was changed.

These were the problems and the fixes:

* **The claw would not turn.** The hole and the pin were both Ø4.92 mm, so there was no gap at all. The hole is now **Ø5.3 mm**.
* **The pin was too short.** It was 3.4 mm tall but the claw is 5 mm thick. The pin is now **6.3 mm** tall, with a small hole on top for an M2 screw and a washer, so that the claw can't come off.
* **The arms were too thin.** They were about 1.7 mm wide, and now they are about **3.2 mm**. The shape is still the same.
* **Nothing held the claw to the servo.** The servo claw now has a pocket underneath in which the servo's plastic horn fits. The horn's arm has to be cut to 6.7 mm.
* **The servo could move around.** The mount now has two **Ø1.8 mm** holes for the servo's screws, and the top part of the cable slot is filled so that both sides of the servo have something to rest on.

<img width="500" alt="Fixed servo mount" src="images/10-fixed-mount-dec28.jpg" />
<img width="600" alt="Servo claw from below, with the pocket for the servo horn" src="images/11-servo-claw-horn-pocket-dec28.jpg" />

The post on the mount is also 2.5 mm taller, so that both gears are at the same height. The teeth on the servo claw are turned by half a tooth, so the claws now close evenly in the middle.

All the fixed parts are in a new assembly called **Assembly 2 (fixed)**, with a Revolute mate on each claw and a Gear relation, just like before. When one claw turns 19°, the other one turns 19° the opposite way, and they almost touch.

<img width="550" alt="Fixed gripper in Assembly 2" src="images/12-fixed-gripper-dec28.jpg" />
<img width="650" alt="Fixed gripper with the claws closed" src="images/13-fixed-gripper-closed-dec28.jpg" />

# What's next?

* 3D print the mount, the two claws and the washer, and check if everything fits.
* Measure my real servo and its horn, since every SG90 is slightly different.
* Connect the servo to a controller and write the code to open and close the claw.
* Stick some rubber on the claws for a better grip, and test which objects it can pick up.
