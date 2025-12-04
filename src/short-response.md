# Mod 1 Assessment - Short Response Section

Write your responses directly in this file. Follow markdown formatting guidelines.

---

## Section 1: Short Response

### Question 1

This code would produce a reference error because we're trying to
console.log something from outside the if else statement while the variable is inside the if else statement

The code would produce a reference error because we're attempting to print unreachable code. The varibale was defined inside of the if else statement while we're trying to print it from outside of the block scope.

### Question 2

This code logs "Michael Jordan" because we're changing the value in name to Michael Jordan

The code will log "Michael Jordan" because `bestPlayer` holds the reference to "Michael Jordan" and we're passing that reference on to `theGOAT` when we assign it to `bestPlayer`

### Question 3

This code will log both "Paul is the hardest working person in the room." and "Laisha is also the hardest working person in the room" because on line 292 we're accessing the theHustler variable in the global scope meanwhile the function `shoutOut` is using it in the function **scope**.

### Question 4

Rest parameters allow for the use of as many arguments as you want. You can use a rest parameter when you don't know how many `arguments` are going to be passed. This can also be used to create a copy of an array.

To turn a parameter into a rest parameter you would need to add ... as a parameter here's an example below:

```js
const sum = (...nums) => (
return ...nums + ...nums
)
```

### Question 5

`Scope` is where the program sees the code, and it runs and doesnt run certain code based on what `scope` a line of code lies in. `Scope` is kind of like trying to go backstage at a concert without actually having a backstage pass, you see its there but because its outside of your reach can't go in. Question 3 is a good example of using `scope`:

```javascript
const theHustler = "Laisha";

const shoutOut = () => {
  const theHustler = "Paul";
  console.log(`${theHustler} is the hardest working person in the room.`);
};

shoutOut();
console.log(`${theHustler} is also the hardest working person in the room.`);
```

In this example we have theHustler declared as 'Laisha' but in the function shoutOut() we have it delcared as 'Paul' invoking the function and console logging the declared variable above would result in both of these codes logging different results because 'Laisha' is in the global scope and 'Paul' is in the function scope, meaning 'Paul' will only show up in that function.

### Question 6

Modules are basically files that contain code, these files usually contain functions and parts of code that are usually used in large scale projects. These files can contain functions for an even bigger more complex function and this is helpful when you have many moving parts to a function or project that with one mistake could take up many hours looking through hundreds of lines of code trying to debug. You can export and important these modules to use in your main file by using module.exports = {example} for multiple items. You then would import by creating a variable with the functions name then using 'require' and imputting the file it is in to retreive that code (eg. const example = require('./examplefile.js'))

### Question 7

Running the code we will have 2 arrays, fruits and fruitsMinusOne. fruits will contain the original elements in the array ['apple', 'banana', 'cherry', 'date'] and fruitsMinusOne will contain only the first 3 elements ['apple', 'banana', 'cherry'] as .pop removes the last element from the array. Its necessary to make a copy of the array to make it a pure function because a pure function doesn't change the elements of a variable, if it did then it would be an impure function. We would want to avoid mutating the input array in case we would use the array at a later time, creating a new array lets us use the pure function while also maintaining the contents of the original array.

### Question 8

To have a shopping cart for users you would need to have an array that contains the name and price of the items, you would then need an object in that array to hold multiple items because then you would have the item with its price instead of an object with items and the price with different prices, having no correlation to eachother

```Javascript
const shoppingCart =[
    {name: 'toothbrush' price: '$1000' sale: true}
    {name: '2016 macbook pro' price: '$1.50' sale: false}
]
```
