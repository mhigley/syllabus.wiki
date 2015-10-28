You can concatenate from the start of a string, from the end of a string or in between strings.  

Within a concatenated string, an order of operations can be set to do math with numbers before being concatenated.  

Can concatenate any number of additional data types as well.  

```javascript
var myName = "Matt",
    myAge = 40,
    availToday = false;

console.log("My name is "+myName+" and my age is "+ (myAge / 2) + ".  Available today: " + availToday);
```