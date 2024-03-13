# Cpntrols scenarios for Charleston 2024
This document does not list HOW or WHAT controls we need, but lists scenarios we need to handle one way or another

# Philosophies
There are a few philosophies we've reached that guide implementations
1. If a function will change how the robot BASE behaves, it belongs as a driver control
2. If a function will SCORE, its generally the operator's call
3. Automate as much as possible, but
4. Things will go wrong, and we should be prepared

# Scenarios
This is a list of control scenarios that we need to address. Most of these come from Anders 2024, but some come from prior match experience

* **Shaking a loose note**-- even if the robot thinks it doesnt have a note. The movements needed here are spinning and raising/lower thing arm

* **Ejecting a note**-- even if its partially between sensors in the shooter. The proposed functionality was to run the shooter, transfer, and intake all in the reverse direction

* **Prevent incomplete intake** The operator is in control of when the intake runs. BUT, the operator should not be in a position such that a decision to stop intaking when a note has already started gets stuck in an intermediate state. Once a note is on its way in, the process has to finish. This happened at least one in a match.

* **Shooting from known good spots**, even when vision is not available. It should be easy to override vision in these cases. Examples: touching speaker, amp, touching podium

* **Shooting speed AND angles change at each preset**.  We learned that speeds need to be different at each spot.

* **Adjusting shooting angles and speeds** other than presets.  This was very important in 2023, when the pre-programmed angles didnt work for one reason or another. Also important to take shots from other places on field when game play dictates.

* **Spare Operator Panel buttons**. At anderson we found we wanted buttons, but didnt have a way to add them

* **Yaw lock when operator is not twisting, and when not aligning**.  This was raised in practice before Anderson, but is not implemented.  The hold yaw filter is something we've usually had in prior years

* **Driver activated aligning to note and target** The driver always knows things the robot doesnt.  It should always be possible for the driver to turn off auto-anything

* **Resetting climb should be easier** There were cases where doing it was difficult

