Key: 
❗ is for issues that we aren't planning on shipping and are known to not be working. Each of these should have an issue link associated. 
🐛 is for a known bug that we still need to fix prior to getting this release out the door. Should also link out to issues created. 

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
- [ ] ❗  shift + l-click selects multiple [#505](https://github.com/facebookincubator/RapiD/issues/505)
- [ ] ❗  shift+ l-click + drag draws a lasso selection around features [#505](https://github.com/facebookincubator/RapiD/issues/505)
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
- [ ] ❗ `⌘ ↓` selects child nodes [#505](https://github.com/facebookincubator/RapiD/issues/505)

## Editing

### Drawing
- [x] `1` Add Point mode
- [ ] 🐛 `2` Add Line mode [#518](https://github.com/facebookincubator/RapiD/issues/518)
- [ ] 🐛  `3` Add Area mode [#519](https://github.com/facebookincubator/RapiD/issues/519)
- [ ] :bug: `N` Add Note mode [#520](https://github.com/facebookincubator/RapiD/issues/520), 
- [ ] :bug: l-click, tap, or `Spacebar` should add a point or note while in this mode [#521](https://github.com/facebookincubator/RapiD/issues/521)
- [x] `⌥ Option` holding should disable point snapping 
- [x] ` ↵Return or ⎋Esc` should finish drawing a line or area

### Commands
- [ ] `⌘ Cmd + C` copies selected feature
- [ ] `⌘ Cmd + V` pastes selected feature
- [ ] `⌘ Cmd + Z` Undoes last edit
- [ ] `⌘ Cmd + ⇧ Shift + C` Redoes last edit
- [ ] `⌘ Cmd + S` saves changes to OSM

### RapiD AI-Assist
- [ ] `A` adds the selected rapid feature
- [ ] `D` ignores the selected feature

### Operations
- [ ] `A` continues a line at the selected endpoint
- [ ] `C` combines (merges) selected features
- [ ] `D` disconnects the selected features
- [ ] `E` extracts a point from a feature
- [ ] `X` splits features at the selected points
- [ ] `v` reverses the selected features
- [ ] `m` moves the selected features
- [ ] `⇧Shift` + `↓, ↑, ←, →` nudge the feature by a small amount
- [ ] `⌥Option ⇧Shift` + `↓, ↑, ←, →` nudge the feature by a lot
- [ ] `⇧Shift` + `+` or `-` scales the feature
- [ ] `⌥Option⇧Shift` + `+` or `-` scales the feature
- [ ] `R` rotates the selected features
- [ ] `Q` squares the corners of a line or area
- [ ] `S` straightens the line or group of points
- [ ] `O` circularizes a closed line or area
- [ ] `T` flips features across the long axis
- [ ] `Y flips features across the shorter axis
- [ ] `⌘Cmd + ⌫Delete` deletes the selected feature
- [ ] `⇧Shift + C` cycles the road tag preset for a way

## Tools

### Information
- [ ] `⌘Cmd + I` Toggles all information panels
- [ ] `⌘Cmd + ⇧Shift + B` Toggles Background panel
- [ ] `⌘Cmd + ⇧Shift + H` Toggles History panel
- [ ] `⌘Cmd + ⇧Shift + L` Toggles Location panel
- [ ] `⌘Cmd + ⇧Shift + M` Toggles Measurement panel
