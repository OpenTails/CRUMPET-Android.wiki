## Differences between EG v1 and v2

The main difference between EarGear v1 and v2  is that v2 has no tilt servos, reducing the physical size of the gear significantly. This was done primarily to make the ears more versatile when dressing them. It also improves battery life and weight. All parts are now injection molded, and the microcontroller has been changed, requiring no external controller unit. Also, despite there being 2 mics on the PCB, EG2 does not do analysis of sound direction at this time.

## Power button

A press of 3 seconds shuts down EarGear

## Device Advertisement

Device name is "`EG2`".
There is a battery characteristic too.

## Ear Moves

Command list for **EarGear v2**

Each system command generates a specific unique response.

Each move command sent is `<COMMAND>` plus angle. It gets the same command returned from the ears with `<COMMAND> <VALUE> BEGIN`. When the move is done, `<COMMAND> <VALUE> END`. HOME defaults to 90 degrees.

All move commands sent with values outside ranges will be forced within range. Commands sent during a move will return "`BUSY`".

|   |   |
| - | - |
| **EARHOME** |	Move servos to their **HOME** position |
| **LETWIST** | **LE**ft **TWIST** |
| **RITWIST** | **RI**ght **TWIST** |
| **BOTWIST** | **BO**th **TWIST** |
| **DSSP** | Followed by four values to send to all servos at once (e.g. "`DSSP aaa bbb ccc ddd`" where a = LETWIST, b = RITWIST, c = LETILT, d = RITILT). All four parameters must be sent. |
| **CASUAL MODE** | See Casual Mode, below. |
| **ENDCASUAL** | See Casual Mode, below. |
| **LISTEN IOS** | See Listen Mode, below. |
| **LISTEN FULL** | See Listen Mode, below. |
| **ENDLISTEN** | **END LISTEN** Mode. Returns "`LISTEN OFF`". |
| **MICBAL** | See Listen Mode, below |
| **TILTMODE** | Start Tilt Mode, below |
| **ENDTILTMODE** | End Tilt Mode, below |
| **SPEED FAST** | See Speed control, below |
| **SPEED SLOW** | See Speed control, below |
| **SPEED SAVE** | See Speed control, below |
| **SPEED LOAD** | See Speed control, below |

## Other Commands

|   |   |
| - | - |
| **BATT** | Returns the integer value of the battery percentage (e.g. "61"). |
| **LTLIM** | **L**eft **T**wist **LIM**it. See Home and Limits, below. |
| **RTLIM** | **R**ight **T**wist **LIM**it. See Home and Limits, below. |  
| **PING** | Keepalive heartbeat (from application). Returns "OK". |
| **SET** | Set current servo position as Home. |
| **SHUTDOWN** | Switches off the unit (will lose the BLE connection). |
| **VER** | Returns `VER` plus firmware version. |

## No Phone Mode

No Phone Mode starts immediately when EarGear is powered on. In this mode, both tilt sensing and sound sensing (iOS versions) are live. It is ended when the power goes off or a connection is made to the app. The blue LED blinks to indicate it is in No Phone Mode.

EarGear will power off after 5 minutes of inactivity in No Phone Mode.

## Why do we have iOS specific modes?

iOS doesn't like processes running in the background, when the app is minimized. So that wearers can continue to enjoy their gear in this situation, we ask EarGear to start, run and stop special modes until the app is foregrounded again. Android does not have this issue and can continue to talk to the gear via its service, even when backgrounded. For both iOS only modes to work, a table of moves needs to be created in EarGear. These moves are below

## Internal Moves

"HeadTiltL" : "RITWIST 20, pause 1 second, EarHome"  
"HeadTiltR" : "LETWIST 20, pause 1 second, EarHome"
"Sound" : "BOTWIST 30, pause 1 second, EarHome"

## iOS Casual Mode

**CASUAL MODE T\<n\>T\<nn\>**

The Ears will select a random move from the move library, pausing for a random number of seconds between each move (min and max specified by the first and second `T` parameter, respectively).

**ENDCASUAL**

`ENDCASUAL` will abort the current Casual Mode after completing any ongoing move.

## Home and Limits

**LTLIM**  
**RTLIM**  
**LILIM**  
**RILIM**  

Without parameters, the above will return current low and high limits for corresponding servo. Acceptable limits are from 1 to 180 degrees.

**SET** saves the current positions of the servos as HOME position

**LTLIM \<xxx\> \<yyy\>**  
**RTLIM \<xxx\> \<yyy\>**  
**LILIM \<xxx\> \<yyy\>**  
**RILIM \<xxx\> \<yyy\>**  

Where _xxx_ and _yyy_ are low and high limits, respectively. Servos have limits set in firmware (25 to 160). Values outside this range are forced to the nearest maximum or minimum.

## Auto Sleep

Ears sleep after 120 seconds (3 minutes) of inactivity. Power-off after 300 seconds (5 minutes) of inactivity.
Note: Switching Listening Mode on suspends timers until listening mode off is triggered.

## Battery

Battery notifications are automatically sent every 5 percent. The `BATT` terminal command returns the numeric percentage. You can monitor the separate battery characteristic for 5 nice slices.

## Listen Mode

**LISTEN iOS**

In this mode, once a sound is detected, the firmware will autotrigger a move from the internal list.

**LISTEN FULL**

In this mode, no moves are triggered. Firmware responds with "LISTENFULL BANG" allowing the app to decide what move to send.

**ENDLISTEN**

Stop Listen Mode, returns "`LISTEN OFF`".

## SPEED CONTROL

EarGear has a global speed control.
SPEED SLOW is the default speed for all moves. There is a second faster mode, switched on by sending "SPEED FAST" 
When sent, all moves change to that to a faster speed. 
Its a toggle and once changed, all moves after are at the new speed.
SPEED SAVE writes the value to NVM
"SPEED SLOW" - response "SLOW ON"
"SPEED FAST" - response "FAST ON"
"SPEED SAVE" - response "SPEED SAVED"

SPEED LOAD will revert back to what is written in NVM.
Please note that inbuilt sound reactive moves are always SPEED FAST

## Tilt Mode

**TILT MODE**


TILTMODE START
returns TILTMODE ON

ENDTILTMODE
returns TILTMODE OFF

ears detect a tilt in one of the directions and send

TILT LEFT
TILT RIGHT
TILT FORWARD
TILT BACKWARD
TILT SHAKE

When the device starts up, it reads a number of accelerometer values over 5 seconds and averages them to be the "stable" tilt. After that, a tilt of 20 degrees either way causes a tilt / movement.

**NOTES**

We need some speed control a la Grue Smoothing and some speed choices, to avoid constant "twitch."
We need to explore OTA updates
