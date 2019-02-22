## 1. Weights assigned to prioritized objectives

Objectives|     Weightage
-|-
Build a castle neatly|     9
Stability|     8
Pick the material properly|     6
User friendly|     5
Aesthetics|     3

## 2. Pugh Chart

Objective|     Weightage|     Design 1|     Design 2|     Design 3|     Design 4
-|-|-|-|-|-
Build a castle neatly|     9|     Datum|     -|     -|     +
Stability|     8|     Datum|     --|     +|     ++
Pick the material properly|     6|     Datum|     +|     -|     +
User friendly|     5|     Datum|     -|     +|     -
Aesthetics|     3|     Datum|     -|     -|     +
+Score|      |      |     6|     13|     34
-Score|      |      |     33|     18|     5
Total|      |     0|     -27|     -5|     29

## 5. CLUSTERING OF FUNCTIONS AND SUB FUNCTIONS : 

![main](https://user-images.githubusercontent.com/47136173/53226566-7578db00-36a1-11e9-81e8-3125d7d99bed.PNG)

## 6. SUB SYSTEMS LIST : 

*  Controlling unit
* Locomotary Unit 
* Structural Unit
* Castle assembling unit

## 7.  Functional tree v/s Component hierarchy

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

## 8.  INTERACTION DETAILS :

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

###JUSTIFICATION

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

