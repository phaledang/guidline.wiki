# Review Core Concepts
* ✅ let, const, template literals
* ✅ Arrow functions & default parameters
* ✅ Destructuring objects & arrays
* ✅ Spread & rest operators
* ✅ ES6 modules (import/export)
* ✅ Async/Await & Promises


## ✅ let, const, template literals
### let, const
```javascript
let name = "Alice";
name = "Bob"; // ✅ Allowed

const age = 30;
age = 31; // ❌ Error: Assignment to constant variable.
```


### template literals
```javascript
const user = "Alice";
const message = `Hello, ${user}! Welcome to ES6.`;
console.log(message); // Output: Hello, Alice! Welcome to ES6.

```
## ✅ Arrow functions & default parameters
### Arrow functions
```javascript
// Regular function
function greet(name) {
  return `Hello, ${name}`;
}

// Arrow function
const greetArrow = (name) => `Hello, ${name}`;

console.log(greetArrow("Alice")); // Output: Hello, Alice

```
### default parameters
```javascript
const sayHello = (name = "Guest") => `Hello, ${name}`;
console.log(sayHello()); // Output: Hello, Guest
console.log(sayHello("Alice")); // Output: Hello, Alice

```
## ✅ Destructuring objects & arrays
### Object Destructuring
```javascript
const person = { name: "Alice", age: 25, city: "New York" };
const { name, age } = person;

console.log(name); // Output: Alice
console.log(age);  // Output: 25

```
### Array Destructuring
Extract values from arrays.
```javascript
const numbers = [1, 2, 3];
const [first, second] = numbers;

console.log(first);  // Output: 1
console.log(second); // Output: 2

const [, , third] = numbers;
console.log(third); // Output: 3

```
## ✅ Spread & rest operators
### Spread Operator (...)
Used for copying or expanding arrays/objects.
```javascript
const arr1 = [1, 2, 3];
const arr2 = [...arr1, 4, 5];

console.log(arr2); // Output: [1, 2, 3, 4, 5]

const obj1 = { name: "Alice", age: 25 };
const obj2 = { ...obj1, city: "New York" };

console.log(obj2); // Output: { name: "Alice", age: 25, city: "New York" }

```
### Rest Operator (...)
```javascript
const sum = (a, b, ...rest) => {
  console.log(rest); // Output: Remaining numbers as an array
  return a + b + rest.reduce((acc, num) => acc + num, 0);
};

console.log(sum(1, 2, 3, 4, 5)); // Output: 15

```
## ✅ ES6 modules (import/export)
export is used to share functions, variables, or classes from one file so that they can be used in another file.
There are two types of exports:
Named exports (can export multiple items)
Default export (exports a single item)

### Named Exports (Multiple Exports)
```javascript
export const PI = 3.14; //PI is a constant with the value 3.14.
export const square = (x) => x * x; //square is a function that takes x and returns x * x.
```
### Import Named Exports

```javascript
import { PI, square } from "./math.js"; // Importing the exact names

console.log(PI); // Output: 3.14
console.log(square(4)); // Output: 16

```
### Importing with Aliases
```javascript
import { PI as piValue, square as calculateSquare } from "./math.js";

console.log(piValue); // Output: 3.14
console.log(calculateSquare(5)); // Output: 25

```
### Export All (export *)

```javascript
export * from "./math.js";

```
### Default Export (Single)
Default exports do not require {} while importing.
```javascript
// math.js
const multiply = (a, b) => a * b;
export default multiply;

// import
import multiply from "./math.js";

```

```javascript
```
## ✅ Async/Await & Promises