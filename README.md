# brotbraettli

brotbraettli is a prototyping board for audio projects.
Originally, the board was developed for the Digital Audio P&S (Projects and Seminars) course at ETH Zurich.
In this course, students assemble a brotbraettli and use it with the [Daisy Seed](https://electro-smith.com/products/daisy-seed).

Now, the board is also in frequent use for other projects and for the prototyping of new designs.
You can use it with or without the Daisy Seed.

<p align="center">
  <img src="docs/brotbraettli_top.jpg" alt="brotbraettli, top view" width="45%">
  <img src="docs/brotbraettli_front-top.jpg" alt="brotbraettli, front-top view" width="45%">
</p>

### Design philosophy

Some design decisions on this board have a teaching purpose. Thus, some solutions are not the best possible solutions from an engineering point of view.


## Assembly

For the assembly instructions, refer to [docs/assembly_instructions.md](./docs/assembly_instructions.md).

## License

This project uses the CERN Open Hardware Licence Version 2 – Permissive (CERN-OHL-P-2.0).
For the full text, refer to [LICENSE.txt](./LICENSE.txt).

### Exceptions
* `fp_braettli.pretty/BarrelJack_CLIFF_FC681465S.kicad_mod` is a modified KiCad library footprint and is licensed under CC-BY-SA 4.0.
* `fp_braettli.pretty/Logo-ETHZ_28x5mm_SolderMask.kicad_mod` and `fp_braettli.pretty/Logo-IIP_11x5mm_SolderMask.kicad_mod`: the ETH Zurich logo and the IIP logo are the property of their owners. The license does not apply to these logos. If you make your own board from this design, remove the logos.


## Changelog

### v0.4.1

* remove bread graphic from bottom side
* add project footprint library

### v0.4

* add capacitor in headphone amp supply to suppress PSU noise
* change power symbol from "+12V" to "VDC"

### v0.3.1

* split power jumper pin header into two units (J12, J13) for safety
* fix part numbers for R7, R8, SW1, SW2
* add silkscreen marking for LED orientation
* add description "log." for volume potentiometer

### v0.3

* add more on board potentiometers (now 3)
* add more buttons (now 2)
* add power jumper for hp amp
* change mounting hole footprint (no pad)
* change board dimensions to fit Rako box
* switch bread board model
* add proto board area
