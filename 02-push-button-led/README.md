# Project 2: LED with Push Button

An LED that lights only while a push button is held down. This adds a switch to the circuit from Project 1.

![Push button LED circuit](project2-photo.jpeg.PNG)

## Components
- 1 red LED (5 mm)
- 1 resistor, 1 kΩ
- 1 push button (tactile switch)
- Breadboard and jumper wires
- 9 V battery

## Connections
| From | To |
|---|---|
| Battery positive (+) | One side of the push button |
| Other side of the push button | One end of the resistor |
| Other end of the resistor | LED long leg (anode) |
| LED short leg (cathode) | Battery negative (-) |

## How it works
The push button is a **momentary** switch. While it is released, the circuit is open and no current flows. While it is pressed, the circuit is closed and the LED lights. When the button is released, the LED turns off.

## Calculation
Assuming a forward voltage of about 2 V:

I = (9 V - 2 V) / 1000 Ω = 7 mA

## Result
The LED lights while the button is held and turns off when it is released.

## What I learned
- How a switch opens and closes a circuit
- The difference between a momentary button and a latching switch
- Why a button's diagonal legs matter when placing it on a breadboard

## Next step
Project 3 will use an Arduino to make the button toggle the LED: one press turns it on, and the next press turns it off.
