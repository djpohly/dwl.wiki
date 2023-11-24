## Submitting patches
As with dwm, community patch contributions are heartily welcomed! If you have a customization that others may appreciate, or a useful enhancement which doesn't quite fit into the trim-and-tidy philosophy of dwl, please post it here! Implement your modifications as a public GitHub branch (multiple commits are OK), then create a new page on the wiki using this example (you can add or remove sections as you like):
```markdown
### Description
Insert a short summary of changes that your patch implements.

### Download
- [yyyy-mm-dd](https://github.com/djpohly/dwl/compare/main...YOURUSERNAME:BRANCH.patch)

### Authors
- [Your Name](https://github.com/YOURUSERNAME)
```
Then add your patch to the appropriate section in the list below and to the sidebar like so: 
```markdown
* [PATCHNAME](https://github.com/djpohly/dwl/wiki/PATCHNAME)
``` 
Please ensure that the only changes in that branch are those needed for the patch; do not include multiple patches, personal changes to config.h, etc.

### Layouts
* [bottomstack](https://github.com/djpohly/dwl/wiki/bottomstack)
* [centeredmaster](https://github.com/djpohly/dwl/wiki/centeredmaster)
* [column](https://github.com/djpohly/dwl/wiki/column-layout)
* [cyclelayouts](https://github.com/djpohly/dwl/wiki/cyclelayouts)
* [deck](https://github.com/djpohly/dwl/wiki/deck)
* [fibonacci](https://github.com/djpohly/dwl/wiki/fibonacci)
* [gaplessgrid](https://github.com/djpohly/dwl/wiki/gaplessgrid)
* [gridmode](https://github.com/djpohly/dwl/wiki/gridmode)
* [snail](https://github.com/djpohly/dwl/wiki/snail)
* [vertile](https://github.com/djpohly/dwl/wiki/vertile)

### Clients placement
* [alwayscenter](https://github.com/djpohly/dwl/wiki/alwayscenter)
* [attachabove](https://github.com/djpohly/dwl/wiki/attachabove)
* [attachbottom](https://github.com/djpohly/dwl/wiki/attachbottom)
* [attachtop](https://github.com/djpohly/dwl/wiki/attachtop)
* [masterOnRight](https://github.com/djpohly/dwl/wiki/masterOnRight)
* [restoretiling](https://github.com/djpohly/dwl/wiki/restoretiling)

### Clients & tags manipulation
* [centerterminal](https://github.com/djpohly/dwl/wiki/centerterminal)
* [cfacts](https://github.com/djpohly/dwl/wiki/cfacts)
* [focusmaster](https://github.com/djpohly/dwl/wiki/focusmaster)
* [focusdir](https://github.com/djpohly/dwl/wiki/focusdir)
* [movestack](https://github.com/djpohly/dwl/wiki/movestack)
* [movecenter](https://github.com/djpohly/dwl/wiki/movecenter)
* [moveresizekb](https://github.com/djpohly/dwl/wiki/moveresizekb)
* [move-stack-top](https://github.com/djpohly/dwl/wiki/move-stack-top)
* [pertag](https://github.com/djpohly/dwl/wiki/pertag)
* [push](https://github.com/djpohly/dwl/wiki/push)
* [rotatetags](https://github.com/djpohly/dwl/wiki/rotatetags)
* [shiftview](https://github.com/djpohly/dwl/wiki/shiftview)
* [singletagset](https://github.com/djpohly/dwl/wiki/singletagset)
* [sticky](https://github.com/djpohly/dwl/wiki/sticky)
* [swapandfocusdir](https://github.com/djpohly/dwl/wiki/swapandfocusdir)
* [title-change-urgent](https://github.com/djpohly/dwl/wiki/title%E2%80%90change%E2%80%90urgent)
* [zoomswap](https://github.com/djpohly/dwl/wiki/zoomswap)

### Rules
* [center](https://github.com/djpohly/dwl/wiki/center)
* [customfloat](https://github.com/djpohly/dwl/wiki/customfloat)
* [namedscratchpads](https://github.com/djpohly/dwl/wiki/namedscratchpads)
* [stickyrule](https://github.com/djpohly/dwl/wiki/stickyrule)
* [swallow](https://github.com/djpohly/dwl/wiki/swallow)
* [switchtotag](https://github.com/djpohly/dwl/wiki/switchtotag)
* [regexrules](https://github.com/djpohly/dwl/wiki/regexrules)

### Input
* [chainkeys](https://github.com/djpohly/dwl/wiki/chainkeys)
* [en-keycodes](https://github.com/djpohly/dwl/wiki/en-keycodes)
* [kblayout](https://github.com/djpohly/dwl/wiki/kblayout)
* [keychord](https://github.com/djpohly/dwl/wiki/keychord)
* [keycodes](https://github.com/djpohly/dwl/wiki/keycodes)
* [lockedkeys](https://github.com/djpohly/dwl/wiki/lockedkeys)
* [naturalscrolltrackpad](https://github.com/djpohly/dwl/wiki/naturalscrolltrackpad)
* [numlock](https://github.com/djpohly/dwl/wiki/numlock)
* [primary-sel-off](https://github.com/djpohly/dwl/wiki/Primary-Selection)
* [sway-pointer-constraints](https://github.com/djpohly/dwl/wiki/Sway-pointer-constraints)
* [toggleKbLayout](https://github.com/djpohly/dwl/wiki/toggleKbLayout)
* [toggleLayoutImmediately](https://github.com/djpohly/dwl/wiki/toggleLayoutImmediately)
* [virtualpointer](https://github.com/djpohly/dwl/wiki/virtualpointer)
* [XF86keysym](https://github.com/djpohly/dwl/wiki/XF86keysym)
* [pointerGesturesUnstableV1](https://github.com/djpohly/dwl/wiki/pointerGesturesUnstableV1)
* [modes](https://github.com/djpohly/dwl/wiki/modes)

### Cursor
* [cursortheme](https://github.com/djpohly/dwl/wiki/cursortheme)
* [cursorwarp](https://github.com/djpohly/dwl/wiki/cursorwarp)
* [dragmfact](https://github.com/djpohly/dwl/wiki/dragmfact)
* [hidecursor](https://github.com/djpohly/dwl/wiki/hidecursor)
* [mouse-follows-focus](https://github.com/djpohly/dwl/wiki/mouse-follows-focus)
* [nomousefocus](https://github.com/djpohly/dwl/wiki/nomousefocus)
* [relativemouseresize](https://github.com/djpohly/dwl/wiki/relativemouseresize)
* [unclutter](https://github.com/djpohly/dwl/wiki/unclutter)
* [xcursor](https://github.com/djpohly/dwl/wiki/xcursor)

### Monitor
* [autorotation](https://github.com/djpohly/dwl/wiki/autorotation)
* [fallback](https://github.com/djpohly/dwl/wiki/fallback)
* [focusMonPointer](https://github.com/djpohly/dwl/wiki/focusMonPointer)
* [monitorconfig](https://github.com/djpohly/dwl/wiki/monitorconfig)
* [right](https://github.com/djpohly/dwl/wiki/right)

### Other
* [alphafocus](https://github.com/djpohly/dwl/wiki/alphafocus)
* [autostart](https://github.com/djpohly/dwl/wiki/autostart)
* [clipboardipc](https://github.com/djpohly/dwl/wiki/clipboardipc)
* [clipboardManager](https://github.com/djpohly/dwl/wiki/clipboardManager)
* [drmLeaseManager](https://github.com/djpohly/dwl/wiki/DRMLeaseManager)
* [env](https://github.com/djpohly/dwl/wiki/env)
* [floatBorderColor](https://github.com/djpohly/dwl/wiki/floatBorderColor)
* [hideBehindFullscreen](https://github.com/djpohly/dwl/wiki/hideBehindFullscreen)
* [genericgaps](https://github.com/djpohly/dwl/wiki/genericgaps)
* [ipc](https://github.com/djpohly/dwl/wiki/ipc)
* [keyboardshortcutsinhibit](https://github.com/djpohly/dwl/wiki/keyboardshortcutsinhibit)
* [keymap](https://github.com/djpohly/dwl/wiki/keymap)
* [menu](https://github.com/djpohly/dwl/wiki/menu)
* [onlyquitonempty](https://github.com/djpohly/dwl/wiki/onlyquitonempty)
* [outputPowerManagement](https://github.com/djpohly/dwl/wiki/outputPowerManagement)
* [pointerConstraints](https://github.com/djpohly/dwl/wiki/pointerConstraints)
* [privilegeDrop](https://github.com/djpohly/dwl/wiki/privilegeDrop)
* [restartdwl](https://github.com/djpohly/dwl/wiki/restartdwl)
* [smartborders](https://github.com/djpohly/dwl/wiki/smartborders)
* [swaycompat](https://github.com/djpohly/dwl/wiki/swaycompat)
* [touchscreen](https://github.com/djpohly/dwl/wiki/touchscreen)
* [uselessgaps](https://github.com/djpohly/dwl/wiki/uselessgaps)
* [vanitygaps](https://github.com/djpohly/dwl/wiki/vanitygaps)
* [gestures](https://github.com/djpohly/dwl/wiki/gestures)

