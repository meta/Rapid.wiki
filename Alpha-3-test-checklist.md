Key: 
🐛  is for a known bug that we still need to fix prior to getting this release out the door. Should also link out to issues created. 
🚢  is for an issue whose bug as been squashed. Ship it!
⚠️ is for things we need to retest/look at some more. 


# Test Suite passes
- [ ] Fix any/all issues with 'npm test' that have crept in since our last release: 
- - 🐛 [uncomment renderer tests](https://github.com/facebookincubator/RapiD/issues/630)

# Bundle size
   Inspect and compare bundle sizes and ensure: 
- [x] No imports are double-included
- [x] No bundled dependencies are unexpectedly large

#Keyboard Shortcuts

## Browsing: 

### Navigation
- [x] Arrow keys pan the map `↓, ↑, ←, →`
- [x] `⌥` + Arrow keys pan the map more
- [x] `+` and `-` keys zoom in and out
- [x] `⌥ -` and `⌥ +` zoom the map more
- [ ] `L` zooms to location
- - ⚠️ Did this get removed? I don't see it in the help anymore. The 'Show My Location' button does work though. 

### Display Options

- [x] `B` Toggles the imagery pane
- [x] `⌘+B` switches to last background
- [x] `,` switches to previous background in list
- [x] `.` switches to next background in list 
- [x] `F` toggles the map data pane
- [x] `I` toggles the validation issues pane
- [x] `P` Toggles the user preferences pane
- [x] `⌃Ctrl + ⌘Cmd + F` or `F11` switch to full screen mode
- - Still need to test F11, other shortcut works. 

- [x] `` ` `` key or `²` toggles the sidebar
- [x] `W` toggles wireframe mode
- [x] `⌥ W` toggles OSM data on/off
- [x] `/` toggles the minimap on/off
- [ ]  `g` highlights unsaved edits
- - Known Issue- stretch goal [#509](https://github.com/facebookincubator/RapiD/issues/509) 
- [x] `Shift + R` Toggles rapid features on/off

### Help 
- [x] `H` toggles help
- [x] `?` toggles keyboard shortcuts

### Selecting Features 
- [ ] l-click, tap, or space selects a feature
- [ ]  shift + l-click selects multiple 
- - 🐛 , but Bryan is actively working on fixing highlighting, hover, selections, etc: [#635](https://github.com/facebookincubator/RapiD/issues/635)
- [ ]   shift+ l-click + drag draws a lasso selection around features 
- - Known issue: stretch goal [#531](https://github.com/facebookincubator/RapiD/issues/531)
- [x] `⌘ F` finds features matching search text

### With features selected
- [x]  Right-click or long press or menu button (space bar) toggles the edit menu 
- [x] `Z` zooms to the selected features

### With node selected
- [x] `[` or `↖ PgUp` jump to previous node
- [x] `]` or `↘ PgDown` jump to next node
- [x] `{` or `⇞ Home` jump to first node
- [x] `}` or `⇟ End` jump to last node
- [x] `⌘ ↑` selects parent way
- [ ]  `\` or `Pause` switches parent way 
- - 🐛 [Bug #634](https://github.com/facebookincubator/RapiD/issues/634)
### With Way Selected
- [x]   `⌘ ↓` selects child nodes 
- - Should double check this once [#634](https://github.com/facebookincubator/RapiD/issues/634) is fixed. 

## Editing

### Drawing
- [x] `1` Add Point mode
- [x] `2` Add Line mode 
- [x] `3` Add Area mode
- [x] `N` Add Note mode
- - 🚢  ~Adding new note doesn't work [#636](https://github.com/facebookincubator/RapiD/issues/636)~ Fixed!
- - 🚢  ~Shortcut key doesn't enter new note mode [#637](https://github.com/facebookincubator/RapiD/issues/637)~ Fixed!
- [x] l-click, tap, or `Spacebar` should add a point or note while in this mode 
- [x] `⌥ Option` holding should disable point snapping 
- [x] ` ↵Return or ⎋Esc` should finish drawing a line or area

### Commands
- [ ] `⌘ Cmd + C` copies selected feature
- [ ] :bug: `⌘ Cmd + V` pastes selected feature 

- - 🐛 Copying and Pasting don't work [#638](https://github.com/facebookincubator/RapiD/issues/638)
- [x] `⌘ Cmd + Z` Undoes last edit
- [x] `⌘ Cmd + ⇧ Shift + Z` Redoes last edit
- [x] `⌘ Cmd + S` saves changes to OSM

### RapiD AI-Assist
- [x] `A`   adds the selected rapid feature 
- [x] `D`   ignores the selected feature 

### Operations
- [ ] `A` continues a line at the selected endpoint
- - 🐛 Using the 'A' shortcut doesn't work [#639](https://github.com/facebookincubator/RapiD/issues/639)
- [x] `C`  combines (merges) selected features 
- [x] `D`  disconnects the selected features 
- [ ] `E`  extracts a point from a feature 
⚠️ not sure how to test this feature. How is this supposed to work? 
- [x] `X`  splits features at the selected points
- [x] `v` reverses the selected features
- [m] `m` moves the selected features
- [ ] `⇧Shift` + `↓, ↑, ←, →` nudge the feature by a small amount [#525](https://github.com/facebookincubator/RapiD/issues/525)
- [ ] `⌥Option ⇧Shift` + `↓, ↑, ←, →` nudge the feature by a lot [#525](https://github.com/facebookincubator/RapiD/issues/525)

🐛 ⚠️  these don't work! Moving something can only be done with the mouse. Can't remember if this was intentional functionality deprecation or not. 
- [ ] `⇧Shift` + `+` or `-` scales the feature [#526](https://github.com/facebookincubator/RapiD/issues/526)
- [ ] `⌥Option⇧Shift` + `+` or `-` scales the feature [#526](https://github.com/facebookincubator/RapiD/issues/526)
- [x] `R` rotates the selected features
- [x] `Q` squares the corners of a line or area
- [x] `S` straightens the line or group of points
- [x] `O` circularizes a closed line or area
- [x] `T` flips features across the long axis
- [x] `Y flips features across the shorter axis
- [x] `⌘Cmd + ⌫Delete` deletes the selected feature
- [x]   `⇧Shift + C` cycles the road tag preset for a way 

## Tools

### Information
- [x] `⌘Cmd + I` Toggles all information panels
- [x] `⌘Cmd + ⇧Shift + B` Toggles Background panel
- [x] `⌘Cmd + ⇧Shift + H` Toggles History panel
- [x] `⌘Cmd + ⇧Shift + L` Toggles Location panel
- [x] `⌘Cmd + ⇧Shift + M` Toggles Measurement panel


## Drawing

### Points
- [ ] Clicking an empty map area creates a new node. 
- [ ] Clicking on an existing vertex creates a new node.
- [ ] After node creation, the 'tag this feature' dialog appears in the sidebar, prompting the user to classify the feature. 
- [ ] Directional points show their facing with viewfield cones

### Ways 
#### All new nodes
- [ ] Creating a new way works by just mouse clicking from point to point, ending by clicking the same point twice. 
- [ ] History undo/redo for previous looks good and does not have 'extra' states in it. 

- [ ] Same, but with clicking the FIRST point to close the way. 
- [ ] History undo/redo for previous looks good and does not have 'extra' states in it. 

- [ ] Hitting ESC can end the draw mode. 
- [ ] History undo/redo for previous looks good and does not have 'extra' states in it. 

#### Combination of new / existing vertices / points
- [ ] Creating a new way works by just mouse clicking from point to point, ending by clicking the same point twice. 
- [ ] History undo/redo for previous looks good and does not have 'extra' states in it. 

- [ ] Same, but with clicking the FIRST point to close the way. 
- [ ] History undo/redo for previous looks good and does not have 'extra' states in it. 

- [ ] Hitting ESC can end the draw mode. 
- [ ] History undo/redo for previous looks good and does not have 'extra' states in it. 

#### New way from ONLY existing vertices / points
- [ ] Creating a new way works by just mouse clicking from point to point, ending by clicking the same point twice. 
- [ ] History undo/redo for previous looks good and does not have 'extra' states in it. 

- [ ] Same, but with clicking the FIRST point to close the way. 
- [ ] History undo/redo for previous looks good and does not have 'extra' states in it. 

- [ ] Hitting ESC can end the draw mode. 
- [ ] History undo/redo for previous looks good and does not have 'extra' states in it. 

### Ways 
#### All new nodes
- [ ] Creating a new area works by just mouse clicking from point to point, ending by clicking the first point twice. 
- [ ] History undo/redo for previous looks good and does not have 'extra' states in it. 

- [ ] Hitting ESC can end the draw mode, auto-closing the area. 
- [ ] History undo/redo for previous looks good and does not have 'extra' states in it. 

#### Combination of new / existing vertices / points
- [ ] Creating a new area works by just mouse clicking from point to point, ending by clicking the first point twice. 
- [ ] History undo/redo for previous looks good and does not have 'extra' states in it. 

- [ ] Same as previous creation test, but instead of clicking on the first node, hit ESC to end the draw mode. 
- [ ] History undo/redo for previous looks good and does not have 'extra' states in it. 

#### New area from ONLY existing vertices / points
- [ ] Creating a new area works by just mouse clicking from point to point, ending by clicking the same point twice. 
- [ ] History undo/redo for previous looks good and does not have 'extra' states in it. 

- [ ] Same, but with clicking the FIRST point to close the area. 
- [ ] History undo/redo for previous looks good and does not have 'extra' states in it. 

- [ ] Hitting ESC can end the draw mode. 
- [ ] History undo/redo for previous looks good and does not have 'extra' states in it. 


# Walkthrough 
## Get through all steps without help
- [X] Welcome
- [X] Navigation
- [X] Points
- -  🚢 ~[#646](https://github.com/facebookincubator/RapiD/issues/646)~ Fixed
- -  🚢 ~[#647](https://github.com/facebookincubator/RapiD/issues/646)~ Fixed
- [X] Areas
- [ ] Ways
- [ ] Buildings
- [ ] Rapid
- [ ] Finish