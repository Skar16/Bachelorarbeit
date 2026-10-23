
Date: 2026-07-18

# Calculations
Input signal target strenght: -100db,
NF: around 1.5db
Gainfactor: ADC level of 0dbm





# Software
- Keysight ADS - student license
- CST/AWR Cadence - Student license only windows applicable
- Qucs oder QucsStudio - freeware https://www.youtube.com/watch?v=drwGvATLNaw
# System Design:
Block components by order from Analog feed to digital Output
## LNA
Low-Noise-Amplifier to boost low signal strength and apply a low noise in noise chain
1. Self designed: indvidual design features, no datasheet, testing needs to be done by hand, working condition not ensured
2. Component: cost effiecent, tested, datasheet 
https://www.mouser.de/datasheet/3/1014/1/MAX2659.pdf


Noise Figure:
- LNA als Beginn da nach Friis Formel erste Komponente am meisten Einfluss (https://de.wikipedia.org/wiki/Friis-Formel)

https://oshwlab.com/article/2026-easyeda-spark-program-rules


# SAW
zwei SAW hintereinander mit versetzter f_c so das Bandüberschneidung die gewünschte Bandbreite ist
**Quarz als Filter????**