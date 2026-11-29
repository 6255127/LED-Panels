# Triangle LED Panels
I always wanted to ahev Nnaoleaf aurora panels but they are absurdly expensive  so i decide to create y own version which woul dbe cheaper and esier to expand and ideally costing 4 to 5 USD per panel

## How it works
Everything is wired in one chain:

12V supply -> controller board -> panel 1 -> panel 2 -> ... -> panel 14

- One data wire goes through all the panels
- I feed extra 12V in at panel 1 and panel 8 so the far panels don't go dim
- A small buck converter turns 12V into 5V for the ESP32
- A level shifter fixes the 3.3V data signal so the LEDs read it properly

## Numbers
- Panel side: 12 cm
- LEDs per panel: 21 (WS2815, 12V)
- Total: 10 panels, 310 LEDs
- Power: 12V 10A supply, limited to 6A in WLED
- Each panel is about 45 g of PLA

Parts list is in `BOM_USD_all.csv`.

## How to build it
1. Print the bases and lids. White or translucent PLA for the lids so the light looks smooth.
2. Stick a strip of 21 LEDs inside each base.
3. Connect the panels with 4 wires: 12V, GND, data in, backup data.
4. Build the controller board. Set the buck converter to 5.0V with a multimeter first, before plugging anything in.
5. Connect the board to panel 1 and add the second power feed at panel 8.
6. Flash WLED.
7. Put the lids on and mount it.

## Flashing WLED
1. Plug in the ESP32-C3 over USB. Use Chrome or Edge.
2. Go to install.wled.me and press Install.
3. Add your wifi.
4. In LED settings use: WS281x, colour order GRB, GPIO 3, length 294, max current 6000 mA.
5. Make one segment per panel, 21 LEDs each.

## Be careful
- Check the buck is at 5.0V before connecting the ESP32
- Use a fuse on the 12V input
- Check polarity on every plug, a reversed one kills LEDs
- Leave the current limit on


## Files
- `software.md` - the software side, short
- `firmware_process.md` - how I flashed it
- `BOM_USD_all.csv` - parts list
- Base and cover 3D files
