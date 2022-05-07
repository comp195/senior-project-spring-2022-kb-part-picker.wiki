# PLAN (ALL LISTED CRITERIA MET AS OF 5/6/2022 2:15 PM)
### Below is a list of ALL the formalities/functionalities that the website must properly execute. <be>
### At the end of all sections, a test plan is laid out to stress test functionalities specific to that section.
- Results are described below each test plan section.

# WEBSITE BASICS
### TEST ALL LINKS
- [X] https://kb-part-picker.web.app/
- [X] https://kb-part-picker.web.app/list-maker/makelist
  - Below can only be accessed from makelist page
  - [X] https://kb-part-picker.web.app/keycaps/
  - [X] https://kb-part-picker.web.app/housing/
  - [X] https://kb-part-picker.web.app/switches/
  - [X] https://kb-part-picker.web.app/pcb/
  - [X] https://kb-part-picker.web.app/plate/
  - [X] https://kb-part-picker.web.app/stabilizers/
- [X] https://kb-part-picker.web.app/login-form
### TEST ALL PATHS
- [X] HOME > SIGN UP > Sign up with e-mail and pass > HOME
- [X] HOME > MAKE LIST > ADD KEYCAPS > ADD FIRST PRODUCT > SAVE LIST > GO HOME

### RESULTS
- All links work, all paths work, entire website is available to user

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

## TEST LISTS FOR SOUND COMBINATIONS
- [X] Empty list, no products to change sound (default is tactile switch, no modifiers)
  - [X] Tactile Switch + Plastic Housing + no plate
  - [X] Tactile Switch + Aluminum Housing + no plate
- [X] Linear Switch, no modifiers (to test if switch change is detected, establish baseline for tests below)
  - [X] Linear Switch + Aluminum Housing + no plate (defaults to polycarbonate sound)
  - [X] Linear Switch + Aluminum Housing + Brass Plate (to detect if plate change can be heard)

### RESULTS
- All lists created, all lists available in dropdowns in ListMaker and home page
- When each list is selected on home page, typing sound change is reflected in text on bottom of screen and through sound that is played during TypingTest <br/>
![image](https://user-images.githubusercontent.com/56526712/167240803-100d9656-c204-4087-9f7f-a861db754208.png)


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
- [X] User interaction with Make List button
  - [X] User has created an account, is logged in
    - [X] Upon click, the list is saved
      - [X] Dropdown on ListMaker and home page both reflect the new list created
  - [X] User has not created an account OR is not logged in
    - [X] Upon click, nothing happens
- [X] User can pick a list they have created
  - [X] Table rows are filled with information about list (Keycaps Row -> Keycaps saved to specified list, etc.)
  - [X] Make List button becomes Edit List button
    - [X] Upon clicking, user can create a new list based on this list's rows, can proceed with adding or deleting rows as usual
  - [X] Delete List button appears next to Edit List button
    - [X] User can delete list, must no longer appear in any dropdowns

## TEST LISTS TO CREATE
User: rcpquebral
- [X] Name: KEYCAP_ONLY, Keycaps: ALUVIA KEYCAPS
- [X] Name: HOUSING_KEYCAP, Housing: Bakeneko60, Keycaps: CHERRY BLOSSOM
- [X] Name: HOUSING_ONLY_KEYCAP_DELETED, Housing: Bakaneko60
  - This test is to ensure that the 'X' button works on each product row
- [X] Name: ALL_SELECTED, Keycaps: CHERRY CHARCOAL, Housing: Meletrix Zoom65, Switches: Cherry Blossom Linear Switch, PCB: NK65™ PCB, Plate: Brutal60 Plates, Stabilizers: Cherry Clip-in Stabilizers
  - This tests that all rows are functioning <br/>

User: skipquip
- This is to test that no list created on one user can be seen on another user's webpage
- [X] Name: TEST_LIST, Keycaps: CHERRY MILKSHAKE™
- [X] Check dropdown, can only see TEST_LIST

### RESULTS
- All lists created, all can be seen in dropdowns on ListMaker and home page
- rcpquebral Lists: <br/>

![image](https://user-images.githubusercontent.com/56526712/167240664-045f974a-558b-4a63-a322-90faf3cf570d.png)

- skipquip Lists: <br/>

![image](https://user-images.githubusercontent.com/56526712/167240699-0e724b58-91d2-41f6-91a7-c2f1cd2b5c9d.png)

- Lists of other users cannot be seen
  - Ex. when logging into skipquip user, only TEST_LIST can be seen in dropdowns
- All tests can be edited, delete buttons per product row works and changes are reflected when saving to new list

# LOGIN FORM _https://kb-part-picker.web.app/login-form_
- [X] User can type in email and password field
- [X] User can click Sign Up button, account is created, user is automatically logged in
  - [X] If e-mail is not in "email@web.site" format, error is given
  - [X] If password is < 6 characters, error is given
- [X] User can click "or sign in here"
  - [X] This text is changed to "or sign up here"
  - [X] Button text is changed to "Sign In"
    - [X] No fields are changed, if user clicks "Sign In", if user account exists the user is logged in otherwise error is given
- [X] For either Sign In or Sign Up, if field is empty, user will be given an error
- [X] For ALL ERRORS, Sign In/Sign Up must not go through, no fields will be changed, user stays on that page until fields are properly filled
- [X] Once user successfully logs in, button changes to "LOG OUT" and no fields are present. Clicking log out will bring user back to original Sign up form
## TEST USERS TO CREATE
- [X] Users 'rcpquebral' and 'skipquip' created, multiple other users have been created and can be logged in to
![image](https://user-images.githubusercontent.com/56526712/167240717-cf989e8c-a13d-44f7-a560-9a2506047bd0.png)
![image](https://user-images.githubusercontent.com/56526712/167240733-99a92155-abf0-4761-8fce-7d8fea0c097b.png)

