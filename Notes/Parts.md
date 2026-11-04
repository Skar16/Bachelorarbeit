preselect LNA - smaller bandwidth - prefilter applicable

LNA
- **Qorvo TQP3M9036 - https://www.lcsc.com/product-detail/C920261.html?s_z=n_q_TQP3M9036**
  
  Sunltech SCW1005C68NJST(68nH) - https://www.lcsc.com/product-detail/C330875.html?s_z=s_c_Fixed%2520Inductors
- muRata GCM1555C1H101FA16D(100pf) - https://www.lcsc.com/product-detail/C2941926.html
- Venkel C0402X5R6R3-105JNP(1uF) - https://www.lcsc.com/product-detail/C3892343.html
  
- TE Connectivity 5-1814832-2 (SMA) - https://www.lcsc.com/product-detail/C482015.html?s_z=s_q_t_SMA
  
- AD HMC618A https://www.analog.com/en/products/hmc618a.html - Bestellung über Mouser, nicht direkt lötbar, besseres matching, keine S-Parameter tabelle aber als file auf ADI Website, ADISim Compatibel
- MINI Circuit PMA2-162+
- Infineon BGA824N6
Preselect Filter
- self designed hairpin or interdigital filter

Mixer
	- ADL5350 mischen auf 869 MHz, SAW Filter dran
	- SAW auf 2MHZ auf irgendeiner Frequenz
	- GAIN 
	- 2. Mixerstufe
	-
	-
	- # LTC5567 alternativfe 10€
	

PLL+VCO
	- ADI Synth
	- ADF4153
	- 
Gain-Block
	- MAR-6SM+ DC-2GHZ, NF 2,3db, 21db
	- GALI-74+ 0-1GHz, 25db(0.1Ghz)
	- **MAX2611 - prefferably 0-1GHz, 20db, nf 3.5db, 1.23€**
	- **Qorvo SGL0622Z 28db gain**



	-ADL5545, 30MHz-6GHz nachfolger von ADL5531, gute noise figure, breites spektrum, verfügbar bei lcsc, ausführliches datenblatt, 4€ "günstig"
	-NJG1152KA1 - breitband, low noise, günstig 0.2€, nicht matched, application circuit vorhanden

SAW Filter 
	- TT TA0289 159MHz f_c, BW=8MHz, 3€
	- TST TB0691A - 1.3 MHz aber 13€
	- **muRata SF2137E-2 2MHZ ISM Band**
	- **TST TA1404A 869 MHZ ISM - 2MHZ bw, tastsächlich 3db bw = 10MHZ**
	- TST TA2313 - SAW für 1390-1430MHz direkt vor Mixer, dann mischen nochmal schmaler filtern
	- **TST TA1654A - band 1420-1460mhz, 5db,  3€** 

(Variable Gain)

Ausgangsfilter


ADC
	- 

FR4
	- NP-140F e_r 4-4.2(1GHz)
	- andere e_r > 4.2 