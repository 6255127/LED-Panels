# Triangle LED Panels
<img width="1070" height="745" alt="Screenshot 2026-12-24 115322" src="https://github.com/user-attachments/assets/6bfd1ccc-89e8-4d34-92f0-36afaa1640d9" />

I always wanted to ahev Nnaoleaf aurora panels but they are absurdly expensive  so i decide to create y own version which woul dbe cheaper and esier to expand and ideally costing 4 to 5 USD per panel

## How it works
Everything is wired in one chain:

12V supply -> controller board -> panel 1 -> panel 2 -> ... -> panel 14

- One data wire goes through all the panels
- I feed extra 12V in at panel 1 and panel 8 so the far panels don't go dim
- A small buck converter turns 12V into 5V for the ESP32
- A level shifter fixes the 3.3V data signal so the LEDs read it properly
- 
## 3D design
Each panel has two parts:
- **Base:** holds the LED strip along the inside walls and has small notches on the edges for the wires between panels
- **Cover:** a thin lid that spreads the light. Print it in white or translucent PLA
Print the base in any colour. About 19 g for the base and 15 g for the cover at 15% infill. The STEP files are in the repo, so you can open them in any CAD program and change the size.
 
<img width="675" height="555" alt="Screenshot 2026-11-28 103304" src="https://github.com/user-attachments/assets/cb5f1092-e2c0-4e83-8788-2868af15b5bc" />
<img width="741" height="648" alt="Screenshot 2026-11-28 103245" src="https://github.com/user-attachments/assets/7048aab3-deba-4023-805a-40cfa065be73" />
<img width="848" height="650" alt="Screenshot 2026-11-28 111017" src="https://github.com/user-attachments/assets/81ca3696-f84d-432d-99de-47115f66802d" />
Project view link:
https://cad.onshape.com/documents/d6b51711702c9699a9089e0e/w/02f1139657e9858398df072a/e/9f3d8ac1a03deac5e002176d?renderMode=0&uiState=6b18ca53991fa09a9a65ff8a

## PCB
One small controller board (about 90 x 45 mm, 2 layers) does all the electronics:
- ESP32-C3 Super Mini sits in female headers, so it can be swapped
- 74AHCT125 level shifter plus a 330 ohm resistor on the data line
- Mini360 buck converter for 12V to 5V (set it to 5.0V first)
- 1N5819 diode so USB and the buck don't fight each other
- 5A fuse and a 1000 uF capacitor on the 12V input
- Connectors: screw terminal for 12V in, a 4 pin plug to panel 1 (12V, GND, data, backup data), and two 2 pin plugs for extra power feeds
The data pin is GPIO3. Keep the data wire short and the 12V traces thick.

<img width="1075" height="481" alt="Screenshot 2026-11-28 130719" src="https://github.com/user-attachments/assets/4c0a576b-23c6-4be3-9bd4-5d307362de55" />
<img width="1254" height="601" alt="Screenshot 2026-11-28 130941" src="https://github.com/user-attachments/assets/80df9764-75b6-4efa-9fb5-4b828ff1f85e" />
<img width="1377" height="661" alt="Screenshot 2026-12-24 080803" src="https://github.com/user-attachments/assets/42032776-bee4-4ad3-b98e-8d2ff2868b6e" />
<img width="989" height="525" alt="Screenshot 2026-12-24 121530" src="https://github.com/user-attachments/assets/f82caec7-ec5b-41f2-9dc2-e75889e884ea" />


## Firmware
I'm running WLED on the ESP32-C3, so there's no custom code to compile. You flash it from the browser, add your wifi and set the LED options (steps are below). It gives you the phone app, effects, presets and segments out of the box. Later I want to write my own firmware with panel-to-panel effects and monitor sync.
<img width="1322" height="944" alt="Screenshot 2026-11-29 085944" src="https://github.com/user-attachments/assets/d09fa360-81fa-4820-a05b-74e93609ec24" />

## Circuit Diagram
<img width="1074" height="796" alt="Screenshot 2026-12-24 124624" src="https://github.com/user-attachments/assets/ede76804-d256-4c2a-848e-d095e2878a1b" />

## Numbers
- Panel side: 12 cm
- LEDs per panel: 21 (WS2815, 12V)
- Total: 6 panels, 126 LEDs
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

## BOM 
| Name | Quantity | Link | Cost each (USD) | Total cost (USD) | Ownership |
|---|---:|---|---:|---:|---|
| 3D printed panels +pcb case + shipping (6 panels PLA in grams) | 40 | [PLA filament](https://www.aliexpress.com/wholesale?SearchText=PLA+filament+1kg) | 0.05 | 20 | NO |
| ESP32-C3 Super Mini | 1 | [ESP32-C3](https://www.aliexpress.com/wholesale?SearchText=ESP32-C3+Super+Mini) | 12 | 12 | NO |
| WS2815 12V LED strip 60/m 4(meters) | 4 | [LED strip](https://www.aliexpress.com/wholesale?SearchText=WS2815+12V+60led+strip) | 4.25 | 17 | NO |
| Mini360 buck converter | 1 | [Mini360](https://www.aliexpress.com/wholesale?SearchText=Mini360+buck+converter) | 4 | 4 | NO |
| Fuse 5A + holder | 1 | [Fuse](https://www.aliexpress.com/wholesale?SearchText=5A+fuse+holder) | 1 | 1 | NO |
| Polyfuse 2A hold | 2 | [Polyfuse](https://www.aliexpress.com/wholesale?SearchText=PPTC+polyfuse+2A+16V) | 1 | 2 | NO |
| 74AHCT125 level shifter | 1 | [Level shifter](https://www.aliexpress.com/wholesale?SearchText=74AHCT125+DIP14) | 1 | 1 | NO |
| DIP-14 socket | 1 | [DIP-14 socket](https://www.aliexpress.com/wholesale?SearchText=DIP-14+IC+socket) | 0 | 0 | YES |
| 1N5819 Schottky diode | 1 | [Diode](https://www.aliexpress.com/wholesale?SearchText=1N5819+diode) | 0.2 | 0.2 | NO |
| 5.1V zener diode | 1 | [Zener diode](https://www.aliexpress.com/wholesale?SearchText=5.1V+zener+diode) | 0.2 | 0.2 | NO |
| 1000uF 25V capacitor | 1 | [Capacitor](https://www.aliexpress.com/wholesale?SearchText=1000uF+25V+capacitor) | 0.5 | 0.5 | NO |
| 100nF ceramic capacitor | 1 | [Capacitor](https://www.aliexpress.com/wholesale?SearchText=100nF+ceramic+capacitor) | 0.1 | 0.1 | NO |
| 10uF capacitor | 2 | [Capacitor](https://www.aliexpress.com/wholesale?SearchText=10uF+capacitor) | 0.2 | 0.4 | NO |
| 330 ohm resistor | 1 | [Resistor](https://www.aliexpress.com/wholesale?SearchText=330+ohm+resistor) | 0 | 0 | YES |
| 2x8 female headers | 2 | [Female headers](https://www.aliexpress.com/wholesale?SearchText=2.54mm+female+header+8+pin) | 0 | 0 | YES |
| Screw terminal 2 pin (12V in) | 1 | [Screw terminal](https://www.aliexpress.com/wholesale?SearchText=5.08mm+screw+terminal+2+pin) | 0 | 0 | YES |
| JST-XH 4 pin (panel 1 cable) | 1 | [JST-XH 4 pin](https://www.aliexpress.com/wholesale?SearchText=JST-XH+4+pin+connector) | 0.3 | 0.3 | NO |
| JST-XH 2 pin (injection) | 2 | [JST-XH 2 pin](https://www.aliexpress.com/wholesale?SearchText=JST-XH+2+pin+connector) | 0.15 | 0.3 | NO |
| PCB 2 layer | 1 | [JLCPCB](https://jlcpcb.com/) | 15 | 15 | NO |
| M3 screws and spacers | 4 | [Screws and spacers](https://www.aliexpress.com/wholesale?SearchText=M3+screws+standoff+kit) | 0 | 0 | YES |
| JST-XH 4 pin link pairs (panel to panel) | 13 | [Link pairs](https://www.aliexpress.com/wholesale?SearchText=JST-XH+4+pin+plug+socket+wire) | 0.3 | 3.9 | NO |
| 22 AWG wire set | 1 | [Wire set](https://www.aliexpress.com/wholesale?SearchText=22AWG+silicone+wire+kit) | 0 | 0 | YES |
| 12V 10A power supply | 1 | [Power supply](https://www.aliexpress.com/wholesale?SearchText=12V+10A+power+supply) | 0 | 0 | YES |
| 18 AWG red/black wire | 1 | [18 AWG wire](https://www.aliexpress.com/wholesale?SearchText=18AWG+silicone+wire+red+black) | 0 | 0 | YES |

**TOTAL: $77.90 USD**
## Files
- `software.md` - the software side, short
- `firmware_process.md` - how I flashed it
- `BOM_USD_all.csv` - parts list
- Base and cover 3D files
