# NFC Business Card PCB

A business card made from a circuit board. Hold a phone to it and the NFC chip opens a link, and an LED on the card lights up. There's no battery: the chip and the LED both run on power picked up from the phone.

<img width="1605" height="775" alt="NFC-business-card-PCB" src="https://github.com/user-attachments/assets/d78f0b80-19bd-4248-a677-4b781f614772" />


## How it works

- The copper loop around my name is the antenna (25 x 48 mm). It picks up energy and data from the phone's NFC reader.
- The NT3H2111 chip stores the link and sends it to the phone.
- The chip also passes some of the harvested power to the LED. The 47 ohm resistor limits the LED's current, and the 220 nF capacitor smooths the supply.

## Design choices

- **Two copper layers:** one end of the antenna is inside the loop, so a trace on the front would have to cross the other turns and short them. I used vias to run it underneath on the back.
- **Angled corners:** This was a simple design and it was meant to include sharper corners and save as much space as possible
- **Smaller than a normal business card, about 57 x 40 mm:** it is a quick cheap thing to pass out
- **No QR code:** That left the middle of the antenna free for my name in large letters.
- **STEM Atlas logo:** A site I made for students to find scholarships

## Schematic

<img width="1088" height="778" alt="Screenshot 2026-12-26 145632" src="https://github.com/user-attachments/assets/8e338d01-b9b4-4935-8987-b362928ccef9" />


## PCB

<img width="957" height="708" alt="Screenshot 2026-12-26 145626" src="https://github.com/user-attachments/assets/8b0928f0-5939-43bc-866a-e83b27509ae2" />


## Bill of Materials

| Ref | Part | Value | Qty per card |
|---|---|---|---|
| U1 | NFC chip | NT3H2111W0FHKH | 1 |
| D1 | LED | [COLOR] | 1 |
| R1 | Resistor | 47 ohm | 1 |
| C1 | Capacitor | 220 nF | 1 |
| AE1 | Antenna | 25 x 48 mm, part of the PCB | 1 |

**Cost from JLCPCB:** $[TOTAL] for [NUMBER] boards, [assembled / not assembled], [with / without] shipping. Quoted [DATE].

The full parts list is in `bom.csv`, in the JLCPCB export folder.

## Credits

Made with KiCad for Hack Club Advent, following Alex's NFC business card guide.
