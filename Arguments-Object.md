### First Things First

Let's say I have a function named `say()`

```js
function say(firstName, lastName) {
  return "My name is " + firstName + " " + lastName + ".";
}
```

To use function `say()` I would call it like this

```js
say("John", "Roe");
```

And it will return

```js
My name is John Roe.
```

The arguments we passed to `say()` are mapped like so:

```js
function say(firstname, lastname) { return "My ..." /* etc */ }
                ^          ^
                |          |
                |       +--+
                |       |
         say("John", "Roe");
```

That's why inside our function:

```js
firstName // is John
lastName // is Roe

return "My name is " + firstName + " " + lastName + ".";
// becomes
return "My name is " + "John" + " " + "Roe" + ".";
```

This is how we usually use our functions. But what if we wanted to "send more data" to our function? What if for example, we also wanted to say our favorite color?

We would have to add another parameter (or argument) to our function `say()`

```js
function say(firstName, lastName, favoriteColor) {
  var sentence = "My name is " + firstName + " " + lastName +
    " and I love the color " + favoriteColor ".";

  return sentence;
}
```

To use it:

```js
say("John", "Roe", "Red");
```

And it will return:

```js
My name is John Roe and I love the color Red.
```

**But what if we wanted to add more arguments?**

Should we modify our function again?
We could probably use an array or another data structure.

But the point of this wiki is to teach about the **Arguments Object**.

------

### The Arguments Object

As we have seen in our **First Things First** section, "data (arguments) passed to the function"
is "mapped" in the order they were used.

In JavaScript, each function has an **arguments object**. It is an object *like
an array, but is not an array*. It acts like an array in that you can use the
bracket notation to access its elements and that it has a `length` property but
it does not have any array methods (like `.map`, `.reduce`, etc).

*So we know it is like an array but what is the arguments object really?*

The arguments object contains **all** the arguments you passed on to our function.
**_And it is automatically created for you._**

Going back to our original function `say()`

```js
function say(firstName, lastName) {
  return "My name is " + firstName + " " + lastName + ".";
}
```

Aside from `firstName` and `lastName` we now also know that there is an *arguments
object* and it is aptly named `arguments`.

If we call our function again

```js
say("John", "Roe");
```

Inside our function we have the variables

```js
firstName // John
lastName // Roe

/* and the arguments object */
arguments[0] // John
arguments[1] // Roe
```

This means that we now have access to all the arguments passed to our function
even if they do not have a named argument (like `firstName` or `lastName`).

We can rewrite our function `say()` to this

```js
function say() { // no named argument like firstName and lastName !!
  return "My name is " + arguments[0] + " " + arguments[1] + ".";
}

say("John", "Roe"); // call our function
```

And it will still return

```js
My name is John Roe.
```

Because in our function `say()` we have our arguments object

```js
arguments[0] // John
arguments[1] // Roe
```

Of course we can still use named arguments in conjunction with the
arguments object. Let's take our function `say()` with favorite color version.

Remove the `favoriteColor` argument, and use the arguments object.

```js
function say(firstName, lastName) { // no favoriteColor !
  var sentence = "My name is " + firstName + " " + lastName +
    " and I love the color " + arguments[2] ".";

  return sentence;
}

say("John", "Roe", "Red"); // call our function
```

And it will still return

```js
My name is John Roe and I love the color Red.
```

To examine our function `say()` with favorite color, in our function we
have the variables

```js
firstName // John
lastName // Roe

/* arguments object */
arguments[0] // John
arguments[1] // Roe
arguments[2] // Red
```

---------------

#### In Closing

The examples I have given are trivial and simple, but I hoped it explained
the concept of the **arguments object**

**There is something to watch out for though!**

Since the arguments object is automatically created for every function you
make or call, the arguments object is **different** for every one of them.

```js
function myFunc() {
  /* arguments object for myFunc
    arguments[0] = [1, 2, 3]
    arguments[1] = [4, 5, 6]
  */


  // a function inside myFunc
  function insideMyFunc() {
    /* arguments object for insideMyFunc
      arguments[0] = hello
      arguments[1] = world
    */
  }

  insideMyFunc("hello", "world"); // call insideMyFunc
}

myFunc([1, 2, 3], [4, 5, 6]); // call myFunc
```

This applies to all functions, including the functions like array methods.

```js
function sumNumbers(numbersArray) {
  /* arguments object for sumNumbers
    arguments[0] = [1, 2, 3, 4, 5]
  */

  var total = numbersArray.reduce(function(previousNum, currNum, currIndex, numbersArray) {
    /* arguments object in this function
     arguments[0] = previousNum
     arguments[1] = currNum
     arguments[2] = currIndex
     arguments[3] = numbersArray
    */

    return previousNum + currNum;
  });

  return total;
}

sumNumbers([1, 2, 3, 4, 5]); // call sumNumbers
```
