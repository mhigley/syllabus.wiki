Not as common, far more elegant solutions.  

```javascript
var s = "JavaScript syntax highlighting";
alert(s);
```



1. Alert box -  
	Synchronous, forcing user to interact with  
	alert       ('Hello there.  \nNew line');  
	^function   ^parameter      ^line break  

2. Confirm box -  
	Provides a boolean feedback. True or False.  
	A variable can store that answer.  
```javascript
var c = confirm('are you sure?');    
alert(c);
```
      ^surrounding the `c` with quotes makes a string!!  

3. Prompt box -  
  Enables textual feedback from user.  
  A variable can store that string.  
```javascript
var name = prompt('please enter your name');
    if(name !== ''){
    alert('Hello ' + name);
}
```