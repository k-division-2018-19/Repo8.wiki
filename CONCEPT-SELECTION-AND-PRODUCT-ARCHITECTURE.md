## Functional tree v/s Component hierarchy

Sl.No.|     Functional tree|     Component hierarchy    
-|-|-
1.|     Command acceptance:|     
  *|     Communicate with the controller|     Mobile app/Joystick 
  *|     Responding to the commands|     Arduino   
  *|     Accepting the commands|     Arduino
2.|     Motion of the bot:|
  *|     Move back and forth to check for cubes|     D.C motor
  *|     Set the target|     Arduino
  *|     Rotate left and right|     Actuator
3.|     Pick the blocks:|
  *|     Sense the block|     IR sensor
  *|     Pick the required block|     Picking or grabbing tool
  *|     Sense cube shaped object of 10X10X10cm dimension|     Arduino
4.|     Place the blocks:|
  *|     Rotate about the required angle|     Servo motor
  *|     Build a beautiful castle neatly|     Picking or grabbing tool
  *|     Accept the command|     Arduino
  *|     Place the blocks one above the other|     Picking or grabbing tool