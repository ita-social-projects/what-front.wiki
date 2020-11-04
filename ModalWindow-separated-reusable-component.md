# Modal windows:
## Required:
***

- modal window container: 
  >  outside modal window: #1D1D1D, opacity 70%;
* no static width or height;
  > inside  modal window:
* color: white (#FFFFFF)/ $neutral-colorN1/ map-get($colors, background-color) ;
* Modal window's message:
 * * font-family: "Libre Franklin"; / $main-font /
 * * font-size: 20px;
 * * ### Button “Delete” [Button separated reusable component](https://github.com/ita-social-projects/what-front/wiki/Button-separate-reusable-component)
 * * * **use @mixin Button()** for styling; 
 * * * * background-color: #FF2121 / $danger-color / map-get($colors, buttonReject-color);
 * * ###  Button “Cancel” [Button separated reusable component](https://github.com/ita-social-projects/what-front/wiki/Button-separate-reusable-component)
 * * * **use @mixin Button()** for styling;
 * * * * background-color: #ACABA9/ $disable-colorN1 / map-get($colors, buttonDisabled-color);
 * * Button "X"
 * * * icons imported as Component
***

  > functions:
* it has to be closed whether by click on the button “X” or by click on outside field;
* it can not be closed by click on the modal window itself;