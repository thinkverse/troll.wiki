# Permissions
Permission nodes to use with troll plugin.
## note
Nodes might change behavior towards release.
### Nodes
#### `troll.use`
- description: Allow use of troll command.
- default: true
#### `troll.bypass.{type}`
- description: Bypass specific troll commands.
- default: false
#### `troll.bypass.*`
- description: Bypass all troll commands.
- default: false
#### `troll.admin`
- description: Allow use of troll admin commands.
- default: op
#### `troll.*`
- description: Troll wildcard permission.
- default: op
- children:
 - - **troll.use: true**