Location Listing Page
====================================
This page displays a list of locations in NUS, fetched from the database. There are tooltips that allow for user to select their sorting choices.

| Action | Expected Result | Result |
| ------ |-----------------|---------
User loads the page for the first time| Page loads with results displayed in default alphabetical order|✔️
User sorts by distance, but denies browser location access| Page displays loading icon for the tooltip| ✔️
User sorts by distance, and allows browser to access location| List sorts, and tooltips display the current distance from the user| ✔️
User selects sorting choice from the drop down menu| Drop down menu base changes text to user choice when closed| ✔️ 

