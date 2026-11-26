# Inside a Computer — TryHackMe

Room: [Inside a Computer (Cold Boot)](https://tryhackme.com/room/insideacomputerQwe)

## The case

The room is set up as a small forensics case: a PC taken from a breach scene has been pulled apart, and some of the parts on the table don't belong to it. I had to work out which components were real, put the machine back together, boot it, find the evidence file and send it to the senior analyst.

<img width="260" height="155" alt="Rebuilt computer" src="https://github.com/user-attachments/assets/a73d9e5a-a092-4720-a2ed-60bcea72917f" />

*The machine after I rebuilt it.*

## What I learned

The key was knowing what each part does and where it plugs in, so the "impostor" parts stood out: laptop components (charger, laptop GPU) don't fit a desktop motherboard, and a USB Wi-Fi dongle isn't an internal part.

<details>
<summary>My notes on each component</summary>

| Component | What it does | Where it goes |
|---|---|---|
| CPU | Runs the instructions and coordinates the rest of the hardware | CPU socket on the motherboard |
| RAM | Fast, temporary memory for what is running now; it is wiped when the power goes off | DIMM slots |
| PSU | Turns wall power into the voltages the components need | Edge of the case |
| Laptop charger | Same idea, but external and only for laptops | Outside, in the wall socket — not part of this PC |
| Network adapter | Wired network connection | Inside, near the back |
| Wi-Fi dongle | Adds wireless through USB | External USB port |
| I/O panel | The ports at the back (USB, HDMI, audio, Ethernet) | Rear opening of the case |
| SSD | Permanent storage, fast and with no moving parts | Directly on the motherboard (M.2) |
| HDD | Permanent storage on spinning disks | Drive bay |
| GPU | Renders images, video and 3D | PCIe x16 slot |
| Laptop GPU | Smaller, low-power graphics chip | Built into a laptop board — not part of this PC |

</details>

<details>
<summary>🚩 Flag</summary>

`THM{c0ld_b00t_c0mpl3t3}`

</details>
