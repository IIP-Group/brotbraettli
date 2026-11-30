---
geometry: margin=2cm
output: pdf_document
---

# Instructions for brotbraettli Assembly - Digital Audio P&S
instruction version 0.2

1. Solder the brotbraettli PCB.
  * Use the [`ibom.html`](../bom/ibom.html) interactive BOM to guide you through the assembly of the PCB.
  * Make sure to use pin _headers_ for J12 and J13; make sure to use pin _sockets_ for all other rectangular connectors (J3, J4, J5, J6, J7, J8, J9, J10, J14).
  * [`BOM_braettli.pdf`](../bom/BOM_braettli.pdf) also lists auxilary components which are not soldered, such as bread board or stand offs. Do **not** yet mount the bread board to the PCB.
  * Mount the metal standoffs in the mounting holes (with screws). This will give the brotbraettli a solid stand.

2. Test the PCB as described in the following. If you find a problem, fix it and ask for help if needed.
    1. Using a Digital Multi-Meter (DMM), check that there are no shorts between the supply lines (`V++` and  `V--`), as well as the supply lines of the headphone amplifier (`VDD` and `GND`). The pin headers J12 and J13 are a good place to check this.
    2. Connect the brotbraettli to power (use a 12V wall wart). The LED D2 should light up. Using a DMM, verify that the correct voltage (ca. 12V) appears at J14.
    3. Disconnect the brotbraettli from power. Connect the headphone amplifier section to power: use two 2.54mm solid jumpers to bridge J12 and J13.
    4. Use jumper wires to connect the jack socket J8 to the left headphone amplifier input
    ```
        J8:S --- J10:GND
        J8:T --- J10:L
    ```
    5. Connect headphones to the headphone amplifier. Connect an audio source (e.g., your phone or your laptop) to the jack socket J8 using a 6.35mm jack to 3.5mm jack cable.
    6. Connect the brotbraettli to power. Play some music and listen through the headphones; you should hear sound on your left ear. Check if the volume potentiomter (RV4) works.
    7. Repeat the process for the right headphone channel.

3. Mount the bread board in the dedicated area of the PCB.

4. Solder the included pin headers on the Daisy Seed.
  * Use a guide to get the headers aligned correctly (e.g., the proto board area of the brotbraettli PCB).

5. Use a thin permanent marker to write your name in the dedicated _owner_ field on the brotbraettli.

6. **optional:** If you want, you can apply white nail polish to the indicator grooves on the potentiometers RV1, RV2, and RV3 (tip: use a toothpick for accurate application)

7. **optional:** Mount the Daisy Seed on the bread board and connect it to power.
  * Use 0.6mm solid wire to make a reliable connection on the bread board.
   * See the images below for reference.
   * Refer to the [Daisy Seed pinout](https://daisy.nyc3.cdn.digitaloceanspaces.com/products/seed/Daisy_Seed_pinout-25.pdf) if needed.

![](brotbraettli_power1.JPG) ![](brotbraettli_power2.JPG)