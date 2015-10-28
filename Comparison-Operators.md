Used within if statements.  

* `=` (assignment operator)
* `==` (equal and *not* the same datatype)
* `!=` (*not* equal)
* `===` (strict equal and the same type)
* `!==` (strict *not* equal)
* `>` (greater than)
* `<` (less than)
* `>=` (greater than and equal)
* `<=` (less than and equal)

> **tip:** Using `===` is **always** the best idea. You **should be** expecting data of a specific data type  

###### example:
```javascript
var myName = "Matt",
	myAge = 40;

if(myAge === 40){
	console.log('Age is 40')
}

console.log(myAge == 40);
console.log(myAge === 40);
console.log(myAge == '40');
console.log(myAge === '40');
console.log(myAge != '40');
console.log(myAge !== '40');
console.log(myAge > 35);
console.log(myAge < 45);
console.log(myAge <= 45);
console.log(myAge <= 40);
console.log(myAge <= 35);
```