## How to use: 
**Tabs component accepts 3 properties:**
1. defaultIndex - (if you want to choose the first tab like default active tab - this property is not required)
   * defaultIndex - `type: Number` 
2. Link that takes us to previous page
   * link - `type: String`
3. className (styling of tabs container)
   * className - `type: String`

**Tab component accepts 1 property:**
1. title - tab name
   * title - `type: String`

***
## Example of usage
![example of usage](https://user-images.githubusercontent.com/72501713/100024244-751dee80-2df7-11eb-9ee5-3939f33a5781.png)

## Result
![result](https://user-images.githubusercontent.com/72501713/100024538-0db46e80-2df8-11eb-909d-edb0805d9948.png)
***
## Appearance:
***

* use **`@mixin tab()`** for styling;
* font-size: 18px;
* `:hover {`
`background-color: map-get($colors, buttonCustom-color)/ $theme-colorN1/ #FFB800;}`
* Icon **Arrow Back** should be put in the begining of the tab panel;

***
> Functions:
* it has to be clickable and hoverable;
* it has to work as a rout inside particular cases;
***
