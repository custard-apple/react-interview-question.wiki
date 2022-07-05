Welcome to the react-interview-question wiki!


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