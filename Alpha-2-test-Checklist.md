Key: 
❗ is for issues that we aren't planning on shipping and are known to not be working. Each of these should have an issue link associated. 
🐛 is for a known bug that we still need to fix prior to getting this release out the door. Should also link out to issues created. 
🚢 is for an issue whose bug as been squashed. Ship it!

#Keyboard Shortcuts

## Browsing: 

### Navigation
- [x] Arrow keys pan the map `↓, ↑, ←, →`
- [x] `⌥` + Arrow keys pan the map more
- [x] `+` and `-` keys zoom in and out
- [x] `⌥ -` and `⌥ +` zoom the map more
- [x] `L` zooms to location

### Display Options

- [x] `B` Toggles the imagery pane
- [x] `⌘+B` switches to last background
- [x] `,` switches to previous background in list
- [x] `.` switches to next background in list 
- [x] `F` toggles the map data pane
- [x] `I` toggles the validation issues pane
- [x] `P` Toggles the user preferences pane
- [x] `⌃Ctrl + ⌘Cmd + F` or `F11` switch to full screen mode
- [x] `` ` `` key or `²` toggles the sidebar
- [x] `W` toggles wireframe mode
- [x] `⌥ W` toggles OSM data on/off
- [x] `/` toggles the minimap on/off
- [ ] ❗ `g` highlights unsaved edits [#509](https://github.com/facebookincubator/RapiD/issues/509) 
- [x] `Shift + R` Toggles rapid features on/off

### Help 
- [x] `H` toggles help
- [x] `?` toggles keyboard shortcuts

### Selecting Features
- [x] l-click, tap, or space selects a feature
- [ ] 🚢 shift + l-click selects multiple ~[#530](https://github.com/facebookincubator/RapiD/issues/530)~ FIXED!
- [ ] ❗  shift+ l-click + drag draws a lasso selection around features [#531](https://github.com/facebookincubator/RapiD/issues/531)
- [x] `⌘ F` finds features matching search text

### With features selected
- [ ] 🐛 Right-click or long press or menu button (space bar) toggles the edit menu [#516](https://github.com/facebookincubator/RapiD/issues/516)
- [x] `Z` zooms to the selected features

### With node selected
- [x] `[` or `↖ PgUp` jump to previous node
- [x] `]` or `↘ PgDown` jump to next node
- [x] `{` or `⇞ Home` jump to first node
- [x] `}` or `⇟ End` jump to last node
- [x] `⌘ ↑` selects parent way
- [ ] 🐛 `\` or `Pause` switches parent way [#517](https://github.com/facebookincubator/RapiD/issues/517)

### With Way Selected
- [x] 🚢  `⌘ ↓` selects child nodes ~[#530](https://github.com/facebookincubator/RapiD/issues/530)~ FIXED!

## Editing

### Drawing
- [x] `1` Add Point mode
- [x] 🚢  `2` Add Line mode ~[#518](https://github.com/facebookincubator/RapiD/issues/518)~ FIXED!
- [ ] 🐛  `3` Add Area mode [#519](https://github.com/facebookincubator/RapiD/issues/519)
- [ ] 🐛  `N` Add Note mode [#520](https://github.com/facebookincubator/RapiD/issues/520), 
- [ ] 🐛  l-click, tap, or `Spacebar` should add a point or note while in this mode [#521](https://github.com/facebookincubator/RapiD/issues/521)
- [x] `⌥ Option` holding should disable point snapping 
- [x] ` ↵Return or ⎋Esc` should finish drawing a line or area

### Commands
- [x] `⌘ Cmd + C` copies selected feature
- [ ] :bug: `⌘ Cmd + V` pastes selected feature [#523](https://github.com/facebookincubator/RapiD/issues/523)
- [x] `⌘ Cmd + Z` Undoes last edit
- [x] `⌘ Cmd + ⇧ Shift + Z` Redoes last edit
- [x] `⌘ Cmd + S` saves changes to OSM

### RapiD AI-Assist
- [x] `A` 🚢  adds the selected rapid feature ~[#522](https://github.com/facebookincubator/RapiD/issues/522)~ FIXED!
- [x] `D` 🚢  ignores the selected feature ~[#522](https://github.com/facebookincubator/RapiD/issues/522)~ FIXED!

### Operations
- [x] `A` continues a line at the selected endpoint
- [x] `C` 🚢 combines (merges) selected features ~(Can't multi-select because of [#530](https://github.com/facebookincubator/RapiD/issues/530)~ FIXED!
- [x] `D` 🚢 disconnects the selected features ~(Can't disconnect because of [#530](https://github.com/facebookincubator/RapiD/issues/530) )~ FIXED!
- [x] `E` 🚢 extracts a point from a feature ~(Can't extract because that selects multiple [#530](https://github.com/facebookincubator/RapiD/issues/530) )~ FIXED!
- [x] `X` 🚢 splits features at the selected points ~(Can't split because that selects both split way segments [#530](https://github.com/facebookincubator/RapiD/issues/530) )~ FIXED!
- [x] `v` reverses the selected features
- [x] 🐛 `m` moves the selected features [#524](https://github.com/facebookincubator/RapiD/issues/524)
- [ ] 🐛 `⇧Shift` + `↓, ↑, ←, →` nudge the feature by a small amount [#525](https://github.com/facebookincubator/RapiD/issues/525)
- [ ] 🐛 `⌥Option ⇧Shift` + `↓, ↑, ←, →` nudge the feature by a lot [#525](https://github.com/facebookincubator/RapiD/issues/525)
- [ ] 🐛 `⇧Shift` + `+` or `-` scales the feature [#526](https://github.com/facebookincubator/RapiD/issues/526)
- [ ] 🐛 `⌥Option⇧Shift` + `+` or `-` scales the feature [#526](https://github.com/facebookincubator/RapiD/issues/526)
- [x] `R` rotates the selected features
- [x] `Q` squares the corners of a line or area
- [x] `S` straightens the line or group of points
- [x] `O` circularizes a closed line or area
- [x] `T` flips features across the long axis
- [x] `Y flips features across the shorter axis
- [x] `⌘Cmd + ⌫Delete` deletes the selected feature
- [x] 🚢  `⇧Shift + C` cycles the road tag preset for a way ~[#527](https://github.com/facebookincubator/RapiD/issues/527)~ FIXED!

## Tools

### Information
- [x] `⌘Cmd + I` Toggles all information panels
- [x] `⌘Cmd + ⇧Shift + B` Toggles Background panel
- [x] `⌘Cmd + ⇧Shift + H` Toggles History panel
- [x] `⌘Cmd + ⇧Shift + L` Toggles Location panel
- [x] `⌘Cmd + ⇧Shift + M` Toggles Measurement panel
