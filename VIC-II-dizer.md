The VIC-II-dizer is a small modification board for the C64 home computer. It can be easily installed by putting it between the VIC-II and its socket and connecting the output to the existing RF jack. Using a compatible upscaler (the RGBtoHDMI for a start), you get pixel-perfect HDMI out. 

## Theory of operation
The mod board passively listens to the digital data that is transfered between the VIC-II and the other components of the C64. From this digital information, an FPGA can reconstruct the exact pixel colors that the VIC-II is intended to display. The colors are then encoded in a specific form into a single signal on its output pin. This pin can be connected to the upscaler through suitable cabling. Ideally, you would re-purpose the largely obsolete RF jack for this.

## Compatibility
Starting with revision 2 of the board, the FPGA can auto-detect all variants of the VIC-II with the exception of the very early and rare 6567R56A. For this specific chip, a dedicated firmware needs to be flashed onto the mod board. Otherwise it should work out of the box, even for some exotic 50Hz NTSC variants.

#Installation
