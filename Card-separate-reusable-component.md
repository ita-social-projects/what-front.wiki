## Required:
***

> Card container:  
 * color: white (#FFFFFF)/ $neutral-colorN1 / map-get($colors, background-color);
 * Button "X":  icon imported as Component;
 * box-shadow: 0 0 20px rgba(0, 0, 0, 0.25) / map-get($box-shadows, card-boxShadow);
***

> Card content: 
* color: #000000/ $neutral-colorN2/ map-get($colors, textMain-color);
 * align: left(default);
1. Title: 
 * font-family: "Libre Baskerwille" / $add-font;
 * font-size: 20px;
2. Description: 
 * font-family: "Libre Franklin" / $main-font;
 * font-size: 14px;
3. Date: 
* font-family: "Libre Baskerwille" / $add-font;
* font-size: 12px;
* color: "Libre Baskerwille" / $add-font;
* text-decoratration: underline';
* color: #FFB800/ map-get($colors, textAccentN1-color);
***

 ### Button “Details” [Button separated reusable component](https://github.com/ita-social-projects/what-front/wiki/Button-separate-reusable-component)
 - use **@mixin button()** for styling; 
 - background-color: #FFB800 / $theme-colorN1 / map-get($colors, buttonCustom-color);
> Functions:
* The button should reorder to the page with lesson's details;

***
> Functions:
* the card should be clickable and when it happens there should be reordering to the page with lessons's details;
* **:hover** effect should scale the card to  1.5 size from it's default position;
***