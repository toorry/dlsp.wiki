# System Commands

## System

- /sys [’reboot’] -
- /sys [’shutdown’] -
- /sys [’ping’] -
- /sys [’find’] -

## Audio Hardware

- /sys ['driver', 'list'] -
- /sys ['driver', {name}] -
- /sys ['device', 'list'] -
- /sys ['device', {name}] -
- /sys ['rate', {Number}] -

## Audio Server

- /sys [’server’, ‘start’] -
- /sys [’server’, ‘stop’] -
- /sys [’server’, ‘config’] -

# Mixer Control Commands

## Volume Meters

### Volume Meters Control

- **/vu [ ‘clean’ ]**  
Clear all meters saved to transmit and do not send anything.
- **/vu [ ’rate’, N ]**  
N - Meters transmit rate (float or integer); 0.1 - 10 times per sec., 1 - one time per sec.
- **/vu [ ‘packMaxSize’, N ]**  
N - Maximum size of values array while transmitting; integer.
- **/vu [ 'all', ‘type’]**  
Transmit all buses from all channels of selected type.  
- **/vu ['none', ‘type’ ]**  
Do not transmit any of buses from channels of selected type.  
The same ‘type’ values as before.
- **/vu [ 'all', ‘type’, ‘type2’, (N2) ]**  
Transmit *‘type2’* bus of every *‘type’* channel.  
- **/vu [ 'none', ‘type’, ‘type2’, (N2) ]**  
Do not transmit any of *‘type2’* buses of every *‘type’* channel.
- **/vu [ 'start', ‘type’, N, ‘type2’, (N2) ]**  
Transmit *‘type2’* bus of *‘type’* channel N.  
- **/vu [ 'stop', ’type’, N, ‘type2’, (N2) ]**  
Stop transmitting *‘type2’* bus of *‘type’* channel N.

### Volume Meters Data Messages

- **/vd [ 's', type', 'type2', (N2), N, Volume ]**  
A single 'type2' bus of 'type' channel *N* *Volume*.
- **/vd [ 'r', type', 'type2', (N2), First, Last, [Volumes] ]**  
A *[Volumes] array that represents a range of *'type2'* buses of 'type'* channels from *First* number to *Last* number.
- **/vd [ 'a', type', 'type2', (N2), [N], [Volumes] ]**  
A *[Volumes]* array of *'type2'* buses of *'type'* channels whose numbers are contained in the *[N]* array at the corresponding positions.  

### Bus Types for Volume Meters Commands

'type':  
- s(src) - SOURCE channels,  
- i(in) - INPUT channel,  
- m(mix) - MIX channel,  
- p(point) - POINT channel,  
- f(field) - FIELD channels,  
- s(space) - SPACE channels,  
- o(out) - OUTPUT channel  

‘type2’:  
- in - Input bus  
- gn(gain) - Gain bus (INPUT channel only)  
- gt(gate) - Gate bus (INPUT channel only)  
- eq - EQ bus (INPUT and MIX channels)  
- cp(comp) - Compressor bus (INPUT and MIX channels)  
- is(ins) - Insert bus (INPUT and MIX channels)  
- lt(limit) - Limiter bus (INPUT and MIX channels)  
- ms(mixSnds) - all MIX Send buses (INPUT channel only)  
- md(mixSnd), N2 - MIX Send bus N (INPUT channel only)  
- ps(pointSnds) - all POINT Send buses (INPUT and MIX channels)  
- pd(pointSnd), N2 - POINT Send bus N (INPUT and MIX channels)  
- os(outSnds) - all OUTPUT Send buses (INPUT, MIX and POINT channels)  
- od(outSnd), N2 - OUTPUT Send bus N (INPUT, MIX and POINT channels)  
- fs(fields) - all Field Pan buses (POINT channel only)  
- fd(field), N2 - Field Pan bus N (POINT channel only)  
- ss(spaces) - all Space Pan buses (POINT channel only)  
- sc(space), N2 - Space Pan bus N (POINT channel only)  
- ls(slots) - all Ambisonic Transformer slots buses (FIELD and SPACE channels)  
- lt(slot), N2 - Ambisonic Transformer slot N bus (FIELD and SPACE channels)  
- nf(nfc) - Near Field Control bus (DECODER channels only)  
- op(outPre) - PreFader Out bus (INPUT and MIX channels)  
- ot(out) - Out bus  

## Channel Control

### General

- **/ch ['type', 'on'('active'), N, State ]**  
**Activate / Deactivate channel.**  
When activated (ON), server calculates sound on this channel (you can see volume levels on UI) and sends it forward.  
When deactivated (OFF), server does not calculate sound on this channel, so you can free system resources if you do not need this channel.  
    - N - channel number.  
    - State (0,1); 1 - ON (Activated), 0 - OFF (Deactivated).  
- **/ch ['type', 'm'('mute'), N, Mute ]**  
**Mute / Unmute channel.**
    - N - channel number.  
    - Mute - channel mute status (0,1); 1 - muted, 0 - active.  
- **/ch ['type', 'v'('volume'), N, Volume ]**  
**Set channel Volume.**  
    - N - channel number
    - Volume - channel sound volume (0..1); 0 = -inf, 0.25 = 0 dB, 1 = +12 dB.

### Input Channel

#### Input Channel Gain

- **/ch ['i', 'gn'('gain'), N, Gain ]**  
**Set Input channel Gain.**  
    - N - channel number.
    - Gain - input channel gain (0..1); 0 = -50 dB, 0.5 = 0 dB, 1 = +50 dB.  

#### Input Channel Gate

- **/ch ['i', 'gt'('gate'), 'on', N, State ]**  
**Set Input channel Gate ON / OFF.**  
    - N - channel number.
    - State (0,1); 1 - ON (Activated), 0 - OFF (Deactivated).  

- **/ch ['i', 'gt', 'tr', N, Treshold ]**  
**Set Input channel Gate Treshold.**  
    - N - channel number.
    - Treshold - input channel gate treshold (0..1); 0 = -inf, 0.25 = -12 dB, 1 = 0 dB.  

- **/ch ['i', 'gn'('gain'), N, Ratio ]**  
**Set Input channel Gate Ratio.**  
    - N - channel number.
    - Ratio - input channel gate ratio (>=1.0).  

- **/ch ['i', 'gn'('gain'), N, Attack ]**  
**Set Input channel Gate Attack.**  
    - N - channel number.
    - Attack - input channel gate attack (seconds; float).  

- **/ch ['i', 'gn'('gain'), N, Release ]**  
**Set Input channel Gate Release.**  
    - N - channel number.
    - Release - input channel gate release (seconds; float).  

- **/ch ['i', 'gn'('gain'), N, Dry/Wet ]**  
**Set Input channel Gate Dry/Wet.**  
    - N - channel number.
    - Dry/Wet - input channel gate dry/wet ratio (0..1); 0 - 100% dry, 1 - 100% wet.  

#### Input Channe EQ

- **/ch ['i', 'eq', 'on', N, State ]**  
**Set Input channel EQ ON / OFF.**  
    - N - channel number.
    - State (0,1); 1 - ON (Activated), 0 - OFF (Deactivated).  
