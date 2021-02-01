The LFSR5 counter is based on the circuitry we know from the LFST15 counter,
it just looks a little bit more complicated:

[[images/env_lfsr5.png]]

Either LFSR5_clkS (shift) or LFSR5_clkH (don't shift, hold value)
is active during sid_clk2 =1.

Having that feedback path controlled by LFSR5_clkH was necessary
because else the LFSR5 counter would lose the stored bits
after 10..15ms or so without LFSR5_clkS being '1'.



Circuitry for generating the two clock signals LFSR5_clkS and LFSR5_clkH
depending on if there was an "overflow" in the LFSR15 counter:

[[images/env_lfsr5_clk.png]]
