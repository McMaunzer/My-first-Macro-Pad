

A custom 3-key macropad with a rotary encoder and OLED display, designed from scratch as part of Hack Club's Hackpad program.

> **Status:** 🚧 Finalizing Hardware

---

## Features

* 3 Mechanical Switches
* Rotary Encoder for PC Volume Control
* 0.91" OLED Display
* Seeed XIAO RP2040
* Fully custom 3D printed case
* Custom PCB designed in KiCad
* Custom firmware written from scratch

---

## Project Progress

The PCB has been designed and ordered, and most of the firmware is already working.

Current firmware features:

* Switches temporarily send discord push to talk, mute and medal cliping
* Rotary encoder updates values on the OLED display
* Next step: read the PC's current volume and display it on the OLED while using the encoder to control system volume.

The enclosure is also finished and only needs to be 3D printed. A few small improvements were made throughout the design process to improve the fit of the top cover.

Unfortunately I accidentally ordered the wrong switches, so I'm currently waiting for the replacements to arrive before I can fully assemble and test the board.

---

## Development

This project taught me a lot about PCB design, firmware development, and CAD.

Throughout development I went through:

* 3 PCB revisions
* Around 8 case revisions
* Multiple firmware iterations

Hackatime unfortunately started tracking my work much too late, so the recorded time is much lower than reality.

Estimated total development time:

* PCB Design: ~9 hours
* CAD Design: included across multiple revisions
* Firmware: ~2–3 hours

**Estimated Total:** **11–12 hours**


## Bill of Materials

| Part                   |  Quantity |
| ---------------------- | --------: |
| Seeed XIAO RP2040      |         1 |
| MX Mechanical Switches |         3 |
| EC11 Rotary Encoder    |         1 |
| 0.91" OLED Display     |         1 |
| M3 Screws              | As Needed |
| Heatset Inserts        | As Needed |
| Custom PCB             |         1 |
| 3D Printed Case        |         1 |

---

##Pictures
<img width="1454" height="772" alt="image" src="https://github.com/user-attachments/assets/f30aa780-2adc-4dbb-b23b-a516fbcc1609" />
<img width="917" height="668" alt="image" src="https://github.com/user-attachments/assets/900f9e20-b6be-4d9a-af5f-4e0949160e98" />
<img width="647" height="400" alt="image" src="https://github.com/user-attachments/assets/74572757-49e6-47e0-9c41-4ea4c20f0fb7" />
<img width="1073" height="779" alt="image" src="https://github.com/user-attachments/assets/78a23400-5348-44a9-9df8-502fcc577242" />






## Future Improvements

* Display current Windows volume on the OLED
* Media controls
* Additional display animations
* Better firmware optimization

---

## What I Learned

This project was my first complete hardware project where I designed:

* my own PCB
* my own enclosure
* custom firmware
* a fully functional macropad

It was challenging but also one of the most rewarding projects I've worked on.

---

Stay motivated, fellas.

**Peace — Simon**
