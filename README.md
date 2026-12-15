# PowerGen
A portable(-ish) power generator. That is made using a NEMA 23, a gear ratio and power is made by turning a hand crank. PowerGen is my idea of a off grid small power generator, at roughly 130mm×90mm×120mm (l×w×h). It is a prototype on a budget.

## How does it work?
The user will turn the hand crank which is connected to a gear ratio which will step up the speed going into the nema 23 stepper motor to make is spin. The stepper will be connected to the buck converter through some Schottky diodes and capacitor which will then step the voltage down to charge a 3s2p battery resovoir made of 18650s. You will then be able to draw power out using 2 dual usb c ports.

## PCB changes and results
### Schematic
Originally, I was planning to add a usb c PD port and multiple usb a ports but then I realised it would push me way over budget so I decided to cut it and just use usb c, which is more common nowdays. It wasn't a big difference to change compared to the old schematic, however, I needed to remove/ repurpose some of the screw terminals.

<img width="635" height="420" alt="image" src="https://github.com/user-attachments/assets/2d7dd09d-7a91-4be6-9085-c7fcaafd0b2f" />
New schematic

<img width="635" height="420" alt="Screenshot 2026-11-08 100136" src="https://github.com/user-attachments/assets/6eb076c5-7b33-4591-b375-f40b550d4731" />
Old schematic


### Layout
I did two versions of the PCB, one a 75 by 75 mm board and another smaller one. The main reason I changed the board was because it was too large but I now also realised that I had the wrong completely oversized capacitor in the first version which could have messed thing up. On the PCB, the plan is to route the motor's AC output into a rectifier bridge made of Schottky diodes, this should cause less of a voltage drop and output smoother voltage needed to go into the buck convertor. You can see on the images of the PCB that there are quite a few screw terminals dotted around the edge (and labelled) this is how all the components will connect. You can say the PCB is a hub for all the components. I will use 18 AWG wire to wire all the components together.

<img width="475" height="400" alt="Screenshot 2026-11-12 073739" src="https://github.com/user-attachments/assets/595365eb-296a-4d28-927f-001255d30fb8" />
<img width="425" height="400" alt="Screenshot 2026-11-12 073757" src="https://github.com/user-attachments/assets/88260640-ee62-4e0a-84e1-0b500b138df8" />
New designs


<img width="400" height="400" alt="Screenshot 2026-11-08 095927" src="https://github.com/user-attachments/assets/7ceb2f9c-bb2e-499d-bb80-41cdc8fe2943" />
Old design

## CAD
### Start
I did lots of CAD, I derived the Nema 23, which I got from GrabCAD, and edited it to have a d shaft. And did my entire design revolving around that. Then I modelled the two gears, a smaller 12 tooth and larger 54 tooth for a 4.5:1 gear ratio, into fusion  using GF Gear generator, an addon I installed into Fusion. Then I designed the Handle to attach to the large 54 tooth gear, it attaches via some alignment holes and 4 M3 screws which should secure it. The parts will be able to spin smoothly through the use of 608 bearings.

### Iteration
I did 2 major iteration of my project. The first iteration was just revolved around the stepper and wasn't all to complete. However the second iteration is a full complete case with enough space for all the components to fit in too. The second has space for the batteries to sit in at the back and supports and mounting holes for the top and bottom to anchor together. Everything is filleted for a premium feel.

<img width="869" height="599" alt="image" src="https://github.com/user-attachments/assets/63b38d0c-bf48-4c09-875a-a240347fa44b" />
First Iteration

<img width="843" height="659" alt="image" src="https://github.com/user-attachments/assets/0874bf08-1757-4c4f-9956-5937d8cbaee9" />
Second Iteration

<img width="931" height="696" alt="image" src="https://github.com/user-attachments/assets/ab949065-e29a-4fcf-bfa9-64b49d020caa" />
Everything fits

### Note
You can find the printable and editable fusion files in the CAD folder along with the entire project in a .f3d file. Along with both iterations in .f3d file.


## BOM
I did all the prices and it is  over the $100 budget, I am not going to dent that. To be fair, I am ordering from 3 sites, JLC3DP & PCB, AliExpress, StepperOnline and NKON. And the JLC order is about $40, the rest are closer to $25. The reason I feel I have to go over budget is to make the best of this project.

