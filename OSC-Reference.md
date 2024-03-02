### System Commands

#### System

- /sys [’reboot’] -
- /sys [’shutdown’] -
- /sys [’ping’] -
- /sys [’find’] -

#### Audio Hardware

- /sys ['driver', 'list'] -
- /sys ['driver', {name}] -
- /sys ['device', 'list'] -
- /sys ['device', {name}] -
- /sys ['rate', {Number}] -

#### Audio Server

- /sys [’server’, ‘start’] -
- /sys [’server’, ‘stop’] -
- /sys [’server’, ‘config’] -

#### Volume Meters Control
- **/vu [ ‘clean’ ]**  
Clear all meters saved to transmit and do not send anything.
- **/vu [ ’rate’, N ]**  
N - Meters transmit rate (float or integer); 0.1 - 10 times per sec., 1 - one time per sec.
- **/vu [ ‘packMaxSize’, N ]**  
N - Maximum size of values array while transmitting; integer.
- **/vu [ ‘type’, ‘all’ ]**  
Transmit all buses from all channels of selected type.  
‘type’:
   -
src - SOURCE channels,
   -
in - INPUT channel,
   -
mix - MIX channel,
   -
point - POINT channel,
  -
field - FIELD channels,
  -
space - SPACE channels,
  -
out - OUTPUT channel
******************************************[ ‘type’, ‘none’ ]****************************************** - Do not transmit any of buses from channels of selected type.
  The same ‘type’ values as before.
****************************[ ‘type’, ‘type2’, (N,) ‘all’ ]**************************** - Transmit ‘type2’ bus of every ‘type’ channel.
  The same ‘type’ values as before,
  ‘type2’:
  in - Input bus
  gain - Gain bus (INPUT channel only)
  gate - Gate bus (INPUT channel only)
  eq - EQ bus (INPUT and MIX channels)
  comp - Compressor bus (INPUT and MIX channels)
  ins - Insert bus (INPUT and MIX channels)
  limit - Limiter bus (INPUT and MIX channels)
  mixSnds - all MIX Send buses (INPUT channel only)
  mixSnd, N - MIX Send bus N (INPUT channel only)
  pointSnds - all POINT Send buses (INPUT and MIX channels)
  pointSnd, N - POINT Send bus N (INPUT and MIX channels)
  outSnds - all OUTPUT Send buses (INPUT, MIX and POINT channels)
  outSnd, N - OUTPUT Send bus N (INPUT, MIX and POINT channels)
  fields - all Field Pan buses (POINT channel only)
  field, N - Field Pan bus N (POINT channel only)
  spaces - all Space Pan buses (POINT channel only)
  space, N - Space Pan bus N (POINT channel only)
  slot - all Ambisonic Transformer slots buses (FIELD and SPACE channels)
  slot, N - Ambisonic Transformer slot N bus (FIELD and SPACE channels)
  nfc - Near Field Control bus (DECODER channels only)
  outPre - PreFader Out bus (INPUT and MIX channels)
  out - Out bus
******[ ‘type’, ‘type2’, (N,) ‘none’ ]****** - Do not transmit any of ‘type2’ buses of every ‘type’ channel.
  The same ‘type’ and ‘type2’ values as before.
******************************************[ ‘type’, N, ‘type2’, (N) ]****************************************** - Transmit ‘type2’ bus of ‘type’ channel N.
**************[ ’type’, N, ‘type2’, (N,) ‘stop’ ]************** - Stop transmitting ‘type2’ bus of ‘type’ channel N.