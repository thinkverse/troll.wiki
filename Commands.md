# commands

## /troll
arguments:
- type
- player

### types
***
#### slap
arguments:
- player - playername
- **strength** -  represented by an integer from 1 to 10, based on damage, 1 = 1/2 hearts.
#### fling
arguments:
- player - playername
#### blind
arguments:
- player - playername
- **duration** - integer representing seconds, e.g. 2 = 2 seconds.
#### fling
arguments:
- player - playername
#### smite
arguments:
- player - playername
- **damage** - boolean representing if lightning should damage target.
- - default: true
- - permission: troll.smite.damage
#### reload
arguments:
- player - playername
permission:
- troll.admin