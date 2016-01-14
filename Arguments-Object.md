 Let's say I have a function called `myFunc()`
```js
function myFunc(arg1, arg2) {
 /* more code here */
}
```
I would then use my function like this:
```js
myFunc('hello', 'world');

// inside myFunc
arg1 is 'hello'
arg2 is 'world'
```
 But I can also do it like this:
```js
myFunc('hello', 'world', 'hi');
```
 Now I only have two arguments on `myFunc` which is `arg1`, and `arg2` how do I acess `'hi'`?

 That's where we use the Arguments Object.

 It's automatically created for you inside every function you call and 'holds' all the arguments you sent to your function.

 It's array-like which means, you can access it like arrays with bracket notation, and it has a length property but it does not have any methods.

```js
myFunc('hello', 'world', 'hi');

// inside myFunc()
arguments[0] is 'hello'
arguments[1] is 'world'
arguments[2] is 'hi'
arguments.length is 3

// additionally
arg1 is 'hello'
arg2 is 'world'
/* but you have to access 'hi' with arguments[2]
because myFunc only declared (arg1, arg2) */
```
So if my function is:
```js
function myFunc() { // no named arguments!
  /* more code here */
}
```
I can still do
```js
myFunc('hello', 'world', 'hi');
```
and inside `myFunc()`
```js
arguments[0] is 'hello'
arguments[1] is 'world'
arguments[2] is 'hi'
arguments.length is 3
```

***

### But watch out!
Since it is automatically created for you, **it is different for every function, including every functions inside your functions (e.g. using array methods like map or filter).**,

```js
function myFunc() { // no named arguments
  // arguments[0] is 'hello'
  // arguments[1] is 'world'

  function insideFunc() { // another function inside myFunc
    // arguments[0] is not 'hello'
    // arguments[1] is not 'world'
  }

  array.filter(function(currVal, index) {
    // arguments[0] is not 'hello' but currVal
    // argumetns[1] is not 'world' but index
  }
}

myFunc('hello', 'world');