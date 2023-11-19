Command list for the Tail Company DIGITAiL and MiTail.

All commands are case-sensitive. Trailing whitespace (e.g. `NULL`, `CR`, etc.) are ignored.

**Note:** You **cannot** use DIGITAiL when it is connected to the power supply. The MiTail and TailCoNTROL devices **can** be used while charging (must be using a PD charger or powerbank).

## Bluetooth Low Energy (BLE)

The hardware platform uses the "Just Works" Bluetooth Low Energy (BLE) pairing method to connect.

### Device Advertisement

Device name is one of the following:

* "`(!)Tail1`" for DIGITAiL,
* "`mitail`" for MiTail,
* "`minitail`" for MiTail Mini, and
* "`flutter`" for MiWings Flutter.

The TailCoNTROL BLE Device Service is `3af2108b-d066-42da-a7d4-55648fa0a9b6`:
* the RX Characteristic is `5bfd6484-ddee-4723-bfe6-b653372bbfd6`, and
* the TX Characteristic is `c6612b64-0087-4974-939e-68968ef294b0`.

There is also a Battery Service at UUID 0x180F that provides:
* Battery Percentage (0-100%),
* Battery Voltage (in Volts), and
* Charging State (`CHARGE OFF` | `CHARGE ON` | `CHARGE COMPLETE`).

### nRF Connect for Mobile

[nrf Connect for Mobile](https://www.nordicsemi.com/Products/Development-tools/nrf-connect-for-mobile) is a highly recommended tool for assisting with development and troubleshooting connectivity when developing your own controller or app software.

## TailCoNTROL Device Indicators

### Blue LED

The Blue LED (D4) has five states:

1. **Off** when powered off.
2. **Blink on-off** when BLE is disconnected.
3. **Fade-off** when BLE is disconnected and Autonomous Mode (either iOS Casual Mode or No-phone Mode, see below) is active.
4. **Constant on** when BLE is connected.
5. **Fade-on** when BLE is connected and Autonomous Mode is active.

### Red LED

The Red LED (D5) has four states:

1. **Off** during normal operation.
2. **Breathing** while charging.
3. **Constant on** when charging complete.
4. **Short flash** on, followed by pause to indicate a low (<= 10%) battery condition.

### Green LED

The Green LED (D8) is not visible with the MiTail case closed, and is not normally viewable by the end user. The LED is a visual indicator for the `STAT` pin of the battery charger:

1. **Constant on** is charge in progress.
2. **Off** is charge completed.
3. **Blink on-off** indicates a fault condition.

## Tail Moves

Move commands return "`BEGIN <movename>`" upon start, and "`END <movename>`" upon completion. A command will return "`LOWBATT`" and reject the command if the battery is less than 10%. "`ERR`" will be returned if the command can't be parsed or otherwise executed.

A new command that is received before the currently executing command is finished will immediately end the current command and start the new one.

|   |   |
| - | - |
| **TAILHM** | **H**o**M**e position |
| **TAILS1** | **S**low wag **1** |
| **TAILS2** | **S**low wag **2** |
| **TAILS3** | **S**low wag **3** |
| **TAILFA** | **FA**st wag |
| **TAILSH** | **SH**ort wag |
| **TAILHA** | **HA**ppy wag |
| **TAILER** | **ER**ect |
| **TAILEP** | **E**rect **P**ulse |
| **TAILT1** | **T**remble **1** |
| **TAILT2** | **T**remble **2** |
| **TAILET** | **E**rect **T**rem |
| **TAILU1** | **U**ser defined **1** |
| **TAILU2** | **U**ser defined **2** |
| **TAILU3** | **U**ser defined **3** |
| **TAILU4** | **U**ser defined **4** |

## Glow Tip LED Patterns

LED pattern commands return "`BEGIN <movename>`" upon start, and "`END <movename>`" upon completion. A command will return "`LOWBATT`" and reject the command if the battery is less than 10%. "`ERR`" will be returned if the command can't be parsed or otherwise executed.

A new command that is received before the currently executing command is finished will immediately end the current command and start the new one.

|   |   |
| - | - |
| **LEDOFF** | **LED**s **OFF**  
| **LEDREC** | **REC**tangle wave pattern (blink 1 second on, 1 second off)  
| **LEDTRI** | **TRI**angle wave pattern (fade in 1 second, fade out 1 second)  
| **LEDSAW** | **SAW**tooth wave pattern (fade in 2 seconds, off)  
| **LEDSOS** | Morse **SOS** pattern  
| **LEDBEA** | **BEA**con (100ms on every 2 seconds)  
| **LEDFLA** | **FLA**me  
| **LEDSTR** | **STR**obe  
| **LEDUS1** | **US**er defined **1**  
| **LEDUS2** | **US**er defined **2**  
| **LEDUS3** | **US**er defined **3**  
| **LEDUS4** | **US**er defined **4**  

## Other Commands

|   |   |
| - | - |
| **AUTOMODE** | See below, returns "`OK`" |
| **HWVER** | Returns **H**ard**W**are **VER**sion [MiTail FW \< 4.0.3: "`3.2`", MiTail FW \>= 4.0.3: "`MITAIL`", MiTail FW \>= 4.0.5: "`LEGACY MITAIL`" \| "`MITAIL x.x`"] |
| **PING** | Keepalive heartbeat (from application), returns "`OK`" |
| **SHUTDOWN** | **SHUT DOWN** the unit (will lose the BLE connection), returns "`SHUTDOWN BEGIN`" |
| **USERMOVE** | See below, returns "`OK`" |
| **USERLEDS** | See below, returns "`OK`" |
| **VER** | Returns the firmware **VER**sion number [DIGITAIL: "`2.21`"; MiTail FW >= 4.0.0: "`VER 4.0.0`", followed by a second message, either "`GLOWTIP FALSE`" if a Glow Tip is not connected, or "`GLOWTIP TRUE`" if one is] |
| **VERA** | Returns the firmware **VER**sion number for use by the iOS app [MiTail FW >= 4.0.3: "`VER 4.0.3 [GT0\|GT1]`", ("`GT0`" if a Glow Tip is not connected, or "`GT1`" if one is)] |

## Developer Commands (use at own risk)

|   |   |
| - | - |
| **BATT** | **BATT**ery percentage, returns the integer value of estimated battery capacity remaining  (e.g. "`61`") [MiTail FW \>= 4.0.0] |
| **CONFRD** | **CONF**Iguration **RE**ad from NVS, returns space-delimited configuration parameters (e.g. "`4 5 40 15 40 3`") [MiTail FW \>= 4.0.0: ver minsToSleep minsToNPM minNPMPauseSec maxNPMPauseSec groupsNPM] |
| **CONFWR** | **CONF**Iguration **WR**ite to NVS (e.g. "`CONFWR 4 5 40 15 40 3`"), returns "`OK`" [MiTail FW \>= 4.0.0: _ver minsToSleep minsToNPM minNPMPauseSec maxNPMPauseSec groupsNPM_] |
| **FORMATNVS** | **FORMAT** **NVS** (erase all contents of the default NVS partition) and reboot [MiTail FW \>= 4.0.0] |
| **OTA** | Starts firmware **O**ver **T**he **A**ir update process [MiTail only] |
| **STOPAUTO** | **STOP AUTO**nomous Mode, returns "`OK`" followed by "`AUTO END`" |
| **TASKU** | Prints to the hardware serial console the minimum amount in words of remaining stack space that was available to the task since the task started executing, returns "`OK`" |
| **STOPNPM** | **STOP** **N**o-**P**hone **M**ode and disables it in NVS configuration, returns "`OK`" followed by "`AUTO END`" [MiTail FW >= 4.0.0] |

## User-defined Tail Moves and LEDs Patterns

Up to 4 user-defined move definitions and 4 LED patterns can be sent over the BT/BLE connection and assigned to user
presets (callable with the `TAILU1` … `TAILU4` commands). These presets will be lost once the unit is powered off.

The two instructions used to send a tail move or a Glow Tip LED pattern definition follow the same syntax and consist of a
keyword (`USERMOVE` or `USERLEDS`) followed by a number of parameters. These are letter-number pairs, where the letter
defines the type of parameter (see table, below).

**USERMOVE U\<n\> [E\<n\>] P\<n\> N\<nnn\> A\<n\> A\<n\> … A\<n\> B\<n\> B\<n\> … B\<n\> S\<nnn\> S\<nnn\> … S\<nnn\> [H\(0|1\)]**  
**USERLEDS U\<n\> P\<nn\> N\<nnn\> A\<n\> A\<n\> … A\<n\> S\<nnn\> S\<nnn\> … S\<nnn\>**  

| Prefix | Parameter Type | Range of Values for Moves | Range of Values for Glow Tip LEDs |
| ------ | -------------- | ------------------------- | --------------------------------- |
| **U** | User preset number | 1 ... 4 | 1 ... 4 |
| **E** | Easing type [MiTail FW \>= 4.0.0] | 0 = Linear (no easing), 1 = Quadratic, 2 = Cubic,  3 = Quartic | N/A |
| **P** | Number of points in the move or Glow Tip pattern | 1 ... 5 | 1 ... 32 |
| **N** | Number of cycles (times the pattern will be repeated) | 0 ... 255 | 0 ... 255 |
| **A** | Point for Servo 1 or brightness point for Glow Tip | 0 ... 8<br />0 -> 0 degrees<br />1 -> 22.5 degrees<br />2 -> 45 degrees<br />…<br />8 -> 180 degrees | 0..8<br />0 -> LEDs off<br />…<br />4 -> 50% intensity<br />…<br />8-> LEDs max intensity |
| **B** | Point for Servo 2 | 0 ... 8 | (same as **A**) | N/A |
| **S/L** | Time between the current point and the next (in 20 ms increments)<br />**S** will wait in the current position, then move to the next when the time has elapsed<br />**L** will gradually move from the current position to the next, over the time specified | 0 ... 127 (time * 20 ms) | 0 ... 127 (time * 20 ms) |
| **H** | Move to home position at end of move | 0 = false, 1 = true (default) | N/A |

#### Notes
* Parameters of type **A**, **B**, **S** and **L** can appear in any order (e.g. `AABBSS`, `ABABSS`, `ABSABS`).
* Parameters can be separated by any character that is not a number or a letter (e.g. space, comma, semicolon). However,
the letters themselves act as separators, and it is recommended that no additional characters are used, as the serial buffer
has a limited capacity and may not be able to store the whole instruction.

[[https://github.com/MasterTailer/MiTail-Firmware/blob/master/wiki/Tail-Command-Protocol/USERMOVE%20graphical%20example.jpg|alt=USERMOVE graphical example]]

## USERMOVE Examples

### Example 1 – Slow Wag 1 (same as the `TAILS1` command)

Both servos move from 41° to 143° (position 1 to 7) and back, for 3 times; each cycle is (75 + 75) * 20 ms = 3 s long.

**USERMOVE U1 E0 P2 N3 A1A7 B1B7 S75S75 H1**

> **U1** Store into user preset 1  
> **E0** No easing  
> **P2** The move consists of 2 points  
> **N3** Repeat the sequence 3 times  
> **A1A7** Servo 1 moves from 1 to 7 (41° to 143°)  
> **B1B7** Servo 2 moves exactly as Servo 1  
> **S75S75** Position 2 is reached in 75 * 20 ms = 1.5 s; return to Position 1 in the same time  
> **H0** Home at end of move

Other built-in moves would be defined similarly:

| Move Name | Equivalent USERMOVE |
| - | - |
| **TAILS1** | **USERMOVE U**_n_ **E0 P2 N3 A1A7 B1B7 S75S75 H1** |
| **TAILS2** | **USERMOVE U**_n_ **E0 P2 N5 A2A6 B2B6 S25S25 H1** |
| **TAILS3** | **USERMOVE U**_n_ **E0 P2 N5 A2A6 B2B6 S33S33 H1** |
| **TAILFA** | **USERMOVE U**_n_ **E130 P2 N10 A8A0 B8B0 S34S34 H1** |
| **TAILSH** | **USERMOVE U**_n_ **E130 P2 N20 A2A6 B2B6 S15S15 H1** |
| **TAILHA** | **USERMOVE U**_n_ **E130 P4 N10 A4A8A8A8 B0B0B2B0 S14S14S14S14 H1** |
| **TAILER** | **USERMOVE U**_n_ **E130 P2 N1 A1A1 B7B7 S60S100 H1** |
| **TAILEP** | **USERMOVE U**_n_ **E130 P2 N10 A8A0 B8B0 S24S24 H1** |
| **TAILT1** | **USERMOVE U**_n_ **E130 P5 N15 A7A8A8A8A8 B0B0B1B0B0 S3S3S3S3S3 H1** |
| **TAILT2** | **USERMOVE U**_n_ **E130 P2 N15 A3A8 B1B0 S15S15 H1** |
| **TAILET** | **USERMOVE U**_n_ **E0 P4 N20 A3A3A7A7 B5B5B2B2 S13S1S13S1 H1** |

### Example 2 – Test Servos

Moves servos in steps of 90° every 2 seconds; Servo 2 is delayed by 90°.

**USERMOVE U2P4N3 A0A4A8A4 B4B8B4B0 S100S100S100S100**

> **U2** Store into user preset 2  
> **P4** The move consists of 4 points  
> **N3** Repeat the sequence 3 times  
> **A0A4A8A4** Move servo1 90° at a time, starting from 0°  
> **B4B8B4B0** Move servo2 90° at a time, starting from 90°  
> **S100S100S100S100** Each position is held for 100 * 20 ms = 2 s  

## USERLEDS Examples

### Example 1 – Beacon (same as the `LEDBEA` command)

The Glow Tip LEDs light up for 100 ms every 2 s.

**USERLEDS U1 P2 N5 A8A0 S5S95**

> **U1** Store into user preset 1  
> **P2** The pattern consists of 2 brightness points  
> **N5** Repeat pattern 5 times  
> **A8A0** Start at full brightness, then turn off  
> **S5S95** On for 5 * 20 ms = 100 ms; off for 95 * 20ms = 1.9 s  

### Example 2 – Fade in/out (similar to `LEDTRI`)

The Glow Tip LEDs light up slowly, then dim until completely off; this is repeated 3 times.

**USERLEDS U2 P2 N3 A0A8 L100L100**

> **U2** Store into user preset 2  
> **P2** The pattern consists of 2 brightness points  
> **N3** Repeat pattern 3 times  
> **A0A8** Start off, finish at full brightness  
> **L100L100** Each brightness point is reached in 100 * 20 ms = 2 s

## Autonomous Mode

Defines a sequence of random moves, selected from any of three groups as below; interval between moves varies randomly
from T1 to T2.

**AUTOMODE G\<n\>\[G\<n\>\[G\<n\>\]\] T\<nnn\>T\<nnn\>T\<nnn\>**

The tail will select a random move from the specified group(s), pausing for a random number of seconds between each move (min and max specified by the first and second `T` parameter, respectively). The tail will stop completely after the time passed by the 3rd `T` parameter.

Autonomous Mode is ended (after completing any ongoing move) if a BLE connection is made.

| Group | Move Group Name | Move List |
| ----- | --------------- | --------- |
| 1 | Calm and Relaxed | Slow Wag 1, Slow Wag 2, Slow Wag 3 |
| 2 | Fast and Excited | Fast Wag, Short Wag, Happy Wag, Erect |
| 3 | Frustrated and Tense | Tremble 1, Tremble 2, Tremble Erect, High Wag |

The parameter order is not important, except that the three `T` parameters are interpreted in the order specified below.

| Prefix | Parameter Type | Range of Values |
| ------ | -------------- | --------------- |
| **G** | Move Group (see table above) | 1 ... 3 |
| **T1** | Minimum random pause between moves in 1-second increments | 1 ... 240 (1 s ... 4 min) |
| **T2** | Maximum random pause between moves in 1-second increments | 1 ... 240 (1 s ... 4 min) |
| **T3** | Total duration in 15-second increments | 1 ... 240 (15 s ... 60 min); 251 ... 254 are reserved, see No-Phone Mode, below) |

**STOPAUTO**

`STOPAUTO` will abort the current Autonomous Mode after completing any ongoing move.

### iOS Casual Mode

Because the CRUMPET application cannot (practically) manage the tail while the application is in the background, the application uses the `AUTOMODE` command to have the tail emulate the Casual Mode behavior on-board the tail:

**AUTOMODE G1 T15 T100 T240**

Note that the `G` and the first two `T` parameters will depend on the selections made in the app.

### AUTOMODE Example

**AUTOMODE T15T60T240 G1G2**

> **T15** 15-second minimum random pause between moves  
> **T60** 60-second (1 minute) maximum random pause between moves  
> **T240** 240-second (4 minutes) total duration of Autonomous Mode  
> **G1G2** Randomly select a move from groups 1 and 2  

## No-phone Mode

No-phone mode is a feature exclusive of MiTail firmware 4.0.0 or greater.

**AUTOMODE G\<n\>\[G\<n\>\[G\<n\>\]\] T\<nnn\>T\<nnn\>T\<251 ... 254\>**

No-phone Mode (NPM) will cause the tail to delay one to four minutes (based on the setting of the third `T` parameter of 25**1** through 25**4**) to wait for a BLE connection. If no BLE connection is made during that time, the tail will select a random move from the specified group(s), pausing for a random number of seconds between each move (min and max specified by the first and second `T` parameter, respectively).

No-phone Mode is suspended (after completing any ongoing move) if a BLE connection is made. It will resume after BLE is disconnected.

**STOPNPM**

Stops No-phone mode and disables it in NVS configuration.
