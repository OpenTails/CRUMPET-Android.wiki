## Difference between EG v1 and v2

The main difference between EarGear v1 and v2  is that v2 has no tilt servos, reducing the physical size of the gear significantly. This was done primarily to make the ears more versatile when dressing them. It also improves battery life and weight. All parts are now injection molded, and the microcontroller has been changed, requiring no external controller unit.

Command list for **Ear Gear v2**

Each system command generates a specific unique response.

## Device Advertisement

Device name is "`EG2`".
There is / should be a battery characteristic too.

## Ear Moves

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
| **MICBAL** | See Listen Mode, below. |
| **MICSWAP** | See Listen Mode, below. |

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

## Why do we have iOS specific modes?

iOS doesn't like processes running in the background, when the app is minimized. So that wearers can continue to enjoy their gear in this situation, we ask EarGear to start, run and stop special modes until the app is foregrounded again. Android does not have this issue and can continue to talk to the gear via its service, even when backgrounded. For both iOS only modes to work, a table of moves needs to be created in EarGear. These moves are below

## Moves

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

For iOS, with triggered moves. 6 second moving cycle (3 s twisted + 3 s at home). Will trigger moves marked for Listening so they correspond with the sound direction.

**LISTEN FULL**

Verbose mode, no moves triggered. Update every 0.3 seconds. Negative values are right mic, positive values are left mic.

**ENDLISTEN**

Stop Listen Mode, returns "`LISTEN OFF`".

**MICBAL**

Execute in a quiet room to re-baseline the microphone noise floor. Value stored in flash.

**MICSWAP**

Swaps L and R microphones.

NOTES

We need some "on ear" moves to call up for NFM, iOS Casual mode and iOS Listen mode. And some of these moves will be marked for listening mode, to correspond with left or right sounds.
We need some speed control a la Grue Smoothing.
We need to explore OTA updates, although this may be silly.
If not, firmware upgrades using USB. Please check the existing source. Much of this is already there.
