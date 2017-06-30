# Welcome to the Javascript-variable-hoisting- wiki!

Variable hoisting in Javascript describes the usage of variables within a scope. They are different scopes in Javascript and the language supports _lexical scoping_ but not _block scoping_ which means that variables are _function-scoped_ rather than _block-scoped_. 

An example for function scoped could be:

```javascript
function outerFunction()
{
	for(var i = 0; i < 5; i++)
	{
		n = i * 2;
	}
	
	var n;
	
	function innerFunction()
	{
		var t = 10;
	}
	
	//n = 8 & i = 5
	alert("n:" + n + ", i:" + i );
	
	//ReferenceError: t is not defined
	alert("t:" + t);
}


outerFunction();
```
There are in sum three variables within _**outerFunction**_. Two of those can be reached by _**outerFunction**_ but _**innerFunction **_ does not allow an access to its own variables, because of _function scoped_ property. In consequence there will be a _ReferenceError_ when trying to access varaible _**t**_. Also variable _**n**_ 



STILL IN WORK!
