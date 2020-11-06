## Required:
***

> Modal window container: 
* outside modal window: #1D1D1D, opacity 70%;
* no static width or height;
> Inside  modal window:
* color: white (#FFFFFF)/ $neutral-colorN1/ map-get($colors, background-color) ;
* Button "X":  icon imported as Component;
* use **@mixin modalWindow()** for styling;
* use **@mixin franklin-regular()** for styling;
> Modal window's message:
* color: #000000/ $neutral-colorN2/ map-get($colors, textMain-color);
* font-family: "Libre Franklin"; / $main-font;
* font-size: 20px;
 
***
> Functions:
* it has to be closed whether by click on the button “X” or by click on outside field;
* it can not be closed by click on the modal window itself;
***

> Optional:
### Button “Delete” [Button separated reusable component](https://github.com/ita-social-projects/what-front/wiki/Button-separate-reusable-component)
- use **@mixin button()** for styling; 
- background-color: #FF2121 / $danger-color / map-get($colors, buttonReject-color);
***

> Optional:
### Button “Cancel” [Button separated reusable component](https://github.com/ita-social-projects/what-front/wiki/Button-separate-reusable-component)
- use **@mixin button()** for styling;
- background-color: #ACABA9/ $disable-colorN1 / map-get($colors, buttonDisabled-color);