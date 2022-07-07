Welcome to the react-interview-question wiki!

### `Write a program to find duplicated in an array ?`
```
let ar = ["apple","apple","mango","mango","mango","mango","grapes","grapes","mango"];
output: {apple: 2, mango: 5, grapes: 2}

a. using map 
var final = {};
ar.map((item) => {
    
    final[item] = final[item] ? final[item]+1 : 1;
    
    return final;
})
console.log(final)

b. using forEach
var final = {};
ar.forEach(function (x) { 
    final[x] = (final[x] || 0) + 1; 
});
console.log(final)
```

### `Write a program to change label on button from Play to Stop and vice-versa ?`
```
import React, { useState } from "react";

export default function App() {
  const [label, setLabel] = useState("Play");
  const changeLabel = () => {
    if( label === "Play" ){
      setLabel("Stop");
    } else {
      setLabel("Play");
    }
  };
  return (
    <div className="App">
      <button className="btn-play" onClick={changeLabel}>
      {label}
      </button>
    </div>
  );
}

```

### `What is Hoisting ?`
```
console.log(aa)
var aa = 5
undefined
undefined

console.log(ab)
let ab = 5
Uncaught ReferenceError: ab is not defined at <anonymous>:1:13
```


### `What is Call, Apply & Bind?`
```
Call invokes the function and allows you to pass in arguments one by one.

Apply invokes the function and allows you to pass in arguments as an array.

Bind returns a new function, allowing you to pass in a this array and any number of arguments.
```
**Call Vs Apply Vs Bind Examples**

```
var person1 = {firstName: 'Jon', lastName: 'Kuperman'};
var person2 = {firstName: 'Kelly', lastName: 'King'};

function say(greeting) {
    console.log(greeting + ' ' + this.firstName + ' ' + this.lastName);
}
```

**CALL**

```
say.call(person1, 'Hello'); // Hello Jon Kuperman
say.call(person2, 'Hello'); // Hello Kelly King

say.call(person1, ['Hello']); // Hello Jon Kuperman
say.call(person1, ['Hello', 1, 2, 3]); // Hello,1,2,3 Jon Kuperman
```
**APPLY**
```
say.apply(person1, ['Hello']); // Hello Jon Kuperman
say.apply(person2, ['Hello']); // Hello Kelly King

say.apply(person1, 'Hello'); // Uncaught TypeError: CreateListFromArrayLike called on non-object

say.apply(person1, ['Hello']); // Hello Jon Kuperman
```
**BIND**
```
(say.bind(person1, ['Hello']))(); //Hello Jon Kuperman

(say.bind(person1, 'Hello'))(); // Hello Jon Kuperman

   OR

var sayHelloJon = say.bind(person1);
var sayHelloKelly = say.bind(person2);

sayHelloJon(); // undefined Jon Kuperman
sayHelloKelly(); // undefined Kelly King

var sayHelloJon = say.bind(person1, ['Hi']);
sayHelloJon() // Hi Jon Kuperman

var sayHelloJon = say.bind(person1, ['Hi', 'ye']);
sayHelloJon() // Hi,ye Jon Kuperman

var sayHelloJon = say.bind(person1, ['Hi', 'ye', 'fgdfhfhg']);
sayHelloJon() // Hi,ye,fgdfhfhg Jon Kuperman 

var sayHelloJon = say.bind(person1, 'Hi', 'ye', 'fgdfhfhg');
sayHelloJon() //Hi Jon Kuperman
```

### `What is Function binding or Function Borrowing ?`
```
With the bind() method, an object can borrow a method from another object.

1. Function Borrowing
The member object borrows the fullname method from the person object:

const person = {
  firstName:"John",
  lastName: "Doe",
  fullName: function () {
    console.log(this.firstName + " " + this.lastName);
  }
}

const member = {
  firstName:"Hege",
  lastName: "Nilsen",
}
 
person.fullName.bind(member)();
OR  
let fullName = person.fullName.bind(member);
console.log(fullName())

=> Output: Hege Nilsen

2. Preserving this
When passing object methods as callbacks, for instance to setTimeout, there’s a known problem: "losing this".
Sometimes the bind() method has to be used to prevent loosing this.

const person = {
  firstName:"John",
  lastName: "Doe",
  display: function () {
     console.log(this.firstName + " " + this.lastName);
  }
}

setTimeout(person.display, 3000); // undefined undefined

=> Output: undefined undefined

Here the output will be undefined undefined 
Once a method is passed somewhere separately from the object – this is lost.
The method setTimeout in-browser is a little special: it sets this=window for the function call
So for this.firstName it tries to get window.firstName, which does not exist. In other similar cases, usually this just becomes undefined.

JS Functions provide a built-in method [bind](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function/bind) 
that allows to fix this.

The basic syntax is:
let boundFunc = func.bind(context);
The result of func.bind(context) is a special function-like “exotic object”, that is callable as function and 
transparently passes the call to func setting this=context.

In other words, calling boundFunc is like func with fixed this.

In the following example, the bind() method is used to bind person.display to person.
const person = {
  firstName:"John",
  lastName: "Doe",
  display: function () {
     console.log(this.firstName + " " + this.lastName);
  }
}

setTimeout(person.display.bind(person), 3000); // John Doe after 1 sec

=> Output: John Doe
```

### `What is typeOf ?`
```
class Car {
  constructor(name, year) {
    this.name = name;
    this.year = year;
  }
}

typeof Car
'function'

typeof Car.prototype
'object'

typeof Car.name
'string'

var a = function(){};
typeof(a)
'function'

typeof(a.prototype);
'object'

typeof(a.length)
'number'

typeof(undefined)
'undefined'

typeof(null)
'object'

typeof(true)
'boolean'

typeof('')
'string'
```


