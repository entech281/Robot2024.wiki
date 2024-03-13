# Controls scenarios for Charleston 2024
This document does not list HOW or WHAT controls we need, but lists scenarios we need to handle one way or another

# Philosophies
There are a few philosophies we've reached that guide implementations
1. If a function will change how the robot BASE behaves, it belongs as a driver control
2. If a function will SCORE, its generally the operator's call
3. Automate as much as possible, but
4. Things will go wrong, and we should be prepared

# Specific Control Scenarios
This is a list of control scenarios that we need to address. Most of these come from Anders 2024, but some come from prior match experience

* **Shaking a loose note**-- even if the robot thinks it doesnt have a note. The movements needed here are spinning and raising/lower the arm

* **Ejecting a note**-- even if its partially between sensors in the shooter. The proposed functionality was to run the shooter, transfer, and intake all in the reverse direction

* **Prevent incomplete intake** The operator is in control of when the intake runs. BUT, the operator should not be in a position such that a decision to stop intaking when a note has already started gets stuck in an intermediate state. Once a note is on its way in, the process has to finish. This happened at least one in a match.

* **Shooting from known good spots**, when vision is not available, but sometimes even when it IS available.  Examples: touching speaker, amp, touching podium. We already know from other reports that vision will probably not be reliable (ironically) pointing directly at the speaker, because those tags are vibrating and such )

* **Spin up shooter earlier** The original vision was to always lower the pivot, and raise it only when time to shoot. In competition,  it was mentioned that it would be nice if it was possible to spin up the shooter earlier. This is in part because it turns out that the shooter spin-up time is actually the limiting factor on time to shoot.  I'm not sure if we have considered it, but spinning up the shooter while the arm is still down would make sense. In practice,  operators will be able to shoot more effectively if they can spin the shooter up just a bit before the shot

* **Shooting speed AND angles change at each preset**.  We learned that speeds need to be different at each spot.

* **Adjusting shooting angles and speeds** other than presets and vision.  This was very important in 2023, when the pre-programmed angles didn't work for one reason or another. We may need to shoot from places we do not anticipate. We may find that our angles are slightly off, and a nudge will allow us to score.  Nudges saved our bacon in 2023 when for various reasons, the preset arm angles didnt work.

* **Spare Operator Panel buttons**. At anderson we found we wanted buttons, but didnt have a way to add them

* **Yaw lock when operator is not twisting, and when not aligning**.  This was raised in practice before Anderson, but is not implemented.  The hold yaw filter is something we've usually had in prior years

* **Driver activated(overrrid) aligning to note and target** The driver always knows things the robot doesnt.  It should always be possible for the driver to turn off auto-anything

* **Resetting climb should be easier** There were cases where doing it was difficult (i dont know the details here)

