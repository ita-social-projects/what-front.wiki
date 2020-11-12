## How to use

### Reusable button accepts props:
> Required: 
  - **children**: ` jsx` or `string` - inner content of button
  - **onClick**: `func` - click handler
> Optional: 
  - **type**:  `string` - button type. Default: _'button'_
  - **variant**: `string` - bootstrap variants of button (danger, warning, primary etc). Default: _'secondary'_
  - **className**: `string` - additional class that you can apply to button. Default: _''_
  - **disabled**: `boolean` - default: _false_
### Examples: 

```
<Button onClick={incrementCounter}>Increment</Button>
<Button onClick={decrementCounter} variant="warning">Decrement</Button>
<Button onClick={showModalHandler} variant="success">Show modal</Button>
```
![image](https://user-images.githubusercontent.com/47292994/98672822-12404800-235f-11eb-8d65-2e74d7c4a7a0.png)


## Appearance:
***

* use **@mixin button()** for styling;
* accordint to button's function and destination you should add propper color to it (for instanse:  #FF2121 / $danger-color / map-get($colors, buttonReject-color) for button "Delete" _view more in layouts/mock-ups in [Figma](https://www.figma.com/file/M6fVZ0uekH53hAIczX36sM/Untitled?node-id=0%3A1)_)
* in case there is an icon inside the button you should import it as Component;
***

> Functions:
* the button should be clickable and invoke proper actions;
