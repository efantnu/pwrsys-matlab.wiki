# PLL
Status on the old version
* Was used for the “minus_wt” reference frame in the dual controllers that used this reference frame.

Status on the new version: **placed in the garbage**
* The minus_wt reference frame was mostly abandoned in June 2021, a reference frame based on “acb” transformations is adopted from now on.

Inputs
1. vabc: phase to neutral voltages with an amplitude expected to be scaled to 1 at rated
Outputs
1. f_pu: frequency from a matlab PLL (3ph) block scaled by a gain of 1/fn
2. wt:	angle in radians of the phase a to ground,  wrapped around 0 and 2 pi
3. minus_wt: actually equal to output 2 times minus one

# PLL_pu
Contains a Matlab PLL block, a data rate transition block, scaling of the frequency output to pu, and a mask with parameters
Status on the new version: **unchanged**
* moved into an area called PLL, ABC->DQ
Inputs
2. vabc: phase to neutral voltages with an amplitude expected to be scaled to 1 at rated
Outputs
4. f_pu: frequency from a matlab PLL (3ph) block scaled by a gain of 1/fn
5. wt: angle in radians of the phase a to ground,  wrapped around 0 and 2 pi

# PI_Kp_Ti_AntiWindup
Kp (1 + 1/sTi)
Pi with anti-windpup, input for holding the integrator (that can be used for external anti-windpu), fixed min and max , and the possibility of forcing the integrator
Status on the new version: **internal blocks have been updated**
* Updated internal blocks: digital_integrator
* moved into an area called BASIC BLOCKS
Interface description: to be done

# PI_Kg_Kp_Ti_AntiWindup
Kg (Kp + 1/sTi)
Status on the new version: *internal blocks have been updated*
* Updated internal blocks: digital_integrator
* moved into an area called BASIC BLOCKS

# Digital first order LPF
An attempt to avoid algebraic loops with this filter… The structure which seemed to result in algebraic loops is commented.
A Matlab discrete filter is used instead. The internal parameters of the digital filter are calculated so just the “cutout frequency” in Hz can be used as an input to the block.
Status on the new version: **unchanged**
* moved into an area called: BASIC BLOCKS

# digital_integrator
An integrator with dynamic min and max, and the possibility to force the integrator state for follow-up
Status on the new version: **internal part is rewritten, slightly interface change**
* moved into an area called BASIC BLOCKS

# digital_ramp_gen
Status on the new version: unchanged
* moved into an area called BASIC BLOCKS

# pqui_Transd_NoZeroSeq_Filter
Status on the new version: **unchanged, but moved to garbage**

# pqui_Transd_NoZeroSeq
Status on the new version: **unchanged**
* moved into an area called BASIC BLOCKS

# pqui_Transd_DSC
Status on the new version: **unchanged, but moved to garbage**

# abc_dq_bypassnotch
Status on the new version: **unchanged, but moved to garbage**

# abc_dq_single_notch_dsc
Status on the new version: **internal part is reworked, new features, bug correct**
* placed in PLL, ABC->DQ
* adaptive digital notch filters have been implemented
    * lazy copying of blocks inside the block, have not made a proper basic block with two notch digital notch filters yet
* the DSC blocks are still programmed in a lazy way without a proper basic block
* wrong calculation of adaptive number of samples for DSC was corrected
* selectors for switching between notch/DSC may still cause problems if used during simulation, a “matlab selection” with multiplication by zero may be implemented in the future

