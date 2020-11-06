## Required:
***

* use **@mixin input()** for styling 
_(otherwise use this set of styles):
border-radius: map-get($border-radius, input-borRad)/ 3px;
border: 1px solid map-get($colors, textAccentN1-color) /1px solid (#FFB800 / $theme-colorN1);)_
* use **@mixin franklin-regular()** for styling;
* the icon (triangle-down) should be placed to the right and imported as as Component; 
* use transition (from the library) for proper displaying slide-out and slide-in effects for the list of items/calender;
* use transition (from the library) for proper displaying icon's effects
***

> Functions:
* the icon should be clickable and invoke sliding-out the list of items and with the next clikc it should slide-out the list;
* the icon with clicks it should change the position of it's top (triangle-down (as default) / triangle-top (after click));
* the list inside with data should be clickble as well(and the initial field should keep changed data)
