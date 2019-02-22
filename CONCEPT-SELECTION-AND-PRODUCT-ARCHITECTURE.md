# 1. Weights assigned to prioritized objectives

Objectives|     Weightage
-|-
Build a castle neatly|     9
Stability|     8
Pick the material properly|     6
User friendly|     5
Aesthetics|     3

# 2. Pugh Chart

Objective|     Weightage|     Design 1|     Design 2|     Design 3|     Design 4
-|-|-|-|-|-
Build a castle neatly|     9|     Datum|     -|     -|     +
Stability|     8|     Datum|     --|     +|     ++
Pick the material properly|     6|     Datum|     +|     -|     +
User friendly|     5|     Datum|     +|     +|     +
Aesthetics|     3|     Datum|     -|     -|     -
+Score|      |      |     11|     13|     36
-Score|      |      |     28|     18|     3
Total|      |     0|     -17|     -5|     33

# 3.Justification
# DESIGN IDEA 2
![3](https://user-images.githubusercontent.com/47136574/53000780-23407b80-344f-11e9-9224-2cc4abbcb1be.jpg)

|Design Idea No.|Objective|Score given|Justification|
|---------------|---------|-----------|-------------|
|02             |Build a castle neatly|-|Creating the app to control the movements may become bit complex. Whereas by using joystick we can build the castle neatly |
|               |Stability|--|Using track system for the movement of the bot may decrease the stability.|
|               |Pick the material properly|+|As we have used robotic hand while picking the objects we need to have control over the fingers kind as well. But mechanical picker has advantage over that.|
|               |User friendly|+|As we can control all the movements through smart gadgets it is more user-friendly.|
|               |Aesthetics|-|Robotic arm involves joystick it makes bot aesthetic.|
# DESIGN IDEA 3
![scanner_20190219_135834](https://user-images.githubusercontent.com/47136574/53000725-0441e980-344f-11e9-99d7-ec5d58832938.jpg)

|Design Idea No.|Objective|Score given|Justification|
|---------------|---------|-----------|-------------|
|03|Build a castle neatly|-|As we have used metallic stick it can’t keep the objects one above the other exactly even though it picks the object neatly. |
||Stability|+|As it has platform kind above the motors, all the components are placed perfectly. So this model is comparatively more stable. |
||Pick the material properly|-|Robotic hand can build castle with more accuracy. Whereas in design 3, while carrying the objects rubberized metallic stick can lose the grip.|
||User friendly|+|Design 1 has robotic hand, And robotic hand involves more complexity than the rubberized metallic stick. So it is user friendly.|
||Aesthetics|-|This particular design has many electronic components. And those have to be kept above the motors. But in design 1 it has joystick which makes the bot to look cool.|
# DESIGN IDEA 4
![scanner_20190219_134153](https://user-images.githubusercontent.com/47136574/53000689-ef655600-344e-11e9-933e-663a4bfc9fee.jpg)

|Design Idea No.|Objective|Score given|Justification|
|---------------|---------|-----------|-------------|
|04             |Build a castle neatly|+|This design has robotic arm which picks the objects perfectly and keeps at the required position.|
|               |Stability|++|In this model simply a stand and a robotic arm makes the work done. So than datum it is more stable.|
|               |Pick the material properly|+|As robotic arm involves gear mechanism, it picks the material properly.|
|               |User friendly|+|this particular  design has robotic arm which is more user friendly while compared to robotic hand i.e. design1.|
|               |Aesthetics|-|Design 1 involves joystick and robotic arm it makes bot aesthetic. |


# 4. SELECTED DESIGN 
According to Pugh Chart,selected design is design number 4 
![scanner_20190219_134153](https://user-images.githubusercontent.com/47136574/53000689-ef655600-344e-11e9-933e-663a4bfc9fee.jpg)

# FUNCTIONS AND SUB FUNCTIONS : 

![main 3](https://user-images.githubusercontent.com/47136173/53227058-203dc900-36a3-11e9-9687-b078902fbcf6.PNG)

## CLUSTERING OF FUNCTIONS AND SUB FUNCTIONS

![4 main](https://user-images.githubusercontent.com/47136173/53235255-656bf600-36b7-11e9-990f-d1eebc8ad754.PNG)

# 6. SUB SYSTEMS LIST : 

*  Controlling unit
* Locomotary Unit 
* Structural Unit
* Castle assembling unit

# 7.  Functional tree v/s Component hierarchy

Sl.No.|Functional tree|Component hierarchy    
-|-|-
1.|Command acceptance:|
-|Communicate with the controller|Mobile app/Joystick 
-|Responding to the commands|Arduino   
-|Accepting the commands|Arduino
2.|     Motion of the bot:|
-|     Move back and forth to check for cubes|     D.C motor
-|     Set the target|     Arduino
-|     Rotate left and right|     Actuator
3.|     Pick the blocks:|
-|     Sense the block|     IR sensor
-|     Pick the required block|     Picking or grabbing tool
-|     Sense cube shaped object of 10X10X10cm dimension|     Arduino
4.|     Place the blocks:|
-|     Rotate about the required angle|     Servo motor
-|     Build a beautiful castle neatly|     Picking or grabbing tool
-|     Accept the command|     Arduino
-|     Place the blocks one above the other|     Picking or grabbing tool

# 8.  INTERACTION DETAILS :

## INTERACTIONS BETWEEN THE SUBSYSTEMS

### 1) CONTROLLING UNIT

CONTROLLING UNIT|LOCOMOTORY UNIT|STRUCTURAL UNIT|ASSEMBLING  UNIT
-|-|-|-
MATERIAL|0|0|0
DATA|1|1|1
ENERGY|1|1|1
SPATIAL ARRANGEMENT|0|0|0

### JUSTIFICATION

**CONTROLLING UNIT TO LOCOMOTORY (ENERGY):** Since energy is neither created nor destroyed but can only  transformed from one form to another i.e. here from electrical energy to Mechanical energy. 

**CONTROLLING UNIT TO STRUCTURAL UNIT (ENERGY):** Since energy is neither created nor destroyed but can only  transformed from one form to another i.e. here from electrical energy to Mechanical energy.
 
**CONTROLLING UNIT TO ASSEMBLY UNIT (ENERGY):** Since energy is neither created nor destroyed but can only  transformed from one form to another i.e. here from electrical energy to Mechanical energy.
 
**CONTROLLING UNIT TO LOCOMOTORY (DATA):** Since in each of the unit passing from controlling unit there is interaction of data where the signal is being transferred 
 
**CONTROLLING UNIT TO STRUCTURAL UNIT (DATA):** Since in each of the unit passing from controlling unit there is interaction of data where the signal is being transferred  

**CONTROLLING UNIT TO ASSEMBLY UNIT (DATA):** Since in each of the unit passing from controlling unit there is interaction of data where the signal is being transferred  



### 2) LOCOMOTARY UNIT

LOCOMOTARY UNIT|CONTROLLING UNIT|STRUCTURAL UNIT|ASSEMBLING UNIT
-|-|-|-
MATERIAL|0|0|0
DATA|1|0|0
ENERGY|1|1|1
SPATIAL ARRANGEMENT|0|1|1

### JUSTIFICATION

**LOCOMOTARY UNIT TO CONTROLLING UNIT (ENERGY):** Since energy is neither created nor destroyed but can only  transformed from one form to another i.e. here from electrical energy to Mechanical energy.
 
**LOCOMOTARY UNIT TO STRUCTURAL UNIT(ENERGY) :** Since energy is neither created nor destroyed but can only  transformed from one form to another i.e., here from electrical energy to Mechanical energy.
 
**LOCOMOTARY UNIT TO ASSEMBLING UNIT( ENERGY):** Since energy is neither created nor destroyed but can only  transformed from one form to another i.e. here from electrical energy to Mechanical energy.
 
**LOCOMOTARY UNIT TO STRUCTURAL UNIT(SPATIAL ARRANGEMENT):** Spatial arrangement involves nothing but the degrees of freedom and the linking which is present between the Locomotary , structural  and  Assembly unit.

**LOCOMOTARY UNIT TO ASSEMBLING UNIT( SPATIAL ARRANGEMENT):** Spatial arrangement involves nothing but the degrees of freedom and the linking which is present between the Locomotary , structural  and  Assembly unit.

**LOCOMOTARY UNIT TO CONTROLLING UNIT(DATA):** Since in each of the unit passing from controlling unit there is interaction of data where the signal is being transferred  

### 3) STRUCTURAL UNIT

STRUCTURAL UNIT|CONTROLLING UNIT|LOCOMOTARY UNIT|ASSEMBLING UNIT
-|-|-|-
MATERIAL|0|0|1
DATA|1|1|0
ENERGY|1|1|1
SPATIAL ARRANGEMENT|0|1|1

### JUSTIFICATION

**STRUCTURAL UNIT TO CONTROLLING UNIT (ENERGY):** Since energy is neither created nor destroyed but can only  transformed from one form to another i.e. here from electrical energy to Mechanical energy. 

**STRUCTURAL UNIT TO LOCOMOTARY UNIT (ENERGY):** Since energy is neither created nor destroyed but can only  transformed from one form to another i.e. here from electrical energy to Mechanical energy. 

**STRUCTURAL UNIT TO ASSEMBLING UNIT (ENERGY):** Since energy is neither created nor destroyed but can only  transformed from one form to another i.e. here from electrical energy to Mechanical energy. 

**STRUCTURAL UNIT TO LOCOMOTORY UNIT (DATA) :** Since in each of the unit passing from controlling unit there is interaction of data where the signal is being transferred   

**STRUCTURAL UNIT TO LOCOMOTORY UNIT (SPATIAL ARRANGEMENT) :** Spatial arrangement involves nothing but the degrees of freedom and the linking which is present between the Locomotary , structural  and  Assembly unit.

**STRUCTURAL UNIT  TO ASSEMBLY UNIT (DATA):** Since in each of the unit passing from controlling unit there is interaction of data where the signal is being transferred
  
**STRUCTURAL UNIT TO LOCOMOTORY UNIT (SPATIAL ARRANGEMENT):** Spatial arrangement involves nothing but the degrees of freedom and the linking which is present between the Locomotary , structural  and  Assembly unit.

###  4) CASTLE ASSEMBLING UNIT

ASSEMBLING UNIT|CONTROLLING UNIT|STRUCTURAL UNIT|LOCOMOTARY UNIT
-|-|-|-
MATERIAL|0|1|0
DATA|1|0|0
ENERGY|1|1|1
SPATIAL ARRANGEMENT|0|1|1

### JUSTIFICATION

**ASSEMBLING UNIT CONTROLLING UNIT (ENERGY):** Since energy is neither created nor destroyed but can only  transformed from one form to another i.e. here from electrical energy to Mechanical energy. 

**ASSEMBLING UNIT STRUCTURAL UNIT (ENERGY):** Since energy is neither created nor destroyed but can only  transformed from one form to another i.e. here from electrical energy to Mechanical energy. 

**ASSEMBLING UNIT LOCOMOTORY UNIT (ENERGY):** Since energy is neither created nor destroyed but can only  transformed from one form to another i.e. here from electrical energy to Mechanical energy. 

**ASSEMBLING UNIT TO CONTROLLING UNIT (DATA) :** Since in each of the unit passing from controlling unit there is interaction of data where the signal is being transferred  

**ASSEMBLNG UNIT TO STRUCTURAL UNIT (MATERIAL) :** Since the block are transferred from the structural unit to the assembling unit
  
**ASSEMBLING UNIT TO STRUCTURAL UNIT (SPATIAL ARRANGEMENT) :** Spatial arrangement involves nothing but the degrees of freedom and the linking which is present between the Locomotary , structural  and  Assembly unit. 

**ASSEMBLING UNIT TO LOCOMOTARY UNIT (SPATIAL ARRANGEMENT) :** Spatial arrangement involves nothing but the degrees of freedom and the linking which is present between the Locomotary , structural  and  Assembly unit.

