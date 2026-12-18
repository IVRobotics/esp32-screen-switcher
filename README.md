# ESP32 Anti-Surprise Screen Switcher

A PIR sensor detects motion, and your PC jumps to another virtual desktop over WiFi (UDP). Works on multiple PCs at once.

## Parts
- ESP32 WROOM-32D (30-pin)
- HC-SR501 PIR sensor
- USB charger

## Wiring
| PIR | ESP32 |
|-----|-------|
| VCC | VIN (5V) |
| GND | GND |
| OUT | GPIO 27 |

## Setup
1. Edit sender/sender.ino: set your WiFi name and password, then flash it with Arduino IDE.
2. On each PC: install Python (tick "Add to PATH"), then run `pip install pyautogui`.
3. Copy pc/guard.pyw to C:\Guard\guard.pyw.
4. Run pc/install.ps1 in PowerShell (Admin).
5. Create a second virtual desktop (Win+Tab, New desktop).

## Troubleshooting
tasklist | findstr /i pythonw
type C:\Guard\log.txt

## Notes
Doesn't work while Windows is locked or asleep. ESP32 supports 2.4 GHz WiFi only.
