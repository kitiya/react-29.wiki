## Array

### `map()` 
``` js
const nums = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
const double = nums.map(num => num * 2); // [2, 4, 6, 8, 10, 12, 14, 16, 18, 20]
```
### `filter()`
```js
const fiveUp = nums.filter(num => num >= 5); // [5, 6, 7, 8, 9]
```

### `reduce()`
Syntax `reduce(function, initialValue)`
```js
const initialValue = 0;
const total = nums.reduce((accumulator, num) => {return accumulator + num;}, initialValue); // 55
```

### Other Resources
* [Array Explorer](https://sdras.github.io/array-explorer/)