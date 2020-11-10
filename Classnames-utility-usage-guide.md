### Installing
Use `npm install classnames`

### How to use

> Short description

The **classNames** function takes any number of arguments which can be a `string` or `object`. The argument `'foo'` is short for `{ foo: true }`. If the **value** associated with a given **key** is falsy, that **key** won't be included in the output.

> Examples

Simple usage: 
```
classNames('foo', 'bar'); // => 'foo bar'
classNames('foo', { bar: true }); // => 'foo bar'
classNames({ 'foo-bar': true }); // => 'foo-bar'
classNames({ 'foo-bar': false }); // => ''
classNames({ foo: true }, { bar: true }); // => 'foo bar'
classNames({ foo: true, bar: true }); // => 'foo bar'
```

Lots of arguments of various types:
```
classNames('foo', { bar: true, duck: false }, 'baz', { quux: true }); // => 'foo bar baz quux'
```
Other falsy values are just ignored:

```
classNames(null, false, 'bar', undefined, 0, 1, { baz: null }, ''); // => 'bar 1'
```

Arrays
```
const arr = ['b', { c: true, d: false }];
classNames('a', arr); // => 'a b c'
```

React example: 

```
import classNames from 'classnames';
import styles from '...';


const Button = (props) => (
  <button 
    className={classNames(
      styles.button, 
      'btn', 
      { [`btn-${props.type}`]: props.type } // if props.type is truly value, class btn-{props.type} will be added
    )}
  >
   test
  </button>
);
```

More examples and descriptions **[here](https://www.npmjs.com/package/classnames)**