We have written a very powerful sketch for Arduino called HamShield Serial Mode. This allows you to control your HamShield using any serial interface, including a computer over USB. This can be helpful when using one of the Chrome applications.

With the exception of some special commands, all serial commands are terminated with a semicolon ; and does not require any carriage return, line feed, etc. (ie: no new lines or enter keys required). The command is executed immediately after the reception of the ; character and waits for the next command.

Commands are not echoed to the sender. Only status responses are provided back over the serial port.

HamShield Serial Interface Commands

<table border=1>
<tr><td>Mode</td><td>ASCII</td><td>Description</td></tr>
<tr><td>Transmit</td><td>[Spacebar]</td><td>Space must be received at least every 500 milliseconds</td></tr>
<tr><td>Receive Mode</td><td>[None]</td><td>If nothing is received or the transmit times out after 500 ms, unit goes into receive mode</td></tr>
<tr><td>CTCSS In</td><td>A[tone];</td><td>Tone must be numerical ASCII with decimal point indicating CTCSS receive tone required to unsquelch. "0" disables mode.</td></tr>
<tr><td>CTCSS Out</td><td>B[tone];</td><td>Tone must be numerical ASCII with decimal point indicating CTCSS transmit tone. "0" disables mode.</td></tr>
<tr><td>CTCSS Enable</td><td>C[state];</td><td>Turns on CTCSS mode (analog tone) with 1, off with 0.</td></tr>
<tr><td>CDCSS Enable</td><td>D[state];</td><td>Turns on CDCSS mode (digital tone) with 1, off with 0.</td></tr>
<tr><td>Bandwidth</td><td>E[mode];</td><td>For 12.5KHz mode: 0, for 25KHz: 1</td></tr>
<tr><td>Frequency</td><td>F[freq];</td><td>Set the frequency in KHz. If offset is disabled, this is the transmit frequency</td></tr>
<tr><td>CDCSS In</td><td>G[code];</td><td>Code must be a valid CDCSS code</td></tr>
<tr><Td>CDCSS Out</td><td>H[code];</td><td>Code must be a valid CDCSS code</td></tr>
<tr><td>Print Config</td><td>I</td><td>Print out all configurations in comma delimited format.</td></tr>
<tr><td>Power Level</td><td>P[level];</td><td>Set power amp level, 0 = lowest, 15 = highest</td></tr>
</table>

Enable Offset  R<state>;   1 turns on repeater offset mode, 0 turns off repeater offset mode                                                                            No
Squelch        S<level>;   Set the squelch level                                                                                                                        No
TX Offset      T<freq>;    The absolute frequency of the repeater offset to transmit on in KHz                                                                          No
Volume         V<level>;   Set the volume level of the receiver                                                                                                         No
Reset          X           Reset all settings to default                                                                                                                No
Sleep          Z           Sleep radio                                                                                                                                  No
Filters        @<state>;   Set bit to enable, clear bit to disable: 0 = pre/de-emphasis, 1 = high pass filter, 2 = low pass filter (default:  ascii 7, all enabled)     No
Vox mode       $<state>;   0 = vox off, >= 1 audio sensitivity. lower value more sensitive                                                                              No
Mic Channel    *<state>;   Set the voice channel. 0 = signal from mic or arduino, 1 = internal tone generator                                                           No
RSSI           ?           Respond with the current receive level in - dBm (no sign provided on numerical response)                                                     No
Tone Gen       % (notes)   To send a tone, use the following format: Single tone: %1,<freq>,<length>; Dual tone: %2,<freq>,<freq>,<length>; DTMF: %3,<key>,<length>;    No
Voice Level    ^           Respond with the current voice level (VSSI)


`