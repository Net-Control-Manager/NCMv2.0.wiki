The command terminal is a new feature introduced in NCM v2 that can significantly improve logging efficiency for power users.  The command terminal functions like the command terminal on a server or computer:  You enter a command you want to execute, the entity (callsign) you want to execute the command against, and then include any flags or parameters, and then hit ENTER.

The command terminal also makes it easier to use NCM in the field without a mouse, since almost every function within the Net Dashboard can be accessed via the command terminal.

Below is a reference of all the commands available to you.
***
***
# Command Structure

All terminal commands use the following structure:

`COMMAND [CALLSIGN] [<FLAGS>] [<PARAMETERS>] `

For example, here's a command to check KF0JQH into the net: `checkin kf0jqh`.
Here's a command to assign KF0JQH the role of "Logger": `role kf0jqh log`.
Here's a command to add a W3W location to KF0JQH and use a flag to bypass the location verification dialog: 
`w3w kf0jqh -nv home.mint.loaded`.

A few notes on command structure:
- All commands are 100% case-INsensitive.  Capitalization is completely ignored in the command terminal.
- Flags can be placed before or after the Parameters.  This document standardizes the flags before the parameters for readability, but the command terminal but doesn't care where you put the flags.
- Contrary to other terminals you may be familiar with, parameters with spaces do NOT require quotes or escape strings.  NCM will intelligently interpret your parameters, even with spaces in them.

A few additional notes from the developers:
- There are some features that we have purposefully excluded from the command terminal (for example, creating a subnet).  The command terminal is intended to be quick and easy, and require very little memorization to use.  Adding more involved processes (like creating a subnet) would defeat that purpose.  Besides, we assume that if your event/incident is large enough to require subnets (or other more involved processes), you probably have enough staffing to take an extra 10 seconds and click a few buttons.
***
***
# How to Activate the Command Terminal

**Option 1: Click on the Command Terminal**  
Easy enough.

**Option 2:  Hit `/` on your keyboard**  
The `/` keyboard will open up the command terminal from anywhere on the Net Dashboard (as long as you aren't already in a text field, of course).

The primary purpose of the command terminal is the speed up mouse-free operations, so  the `/` allows you to jump to the terminal without a mouse.


***
***
# Station Commands

## Basic Net Actions

### Check-In
**Command:** `checkin`  
**Shortcuts:** `ci` / `+`  

**Usage Example:** `checkin kf0jqh` / `ci kf0jqh` / `+kf0jqh`

### Check-Out
**Command:** `checkout`  
**Shortcuts:** `co` / `-`

**Usage Example:** `checkout kf0jqh` / `co kf0jqh` / `-kf0jqh`

### Set Comment
**Command:** `comment`  
**Shortcuts:** `#`  
**Parameters:** `<comment>`

>`<comment>` Options:
>- Enter a comment for the station

**Usage Example:** `comment kf0jqh Needs water bottles at Checkpoint 3` / `#kf0jqh Rotating lowering at 435 & Metcalf`

### Set Role
**Command:** `role`  
**Shortcuts:** _-None-_  
**Parameters:** `<role>`

>`<role>` Options:
>- `prm` (Primary NCO)
>- `2nd` (Secondary NCO)
>- `log` (Logger)
>- `lsn` (Liaison)
>- `em` (Emergency Manager)
>- `pio` (Public Information Office)
>- `relay` (Net Relay Station)
>- `capt` (Captain)
>- `sec` ([Custom Use])
>- `cmd` ([Custom Use])
>- `tl` ([Custom Use])

**Usage Example:** `role kf0jqh prm`

### Set Mode
**Command:** `mode`  
**Shortcuts:** _-None-_  
**Parameters:** `<mode>`

>`<mode>` Options:
>- `voice` (Voice)
>- `digital` (Digital)
>- `vd` (Both Voice & Digital)
>- `cw` (Morse Code)
>- `mobile` (Mobile)
>- `ht` (Handheld)
>- `dstar` (D-Star)
>- `echolink` (EchoLink)
>- `fsq` (FSQ or FSQCall)
>- `winlink` (Winlink or PAT)
>- `dmr` (Digital Voice)

**Usage Example:** `mode kf0jqh winlink`

### Set Status
**Command:** `status`  
**Shortcuts:** `stat` / `!`  
**Parameters:** `<status>`

>`<status>` Options:
>- `in` (Checked In & Available)
>- `out` (Checked Out of net)
>- `inout` (Checked In & Immediately Back Out)
>- `brb` (Be Right Back)
>- `missing` (Missing / Failed to respond to PAR Check)
>- `enroute` (En Route to a location)
>- `assigned` (Assigned to something [NCS discretion])
>- `moved` (Moved somewhere [NCS discretion])
>- `leave` (Requested to leave, but hasn't officially checked out yet)

**Usage Example:** `status kf0jqh missing` / `!kf0jqh brb`

### Set Traffic
**Command:** `traffic`  
**Shortcuts:** `trf`  
**Parameters:** `<traffic>`

>`<traffic>` Options:
>- `ann` / `announcement`
>- `bulletin`
>- `comment`
>- `emer` / `emergency` 
>- `pri` / `priority`
>- `q` / `question`
>- `resolved`
>- `routine`
>- `stby` / `standby`
>- `sent`
>- `t` / `traffic`

**Usage Example:** `traffic kf0jqh question` / `trf kf0jqh emer`

### Set Tactical Callsign
**Command:** `tactical`  
**Shortcuts:** `tac`  
**Parameters:** `<tactical>`

>`<tactical>` Options:
>- Enter the station's desired tactical callsign

**Usage Example:** `tactical kf0jqh JQH` / `tac kf0jqh JQH`

***
## Station Location Actions

_Note:  W3W, APRS Call, Address, & Lat/Long commands can be shortcutted with the `@` symbol. 
NCM will automatically detect which location method you have entered and will update the station accordingly._

### Set W3W
**Command:** `w3w`  
**Shortcuts:** `@`   
**Parameters:** `<w3w>`

> `<w3w>` Options:
> - Enter a valid What3Words address (eg: ///home.mint.loaded).  You can enter the address WITH or WITHOUT the 
> three slashes.

**Flags:** `-nv (No Verification)`

> `<-nv>`:
> Do NOT show a verification popup to make sure the W3W you entered matches where you expect the station to be located


**Usage Example:** `w3w kf0jqh home.mint.loaded` / `@kf0jqh -nv home.mint.loaded` / `w3w kf0jqh ///home.mint.loaded`

### Set APRS Call
**Command:** `aprs`  
**Shortcuts:** `@`   
**Parameters:** `<aprsCall>`

> `<aprsCall>` Options:
> - Enter the station's APRS Callsign.

**Usage Example:** `w3w kf0jqh kf0jqh-10` / `@kf0jqh kf0jqh-10`

_NOTE: Setting the APRS Call will set the station's APRS callsign in NCM and make an initial location request to update the station location.
However, this is a ONE-TIME request; the station location will NOT continue to auto-update, even if the station is still beaconing
APRS.  In order to update the APRS location, you must run the "Update APRS Location" command below whenever
you want their updated location._

### Update APRS Location
**Command:** `aprs`  
**Shortcuts:** `@`   
**Parameters:** _-NONE-_

**Usage Example:** `aprs kf0jqh` / `@kf0jqh`

### Update Lat/Long
**Command:** `latlong`  
**Shortcuts:** `@`   
**Parameters:** `<latLong>`

> `<latLong>` Options:
> - Enter the station's latitude & longitude in decimal format (use signed decimals, NOT N/S/E/W).
> - A comma between the latitude & longitude is optional.
> 
> Note:  Four (4) decimal places (eg: 39.0771) gives an accuracy of ~11m, which aligns with W3W's precision.  NCM will ignore any decimal places beyond 6 (eg: 39.077135), 
> since we assume that NCM doesn't need to track anything more precisely than ±10cm. 

**Usage Example:** `latlong kf0jqh 39.07713, -94.33208` / `@kf0jqh 39.07713 -94.33208`

### Update Station Address
**Command:** `address`  
**Shortcuts:** `@` / `addr`   
**Parameters:** `<address>`

> `<address>` Options:
> - Enter the station's address (no quotes necessary).
> 
> WARNING:  This command is intended as a last-resort option when more precise location methods are not available and locations 
> must be provided quickly for emergency services. NCM will assume the city/state is the same as the 
> station's previously-provided location [since you always keep your stations' locations up to date, right? :) ].  USE CAUTION
> WHEN USING THIS COMMAND, BECAUSE IT WILL NOT STOP YOU FROM ENTERING BAD ADDRESSES.

**Usage Example:** `addr kf0jqh 1600 Pennsylvania Ave` / `@kf0jqh 1600 Pennsylvania Ave`

### Update Station City
**Command:** `city`  
**Shortcuts:** _-None-_  
**Parameters:** `<city>`

> `<address>` Options:
> - Enter the station's city.
>
> NOTE:  It is recommended to use one of the precise-location methods (W3W, APRS, LatLong, Address).  You can update this
> field by itself, but it will cause a de-sync with the station's precise location, and will be overwritten when/if the precise
> location is updated.

**Usage Example:** `city kf0jqh Kansas City`

### Update Station State
**Command:** `state`  
**Shortcuts:** _-None-_  
**Parameters:** `<state>`

> `<state>` Options:
> - Enter the station's state.
>
> NOTE:  It is recommended to use one of the precise-location methods (W3W, APRS, LatLong, Address).  You can update this
> field by itself, but it will cause a de-sync with the station's precise location, and will be overwritten when/if the precise
> location is updated.

**Usage Example:** `state kf0jqh Missouri`

### Update Station County
**Command:** `county`  
**Shortcuts:** _-None-_  
**Parameters:** `<county>`

> `<county>` Options:
> - Enter the station's county WITHOUT the word "County" after it.
>
> NOTE:  It is recommended to use one of the precise-location methods (W3W, APRS, LatLong, Address).  You can update this
> field by itself, but it will cause a de-sync with the station's precise location, and will be overwritten when/if the precise
> location is updated.

**Usage Example:** `county kf0jqh Jackson`

### Update Station District
**Command:** `district`  
**Shortcuts:** _-None-_  
**Parameters:** `<district>`

> `<district>` Options:
> - Enter the station's district.
>
> NOTE:  It is recommended to use one of the precise-location methods (W3W, APRS, LatLong, Address).  You can update this
> field by itself, but it will cause a de-sync with the station's precise location, and will be overwritten when/if the precise
> location is updated.

**Usage Example:** `district kf0jqh Kisumu`

### Update Country
**Command:** `country`  
**Shortcuts:** _-None-_  
**Parameters:** `<country>`

> `<country>` Options:
> - Enter the station's country.
>
> NOTE:  It is recommended to use one of the precise-location methods (W3W, APRS, LatLong, Address).  You can update this
> field by itself, but it will cause a de-sync with the station's precise location, and will be overwritten when/if the precise
> location is updated.

**Usage Example:** `country kf0jqh USA` / `country kf0jqh French Polynesia`

### Update Grid
**Command:** `grid`  
**Shortcuts:** _-None-_  
**Parameters:** `<grid>`

> `<grid>` Options:
> - Enter the station's grid square.
>
> NOTE: If you update a station's grid square, their precise location will be updated to the center of that grid square.
> This may be undesirable for certain use cases, in which case it is advisable to use precise-location methods INSTEAD OF
> manually updating stations' grid squares.

**Usage Example:** `grid kf0jqh EN81wl`

***

## Incident Logistics Actions

### Update Team
**Command:** `team`  
**Shortcuts:** _-None-_  
**Parameters:** `<team>`

> `<team>` Options:
> - Enter the station's team.  This is a free-form field available for custom use.

**Usage Example:** `team kf0jqh Lost Child` / `team kf0jqh RIT2`

### Update Facility
**Command:** `facility`  
**Shortcuts:** _-None-_  
**Parameters:** `<facility>`

> `<facility>` Options:
> - Enter the station's facility.  This is a free-form field available for custom use.
> 
> _One potential use case for this field could be to assign units to a specific zone at an event, instead of tracking zone assignments in the Comments field._

**Usage Example:** `facility kf0jqh West` / `fac kf0jqh Command Post`

### Update Band
**Command:** `band`  
**Shortcuts:** _-None-_  
**Parameters:** `[<oldBand>] <newBand>`

> `<newBand>` Options:
> - Enter the station's new radio band.
> 
> **NOTE FOR USERS WITH "Multi-Band Net" ENABLED:**  
> If you have "Multi-Band Net" enabled and the station you are updating already has multiple station entries, you must provide the `<oldBand>` so 
> NCM knows which entry you are trying to update.
> 
> If you attempt to enter a new band in this situation WITHOUT providing the `<oldBand>`, a NEW station entry will be
> created.

**Usage Example:** `band kf0jqh 70cm` / `band kf0jqh 80m 6m`

### Update On-Site Status
**Command:** `onsite`  
**Shortcuts:** _-None-_  
**Parameters:** `<onSite>`

> `<onSite>` Options:
> - Enter the station's on-site status.  This is a free-form field available for custom use.

**Usage Example:** `onsite kf0jqh arrived` / `onsite kf0jqh Checkpoint 3` / `onsite kf0jqh available`

***
***

# Net Details / Status

### Open Edit Net Dialog
**Command:** `edit`

**Usage Example:** `edit`

### Set Announcement
**Command:** `announce`  
**Shortcuts:** _-None-_  
**Parameters:** `<announcement>`

> `<announcement>` Options:
> - Enter a net announcement.  This will ADD an announcement to the net, unless you use the `-r` flag to replace the existing announcement.

**Flags:** `-r (Replace)`

> `<-r>`:
> Replace the existing announcement with the new announcement you're entering.  Without this flag, entering an accouncement ADDS another announcement to the net.

**Usage Example:** `announce SEVERE WX NET - Please call KC0SKY with weather reports` / `announce -r Net will close at 18:30 CDT.`

### Set Net Operator
**Command:** `operator`  
**Shortcuts:** `op`  
**Parameters:** _-None-_

**Flags:** `-full (Full Access)` , `-details (Edit Net Details)`, `-stations (Edit Stations)`

**Usage Example:** `operator kf0jqh -full` / `op ak0sk -details`

***
***

# Net Dashboard Navigation

### Navigate to Activate Stations Pane
**Command:** `stations`

**Usage Example:** `stations`

### Navigate to Timeline Pane
**Command:** `timeline`

**Usage Example:** `timeline`

### Navigate to Map Pane
**Command:** `map`

**Usage Example:** `map`

### Navigate to Weather Pane
**Command:** `weather`

**Usage Example:** `weather`

### Navigate to Net Information Pane
**Command:** `info`

**Usage Example:** `info`