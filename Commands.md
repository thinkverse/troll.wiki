# commands

### /troll {type} {player} *optional*
### types
***
#### slap
- player - playername
- **strength** -  represented by an integer from 1 to 10, based on damage, 1 = 1/2 hearts.
#### fling
- player - playername
#### blind
- player - playername
- **duration** - integer representing seconds, e.g. 2 = 2 seconds.
#### fling
- player - playername
#### smite
- player - playername
- **damage** - boolean representing if lightning should damage target.
- - default: true
- - permission: **troll.smite.damage**
#### reload
- player - playername
- permission:
- - **troll.admin**