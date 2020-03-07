# [Scope]()
//TODO



# [Array]()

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


# [Functions]()
//TODO

# [Objects]()
// TODO
* [JavaScript Object Explorer](https://sdras.github.io/object-explorer/)

## Pass by value vs pass by reference
// TODO

## JavaScript Flasy
There are [7 falsy]((https://developer.mozilla.org/en-US/docs/Glossary/Falsy)) values in JavaScript.
* **`false`**:
* **`0`**: the number zero
* **`0n`**: BigInt
* **`""`**, **`''`**, **````**: an empty string
* **`null`**: the absence of any value
* **`undefined`**: undefined - the primitive value
* **`NaN`**: not a number


## Type Coercion
* [JavaScript Equality Table](https://dorey.github.io/JavaScript-Equality-Table/)
* [Sameness Comparisons](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Equality_comparisons_and_sameness)