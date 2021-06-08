The ADSR registers bit:

[[images/ADSR_bit_IC.png]]

Just two inverters with a clocked feedback loop:

[[images/ADSR_bit.png]]

The A, D and R values are gated so they are active only during the specific envelope phase:

[[images/adsr_gate_IC.png]]

The gates are controlled by the Gate bit and the R0 signal (counting direction):

[[images/adsr_gate.png]]

So we have:

* atk_gate = R0
* dec_gate = ¬(rel_gate ∨ R0) = ¬R0 ∧ Gate
* rel_gate = ¬(R0 ∨ Gate) = ¬R0 ∧ ¬Gate

One funny fact is that in the first cycle of the attack and decay phases the wrong rate is used, as the R0 line reacts with one cycle delay.

[[images/env_ctl_reg.png]]
