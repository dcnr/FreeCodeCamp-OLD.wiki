Objects are just a collection of key(or property)/value pairs.

```js
var myObj = {
  key : 'value',
};
```

####Two ways to access object values through properties. `.` and `[]`

Example Object:
```js
var agent = {
  firstName = "Jason",
  lastName = "Bourne"
};
```
------------------
####Using the Dot `.`
You use `.` if you know and want to use the property name.
```js
var result = agent.firstName; // result is Jason
```
------------------
####Using the `[]`
There are two ways to use `[]`
* First one is like the `.` where you use the literal property name
```js
var result = agent["firstName"]; // result is Jason
```
Notice that the `firstName` is quoted so it's a string.
* The second way is with variables.
```js
var propertyIWant = 'lastName';
var result = agent[propertyIWant];
```
Here instead of directly putting the property we want, we are assigning
it to a variable first. Note that in `agent[propertyIWant]`, `propertyIWant`
is not quoted so it is treated as a variable.

------------------
The `[]` is also used if your property name is not a valid variable name.
For example it has spaces or starts with a number.

-------
### A Little More Complex Structure
Since you can nest objects, you can also access them the same way.

```js
var backpack = {
  food: {
    fruits: ['Apple', 'Persimmon', 'Gooseberry'],
    candies: ['Nougat', 'Gum', 'Toffee']
  },
  clothes: [
    'Shirt',
    'Pants',
    {
      Underpants: ['Boxers', 'Briefs', 'Thongs']
    }
  ]
};

/* dot notation */
backpack.food.candies[2]; // 'Toffee'
backpack.clothes[2].Underpants[2]; // 'Thongs'


/* bracket with string literal */
backpack['food']['candies'][2]; // 'Toffee'
backpack['clothes'][2]['Underpants'][2]; // 'Thongs'


/* bracket with variables */
var item = 'food';
var type = 'fruits';

backpack[item][type]; // ['Apple', 'Persimmon', 'Gooseberry']
backpack[item][type][0]; // 'Apple'

item = 'clothes';
type = 'Underpants';

backpack[item][2][type]; // ['Boxers', 'Briefs', 'Thongs']
backpack[item][2][type][1]; // 'Briefs'
```
