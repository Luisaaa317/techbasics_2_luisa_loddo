# topics
- stepper motors
- move functions + new
- touch sensor


# learnings
- stepper motor needs a driver
  - allows for very precise control of position
  - needs an external power source = proper way
  - high torgue = high power
- cheapstepper is a library for beginners, accelstepper is for more advanced things
- stepsPerRevolution is 4096 by default, some kits need 1024 stepsPerRevolution
- move() vs moveto() vs moveDegrees()
  - move 
  - moveto defines destination
  - moveDegrees is degree-specific
- use "new" in front of function to control another component while still controling stepper motor
  - e.g. newMove()
- touch sensor works similar to a button
- VCC is for power --> connect that to 5v

# struggles
- my battery was weak



