For the audio output we have an amplifier rotated by 90 deg., with a resistor between input and output (In the 6581, resistors of higher resistance always are a NFET with the gate tied to +12V).

The amplifier drives the gate of a big NFET which works as a buffer. That buffer is sending a current from +12V into the audio output pin (this means, you always need to have a pull_down resistor to GND outside the SID at that audio output pin).

[[images/s6581_audio_out.png]]
