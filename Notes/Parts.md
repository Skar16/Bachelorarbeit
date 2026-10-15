preselect LNA - smaller bandwidth - prefilter applicable

LNA
- Qorvo TQP3M9036 - https://www.lcsc.com/product-detail/C920261.html?s_z=n_q_TQP3M9036
- AD HMC618A https://www.analog.com/en/products/hmc618a.html - Bestellung über Mouser, nicht direkt lötbar, besseres matching, keine S-Parameter tabelle aber als file auf ADI Website, ADISim Compatibel
Preselect Filter
- self designed hairpin or interdigital filter

Mixer

PLL+VCO
	- ADI Synth
Gain-Block

SAW Filter 
	- TST TA2036A - 150kHz BW
	- TST TB0691A - 1.3 MHz aber 13€
	- SF2137D RFMI 868 MHz ISM Band
	- TST TA2313 - SAW für 1390-1430MHz direkt vor Mixer, dann mischen nochmal schmaler filtern

(Variable Gain)

Ausgangsfilter

FR4
	- NP-140F e_r 4-4.2(1GHz)
	- andere e_r > 4.2 