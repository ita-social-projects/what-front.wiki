## Required:
***

> Card container:  
 * color: white (#FFFFFF)/ $neutral-colorN1 / map-get($colors, background-color);
 * Button "X":  icon imported as Component;
 * box-shadow: 0 0 20px rgba(0, 0, 0, 0.25) / map-get($box-shadows, card-boxShadow);
***

> Card content: 
Title: 
 * font-family: "Libre Franklin" / $main-font;
  *font-size: 20px;
 
***
> Functions:
* it has to be closed whether by click on the button “X” or by click on outside field;
* it can not be closed by click on the modal window itself;
***

 ### Button “Delete” [Button separated reusable component](https://github.com/ita-social-projects/what-front/wiki/Button-separate-reusable-component)
 - use **@mixin button()** for styling; 
 - background-color: #FF2121 / $danger-color / map-get($colors, buttonReject-color);
***
 ###  Button “Cancel” [Button separated reusable component](https://github.com/ita-social-projects/what-front/wiki/Button-separate-reusable-component)
 - use **@mixin button()** for styling;
 - background-color: #ACABA9/ $disable-colorN1 / map-get($colors, buttonDisabled-color);