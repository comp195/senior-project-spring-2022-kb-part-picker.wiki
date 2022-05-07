# WEBSITE BASICS
### Test all paths:
- [X] HOME > SIGN UP > Sign up with e-mail and pass > HOME
- [X] HOME > MAKE LIST > ADD KEYCAPS > ADD FIRST PRODUCT > SAVE LIST > GO HOME

# HOME PAGE _https://kb-part-picker.web.app/_
### Typing Test
- [X] User can type in TypeTest input box
- [X] User can click redo, TypeTest resets and changes text
- [X] Upon completion, WPM and ACC results are displayed

### Virtual Keyboard
- [X] Keyboard highlights which key user presses

### List Selection
- [X] List dropdown shows all user lists
- [X] User can select list and have changes reflected in text below dropdown box
- [X] Sound changes upon list selection

### TEST LIST -> SOUND COMBINATIONS
- [X] Empty list, no products to change sound (default is tactile switch, no modifiers)
  - [X] Tactile Switch + Plastic Housing + no plate
  - [X] Tactile Switch + Aluminum Housing + no plate
- [X] Linear Switch, no modifiers (to test if switch change is detected, establish baseline for tests below)
  - [X] Linear Switch + Aluminum Housing + no plate (defaults to polycarbonate sound)
  - [X] Linear Switch + Aluminum Housing + Brass Plate (to detect if plate change can be heard)

# MAKE LIST PAGE _https://kb-part-picker.web.app/list-maker/makelist_
- [X] User can click Add button
- [X] Clicking add button takes user to appropriate page
  - [X] Keycaps > Add => Go to https://kb-part-picker.web.app/keycaps/
  - [X] Housing > Add => Go to https://kb-part-picker.web.app/housing/
  - [X] Switches > Add => Go to https://kb-part-picker.web.app/switches/
  - [X] PCB > Add => Go to https://kb-part-picker.web.app/pcb/
  - [X] Plate > Add => Go to https://kb-part-picker.web.app/plate/
  - [X] Stabilizers > Add => Go to https://kb-part-picker.web.app/stabilizers/
- [X] Clicking add on any product takes user back to https://kb-part-picker.web.app/list-maker/makelist
  - [X] Upon return, site displays user's selection in appropriate field (Keycaps Product > Add => Product is displayed in Keycaps row, etc.)
- [X] Clicking on X on right side of product price will remove the item from the list (Keycaps Row > X => Product reverts to Add button, etc.)
- [X] User can type in input field to name the list
- [X] User can click Make List button
  - [X] Upon click, the list is saved
    - [X] Dropdown on ListMaker and home page both reflect the new list created

