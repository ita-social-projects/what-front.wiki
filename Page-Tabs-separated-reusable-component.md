## How to use: 
Tabs components accepts 2 props:
1. Array of objects(tabs)
* objects should have `id`, `title`, `active`, `content`:

   * **id** - `type: Number`, **should start from 0**
   * **title** - `type: String` 
   * **active** - `type: Boolean`
   * **content** - `type: node` 
2. Link that takes us to previous page
* link - `type: String`

***
## Example of usage
![example of usage](https://user-images.githubusercontent.com/72501713/99423351-85bef800-2911-11eb-99ef-f63ee8128a20.png)

![result](https://user-images.githubusercontent.com/72501713/99423390-8fe0f680-2911-11eb-8c2f-3f0f800ab90e.png)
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
* it has to be clickble and hoverable;
* it has to work as a rout inside particular cases;
***
