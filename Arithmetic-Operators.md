* `+` (addition)
* `-` (subtraction)
* `*` (multiplication)
* `/` (division)
* `%` (modulus -or- remainder)

Group operations with parenthesis to override standard order of operations.  
> ![PEMDAS](https://raw.githubusercontent.com/mhigley/edc/master/syllabus/pemdas.gif)

***
###### example:
```javascript 
var num1 = 50,
	num2 = 100,
	num3 = 2,
	num4 = 16,
	num5 = 5;

console.log(num1 + num2 / num3);
console.log((num1 + num2) / num3);
console.log(num4 % num5);
```