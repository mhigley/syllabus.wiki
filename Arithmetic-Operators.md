* `+` (addition)
* `-` (subtraction)
* `*` (multiplication)
* `/` (division)
* `%` (modulus -or- remainder)

Group operations with parenthesis to override standard order of operations.  
> ![PEMDAS](https://raw.githubusercontent.com/mhigley/edc/master/syllabus/pemdas.gif)


###### example:
```javascript 
var num1 = 50,
	num2 = 100,
	num3 = 2,
	num4 = 16,
	num5 = 5;

console.log(num1 + num2 / num3); // equals 100
console.log((num1 + num2) / num3); // equals 75
console.log(num4 % num5); // equals 1
```
***
* `++x` or `x++` (increment)
* `--x` of `x--` (decrement)  

###### example:
```javascript
// prefix
var a = 2;
b = --a; // a = 1, b = 1

// postfix 
var x = 3;
y = x--; // y = 3, x = 2
```
***
* `-x` (unary negation)  

###### example:
```javascript
var x = 5;
y = -x; // y = -5, x = 5
```
***
* `+x` (unary plus)  

###### example:
```javascript
+7     // 7
+"7"   // 7
+true  // 1
+false // 0
+null  // 0
+undefined // NaN
```