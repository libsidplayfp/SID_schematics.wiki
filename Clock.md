The SID chip is driven by an external phi2 clock which is internally split into two non overlapping clock lines.
The clock circuitry is made of two symmetrical parts that produce two signals used to synchronize the digital logic of the chip, sid_clk2 which is high when phi2 is high and sid_clk1 which is high when phi2 is low.
There are also two other lines driven by push-pull inverters that forward the inverted phi2 signal to the R/W and CS pins circuit and to the envelope and filter parts of the chip.

[[images/Phi2_pin_IC.png]]

[[images/Phi2_pin.png]]

On the 8580 the clock circuit have been completely redesigned, probably to cope with the different Vdd voltage.

[[images/phi2_pin_8580_IC.png]]

[[images/Phi2_pin_8580.png]]

[[images/8580_clk.png]]