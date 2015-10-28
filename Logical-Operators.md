* `&&` (and)
* `||` (or)
* `!` (not)

Short circuit evaluation: (left to right evaluation)  

false && anything else is ALWAYS false  
true || anything else is ALWAYS true  

> **tip:** boolean does not require to be compared to true or false. It IS either true or false.

***
######example:
```javascript
var myName = "Matt",
	myAge = 40,
	isAvail = false;

console.log(myName === "Matt" && myAge === 40); // true
console.log(myName === "Matt" && myAge === 35); // false
console.log(myName === "Carl" && myAge === 40); // false
console.log(myName === "Carl" && myAge === 45); // false

console.log(myName === "Matt" || myAge === 40); // true
console.log(myName === "Matt" || myAge === 35); // true
console.log(myName === "Carl" || myAge === 40); // true
console.log(myName === "Carl" || myAge === 45); // false

console.log((myName === "Matt" && myAge === 40) && isAvail); // false

console.log(myName === "Matt" && !isAvail); // true
```