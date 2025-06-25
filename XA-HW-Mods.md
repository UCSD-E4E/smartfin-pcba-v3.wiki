# XA1
## U1.42 GND
Connect jumper from U1.42 to U1.43

![image](https://github.com/UCSD-E4E/smartfin-pcba-v3/assets/5642851/2079c8b0-73ed-4981-b8bf-e2123260db02)


## R12
Replace R12 with 47 0402 (RC0402FR-0747RL or equivalent)

## R18
Replace R18 with 120 0402 (RC0402FR-07120RL or equivalent)

## R34
Replace R34 with 10k 0402 (RC0402FR-0710KL or equivalent)

## R35
Replace R35 with 10k 0402 (RC0402FR-0710KL or equivalent)

## R36
Replace R36 with 330 0402 (RC0402FR-07330RL or equivalent)

## R37
Replace R37 with 10k 0402 (RC0402FR-0710KL or equivalent)

## R38
Replace R38 with 10k 0402 (RC0402FR-0710KL or equivalent)

## R39
Replace R39 with 10k 0402 (RC0402FR-0710KL or equivalent))

## R40
Replace R40 with 100k 0402 (RC0402FR-07100KL or equivalent)

## R11
Replace R11 with voltage divider

Currently D4.2 -> R11 -> U1.38

Replace with the following netlist:
- D4.2 -> RX1.1 (17k)
- Rx1.2 -> U1.38
- Rx1.2 -> Rx2.1 (33k)
- Rx2.2 -> TP23

![image](https://github.com/UCSD-E4E/smartfin-pcba-v3/assets/5642851/9ee8c55e-b59f-48e4-9e9e-7a5e1dc1cef7)

## HWMOD 12

Cut traces marked by green X's

Install beige jumper

Install light blue voltage divider and tap to U1.41

![image](https://github.com/UCSD-E4E/smartfin-pcba-v3/assets/5642851/af2a848d-d7ea-4c4c-8bfe-19df97d84c40)

## R21

Replace R21 with 2k 0402 (RC0402FR-07100KL or equivalent)


## R22

Replace R22 with 2k 0402 (RC0402FR-07100KL or equivalent)

## HWMOD 13

Cut trace marked by green X

Install blue jumper
![image](https://github.com/user-attachments/assets/ac125e05-9290-4d79-84e9-42e231b288e4)

## D3
Reverse D3 (marked cathode away from WATER)

## D4
Reverse D4 (marked cathode away from VBUS)