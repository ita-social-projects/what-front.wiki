## How to use:

### Search input accepts props: 

> Required: 
  - **onSearch**: ` func` - search button click handler, should accept parameter _inputValue_
  - **placeholder**: `string` - input placeholder
> Optional: 
  - **className**: `string` - additional class that you can apply search container Default: _''_

### Examples: 
```
<Search
   onSearch={handleSearch}
   placeholder="Search something"
 />
```
![image](https://user-images.githubusercontent.com/47292994/98869668-d3071980-247a-11eb-8b8f-5016f1224c97.png)

## Required:
***
![image](https://user-images.githubusercontent.com/47292994/98868167-6559ee00-2478-11eb-909c-52d3fe50072b.png)

***

 * use  **@mixin input()** for styling; 
***

> Functions:
* the input should be initiallized by the keyup "Enter";
* **:focus** effect should default;


