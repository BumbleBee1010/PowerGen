# PowerGen
A portable(-ish) power generator. That is made using a NEMA 23, a gear ratio and power is made by turning a hand crank. PowerGen is my idea of a off grid small power generator, at roughly 130mm×90mm×110mm (l×w×h), plus about 30mm for height of the knob. It is a prototype on a budget.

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

# All wiring
The PCB is just as a main hub for all the components to connect to. Below is a rough diagram of how the rest of the components will be connected. The lines connect components, the colours represent red - pos+, black - neg-, 4 wires out of stepper are the actual colours of the wires. Colouring is used where possible, and when wires overlap, one crosses the other using a triangle shape. Below shows how each components connects to the pcb via screw terminals and the batteries are arranged in a 3s2p config. The text in the bottom left was just a reference so I knew which wires to connect where for the step down convertor. In the top left are the batteries and BMS, bottom left are the usb c ports and switches for them, centre bottom is the custom PCB, top right is the stepper motor and in the bottom right is the buck step down convertor.

<img width="1260" height="714" alt="Screenshot 2026-12-16 212618" src="https://github.com/user-attachments/assets/0954f522-699a-4e4b-a7e4-816be9f336b7" />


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

## BOM
I did all the prices and it is  over the $100 budget, I am not going to dent that. To be fair, I am ordering from 3 sites, JLC3DP & PCB, AliExpress, StepperOnline and NKON. And the JLC order is about $40, the rest are closer to $25. The reason I feel I have to go over budget is to make the best of this project.


| Item | Qty | Supplier | Cost/item | Total Cost | Link |
| :--- | :---: | :--- | :---: | :---: | :--- |
| Nema 23 stepper 76mm | 1 | StepperOnline | $20.66 | $20.66 | [StepperOnline](https://www.stepperonline.co.uk/e-series-nema-23-bipolar-1-8deg-1-85nm-261-98oz-in-2-8a-57x57x76mm-4-wires-23he30-2804s.html) |
| 18650s (3000mAh, 6A) | 1 | NKON | $12.81 | $12.81 | [NKON](https://www.nkon.nl/en/lishen-inr18650-30e-3000mah-6a.html) |
| KF301 Screw terminal | 1 | AliExpress | $2.18 | $2.18 | [AliExpress](https://www.aliexpress.com/item/1005008580990368.html?spm=a2g0o.productlist.main.23.2c6e379clrnece&algo_pvid=b814ce5a-8785-4608-b043-c27275aad1c8&algo_exp_id=b814ce5a-8785-4608-b043-c27275aad1c8-22&pdp_ext_f=%7B%22order%22%3A%22192%22%2C%22eval%22%3A%221%22%2C%22fromPage%22%3A%22search%22%7D&pdp_npi=6%40dis%21USD%211.24%211.22%21%21%211.24%211.22%21%400b88489417940636574112808e0d0f%2112000045822714140%21sea%21GB%210%21ABX%211%210%21n_tag%3A-29910%3Bd%3A4b612a34%3Bm03_new_user%3A-29895&curPageLogUid=nCARVI84xcH6&utparam-url=scene%3Asearch%7Cquery_from%3A%7Cx_object_id%3A1005008580990368%7C_p_origin_prod%3A) |
| SR560 Schottky Diode | 1 | AliExpress | $2.20 | $2.20 | [AliExpress](https://www.aliexpress.com/item/4000208639579.html?spm=a2g0o.productlist.main.2.530c7f8fMYUE2m&algo_pvid=0552b086-7788-4d64-bcb9-c78f43057639&algo_exp_id=0552b086-7788-4d64-bcb9-c78f43057639-1&pdp_ext_f=%7B%22order%22%3A%221004%22%2C%22spu_best_type%22%3A%22price%22%2C%22eval%22%3A%221%22%2C%22fromPage%22%3A%22search%22%7D&pdp_npi=6%40dis%21USD%211.41%211.35%21%21%219.36%218.96%21%400b88ab6717939951475028200e0f5a%2110000000801279503%21sea%21GB%210%21ABX%211%210%21n_tag%3A-29910%3Bd%3A4b612a34%3Bm03_new_user%3A-29895%3BpisId%3A5000000218644952&curPageLogUid=KZdQzmtmbVty&utparam-url=scene%3Asearch%7Cquery_from%3A%7Cx_object_id%3A4000208639579%7C_p_origin_prod%3A) |
| 4700µF 63V Capacitor | 1 | AliExpress | $2.94 | $2.94 | [AliExpress](https://www.aliexpress.com/item/1005007126687566.html?spm=a2g0o.productlist.main.9.5720706dKpHRmz&algo_pvid=aae43777-4e6e-4f8f-b38a-6a0da5248740&algo_exp_id=aae43777-4e6e-4f8f-b38a-6a0da5248740-38&pdp_ext_f=%7B%22order%22%3A%22259%22%2C%22eval%22%3A%221%22%2C%22fromPage%22%3A%22search%22%7D&pdp_npi=6%40dis%21USD%211.40%211.22%21%21%219.30%218.12%21%400b88abba17939954463606976e0fff%2112000039491161034%21sea%21GB%210%21ABX%211%210%21n_tag%3A-29910%3Bd%3A4b612a34%3Bm03_new_user%3A-29895%3BpisId%3A5000000220905999&curPageLogUid=vWh53siqYBF6&utparam-url=scene%3Asearch%7Cquery_from%3A%7Cx_object_id%3A1005007126687566%7C_p_origin_prod%3A) |
| 10A Fuse and Holder | 1 | AliExpress | $1.24 | $1.24 | [AliExpress](https://www.aliexpress.com/item/1005006124536260.html?spm=a2g0o.productlist.main.7.520a4cb0uJG0WU&algo_pvid=53a23f4b-f33d-4dd1-a980-4555f8d59ef7&algo_exp_id=53a23f4b-f33d-4dd1-a980-4555f8d59ef7-6&pdp_ext_f=%7B%22order%22%3A%22548%22%2C%22eval%22%3A%221%22%2C%22fromPage%22%3A%22search%22%7D&pdp_npi=6%40dis%21USD%210.97%210.89%21%21%210.97%210.89%21%4021613be817939970834293825e0d47%2112000035863386421%21sea%21GB%210%21ABX%211%210%21n_tag%3A-29910%3Bd%3A4b612a34%3Bm03_new_user%3A-29895%3BpisId%3A5000000220905999&curPageLogUid=WMF4yeiIpJ0t&utparam-url=scene%3Asearch%7Cquery_from%3A%7Cx_object_id%3A1005006124536260%7C_p_origin_prod%3A) |
| XL4016 buck convertor | 1 | AliExpress | $4.12 | $4.12 | [AliExpress](https://www.aliexpress.com/item/1005009522430286.html?spm=a2g0o.productlist.main.4.5d0d35fbnxGTmq&aem_p4p_detail=20261107063459883892850311850005065944&algo_pvid=1c50dd1a-a625-4a79-83df-57b3fc35432e&algo_exp_id=1c50dd1a-a625-4a79-83df-57b3fc35432e-3&pdp_ext_f=%7B%22order%22%3A%22941%22%2C%22spu_best_type%22%3A%22price%22%2C%22eval%22%3A%221%22%2C%22fromPage%22%3A%22search%22%7D&pdp_npi=6%40dis%21USD%213.67%211.35%21%21%213.67%211.35%21%40210382de17940620989882350e0df6%2112000049358128494%21sea%21GB%210%21ABX%211%210%21n_tag%3A-29910%3Bd%3A4b612a34%3Bm03_new_user%3A-29895%3BpisId%3A5000000218634816&curPageLogUid=dfahT3j4xlzW&utparam-url=scene%3Asearch%7Cquery_from%3A%7Cx_object_id%3A1005009522430286%7C_p_origin_prod%3A&search_p4p_id=20261107063459883892850311850005065944_1) |
| USB C dual charger outputs | 2 | AliExpress | $1.25 | $2.50 | [AliExpress](https://www.aliexpress.com/item/1005007300706712.html?spm=a2g0o.productlist.main.3.2e8221c9FDWpCS&algo_pvid=dbc00394-a732-4b73-996a-07dbfc1dc163&algo_exp_id=dbc00394-a732-4b73-996a-07dbfc1dc163-2&pdp_ext_f=%7B%22order%22%3A%2229%22%2C%22spu_best_type%22%3A%22price%22%2C%22eval%22%3A%221%22%2C%22fromPage%22%3A%22search%22%7D&pdp_npi=6%40dis%21USD%211.26%211.10%21%21%218.35%217.29%21%400b88ad2b17940653589147522e0d3b%2112000040118711934%21sea%21GB%210%21ABX%211%210%21n_tag%3A-29910%3Bd%3A4b612a34%3Bm03_new_user%3A-29895%3BpisId%3A5000000220905999&curPageLogUid=yBAYnGsXpxPi&utparam-url=scene%3Asearch%7Cquery_from%3A%7Cx_object_id%3A1005007300706712%7C_p_origin_prod%3A) |
| Switches (2 pin) | 1 | AliExpress | $1.49 | $1.49 | [AliExpress](https://www.aliexpress.com/item/4001365460466.html?spm=a2g0o.productlist.main.1.5c5169c4jMk78R&algo_pvid=8df4273c-014d-4ee4-82fc-77944c337c8c&algo_exp_id=8df4273c-014d-4ee4-82fc-77944c337c8c-0&pdp_ext_f=%7B%22order%22%3A%22246%22%2C%22eval%22%3A%221%22%2C%22fromPage%22%3A%22search%22%7D&pdp_npi=6%40dis%21USD%214.92%211.35%21%21%214.92%211.35%21%402103842a17940675113824347e116c%2110000015808617695%21sea%21GB%210%21ABX%211%210%21n_tag%3A-29910%3Bd%3A4b612a34%3Bm03_new_user%3A-29895%3BpisId%3A5000000218634821&curPageLogUid=wbdxnN6zWWvf&utparam-url=scene%3Asearch%7Cquery_from%3A%7Cx_object_id%3A4001365460466%7C_p_origin_prod%3A) |
| 3S 40a balanced BMS | 1 | AliExpress | $1.75 | $1.75 | [AliExpress](https://www.aliexpress.com/item/1005006823428482.html?spm=a2g0o.productlist.main.16.14c85634RAelHl&algo_pvid=dd8aac87-5c76-4c94-9f99-1dad3c7090e1&aem_p4p_detail=20261107081314341503674237560004559358&algo_exp_id=dd8aac87-5c76-4c94-9f99-1dad3c7090e1-15&pdp_ext_f=%7B%22order%22%3A%22431%22%2C%22eval%22%3A%221%22%2C%22fromPage%22%3A%22search%22%7D&pdp_npi=6%40dis%21USD%211.97%211.35%21%21%2113.04%218.93%21%400b15832917940679943576362e0cd1%2112000038418508726%21sea%21GB%210%21ABX%211%210%21n_tag%3A-29910%3Bd%3A4b612a34%3Bm03_new_user%3A-29895%3BpisId%3A5000000218644952&curPageLogUid=8r3HgzhKqDu4&utparam-url=scene%3Asearch%7Cquery_from%3A%7Cx_object_id%3A1005006823428482%7C_p_origin_prod%3A&search_p4p_id=20261107081314341503674237560004559358_5) |
| 608zz Bearings | 1 | AliExpress | $2.94 | $2.94 | [AliExpress](https://www.aliexpress.com/item/1005005321486587.html) |
| nickel strips 8*0.15mm | 1 | AliExpress | $3.00 | $3.00 | [AliExpress](https://www.aliexpress.com/item/1005005461283352.html) |
| JLC3DP parts | 1 | JLC3DP | $20.28 | $20.28 | [JLC3DP](https://cart.jlcpcb.com/) |
| JLCPCB custom PCB | 1 | JLCPCB | $4.00 | $4.00 | [JLCPCB](https://cart.jlcpcb.com/quote?quoteTab=standardPcb) |
| 18 AWG Wire | 1 | AliExpress | $2.05 | $2.05 | [AliExpress](https://www.aliexpress.com/item/1005010746022201.html) |
| Estimated total shipping | 1 | — | — | $36.39 | — |
| Estimated total | — | — | — | $120.55 | — |

### Note
You can find the printable and editable fusion files in the CAD folder along with the entire project in a .f3d file and both project iterations in .f3d file. For a more in depth step by step of my design process please see the journal.md un the files. This project is for Hack Club Half Life as of Dec 2026.
