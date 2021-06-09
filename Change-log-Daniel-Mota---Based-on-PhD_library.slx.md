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
1. vabc: phase to neutral voltages with an amplitude expected to be scaled to 1 at rated
Outputs
2. f_pu: frequency from a matlab PLL (3ph) block scaled by a gain of 1/fn
3. wt: angle in radians of the phase a to ground,  wrapped around 0 and 2 pi

# PI_Kp_Ti_AntiWindup
Kp (1 + 1/sTi)

Pi with anti-windpup, input for holding the integrator (that can be used for external anti-windpu), fixed min and max , and the possibility of forcing the integrator

Status on the new version: **internal blocks have been updated**
* Updated internal blocks: digital_integrator
* moved into an area called BASIC BLOCKS

Interface description: to be done

# PI_Kg_Kp_Ti_AntiWindup
Kg (Kp + 1/sTi)

Status on the new version: **internal blocks have been updated**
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
Status on the new version: **internal blocks updated**

Status on the new version: **unchanged, but moved to garbage**

# abc_dq_bypassnotch
Status on the new version: **unchanged, but moved to garbage**

# abc_dq_single_notch_dsc
Status on the new version: **internal part is reworked, new features, bug correct**
* placed in PLL, ABC->DQ
* adaptive digital notch filters have been implemented
    * lazy copying of blocks inside the block, have not made a proper basic block with two notch digital notch filters yet
* the DSC blocks are still programmed in a lazy way without a proper basic block
* wrong calculation of adaptive number of samples for DSC is now corrected
* selectors for switching between notch/DSC replaced by multiplication by zero may be implemented in the future

# abc_dq
Status on the new version: **moved to garbage**

# abc_dq_with_AMA
Status on the new version: **moved to garbage**

# abc-dq_DDSRF_PLL_Based
Status on the new version: **moved to garbage**

# Udc_Controller
A signal 'vdc - 1' is sent to a PI controller. Use PI_Kp_Ti_AntiWindup with kp(1 + 1/sTi) structure. In the future, for more flexibility, replace by a kg(kp + 1/sTi) integrator.

Inputs
1. vdc: DC voltage from the DC link, usually scaled to pu.
2. Ihold: holds the integrator if > 0.
3. pre_mult_error: multiplies the error (vdc - 1) before entering the PI, can be used to stop the controller.
4. force_int: forces the integrator with force_val if > 0.
5. force_val: the value to force the integrator with.

Status on the new version: **updated internal blocks**

Updated internal blocks: digital_integrator inside PI_Kp_Ti_AntiWindup 

# idqref_gen_for_cnst_p
Status on the new version: **updated, changed**

Calculates the reference current to a dq regulator in 'acb' reference frame for removing instantaneous active power oscillations caused by the present of negative sequence in the grid voltage. Works for an 'acb' reference frame, **not for '-w' frame**.


The main function of the block is still the same, but the new version checks if a matrix is invertible prior to inversion. If the matrix is not invertible, the references is set to zero.

# Single_Dual_Current_Regulator
Status on the new version: **updated, changed**

Main changes:
* Notches and DSC are now adaptive to frequency
* notch filters are digital filters
* New Enable block used for controlling the follow-up and switchover logic between dual and single
* All blocks with integrator use the new digital integrator (Idq_Dec_Signs_Fdbk_Ref)

# DualRegulator
Status on the new version: **moved to garbage**

# Idq_Dec_Signs_Fdbk_Ref
Status on the new version: **internal blocks updated**

Integrators and the blocks that use integrators have been updated.

# PWM_single_dual
Status on the new version: **no changes**

# PWM_abc_negwt_acb
Status on the new version: **moved to garbage**

This block has the input for a dual regulator operating in the 'negative w' frame. This frame has been abandoned.

# LSC_LCL_Trafo
Status on the new version: **no changes**

# LSC_LCL_Trafo_AvgxSwitch
Status on the new version: **no changes**

# LSC_LCL_Trafo_NoSwitching
Status on the new version: **no changes**

# Ideal3PhaseVoltSource
Status on the new version: **major changes**

Main changes: 
* internal calculation of 'time' inside the voltage source with an integrator (gain is equal to f_pu).
* new input f_pu, replaced the old 'time_s' input. Changing f_pu can be used to simulate changes to the system's frequency.
* new input Harm_nr, instead of the old 'f_pu', will generate the harmonics with correct 'sequences'... the third will be zero, the fifth negative, seventh positive, etc.

# Enabled
Status on the new version: **new block**

    if En > 0
        Enabled = 1;
        Disabled = 0;
    else
        Enabled = 0;
        Disabled = 1;
    end

# Storage
Status on the new version: **new block**

    if Store ==1     
        Output = Input;
    else
        Output = old ouptut;
    end














