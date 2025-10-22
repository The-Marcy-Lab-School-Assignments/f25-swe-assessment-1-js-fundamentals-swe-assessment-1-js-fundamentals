# Mod 1 Assessment - Short Response Section

Write your responses directly in this file. Follow markdown formatting guidelines.

---

## Section 1: Short Response

### Question 1
From looking at the code it seems that the error come from the fact that currentStatus is not defined outside of the if-statment. To prevent this you should define currentStatus before the if-statment, and remove the let in the statment.

### Question 2
When the following code is log, it'll log "Michael Jordan" because when the value theGOAT was made to equal to bestPlayer, it copy over the data bestPlayer holds.

### Question 3
When the following code is log, it'll print "Paul is the hardest working person in the room", then it'll print "Laisha is the hardest working person in the room.". if the shoutOut function wasn't made the code would have throw an error because the value theHustler is a constant and cannot be alter

### Question 4
The "rest parameters" is use to accept an infinite number of arguments, allowing use to add any amount without needing to make an arguments slot and wasting space. We can turn a parameter in to a rest parameter by adding a bracket and three dots. 

example:
```
const sum = (...number) => {
  let total = 0
for(let n = 0; n < number.length;n++){
total += number[n]
}
return total
}

console.log(sum(1, 2, 10))
```

### Question 5
A scope is the range that a variable Can reach, you can think of scope like houses access, when a variable in function(house) it has access to everything in it, as well as bring anything from outside. However a varible thats outside can't take out of the house.
example:
```
let name = "joshua";
const greeting = (greet) =>{
    return `${greet}, ${name}!`
}
//console.log(greet) // remove forward slash to get error
console.log(greeting("Hi"))

```
With this code block it's show that a greet can use variable name outside the fuction, but anything inside cannot be use from the outside.

### Question 6
A module is a file of code with the sole purpose of being reuse somewhere else by exporting and importing it to other code files. The benefits that come with is not only is it reuseable, it a good way to organized and manintain your code by splitting it into smaller parts.
```
To export:
const add = (a, b) => a + b;
module.exports = { add };
To import:
const { add } = require('./FileName');
console.log(add(6,7))
```
First, you start in the file you'll export your code in, then once you finish with your code you use "module.exports" then state the function in the bracket. Now go to the file you want to import from, then at the top of the file type the function you exported then require('./Name of file to exported from') so the code look for that function.

### Question 7
After this code run fruits hold "['apple', 'banana', 'cherry', 'date']", while removeLastPurely hold ['apple', 'banana', 'cherry']. In order for this function to be a pure one a copy of the array is needed to keep the previous array value being changed. we want to avoid mutating the input array, because then we can't use the input variable, since they been alter. 

### Question 8
The data type I'll use for a single item is a object, which would hold the amount of said items. 
The data type I'll use for the entire shopping cart would be an array to hold each object of data

```
const shoppingCart = (...items) =>{ // items is array
    const cart = {}
      for (let i = 0; i < items.length; i++) {
        let item = items[i]

        cart[item] ? cart[item]++ : cart[item] = 1
    }
    return cart
}
console.log(shoppingCart("bread" , "bread" , "milk", "soda", "soda", "soda"))
```