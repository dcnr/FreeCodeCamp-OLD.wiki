Objects are just a collection of key(or property)/value pairs.

```js
var myObj = {
  key : 'value',
};
```
And there are two ways to access the values.

1. Using dot `.`
2. Using bracket `[]`

## Using Dot
The `.` dot is used for when you know the key or property name.

```js
var agent = {
  firstName: 'Jason',
  lastName: 'Bourne'
};

// to get Jason
var result = agent.firstName; // result is now Jason

// to get Bourne
var result = agent.lastName;  // result is now Bourne
```

### Using Brackets
There are two ways to use the `[]` for accessing object property. Using the same object:

```js
var agent = {
  firstName: 'Jason',
  lastName: 'Bourne'
};
```

#### First method
The first one is like the dot `.` notation

```js
// to get Jason
var result = agent['firstName']; // result is now Jason
```
Note how the property name is in `''`. `'firstName'` is used as string literal, and is the same as `agent.firstName`. (In this case. you know the name of the property, which for this example is `firstName`)

You can also use double quotes `""` instead of single quotes `''`.

#### Second method
The second method is to use the `[]` with a variable.

```js
var property = 'lastName';
var result = agent[property]; // result is now Bourne

property = 'firstName';
var result = agent[property]; // result is now Jason
```
Note that there are no `''` around `property`. This signifies that `property` is a variable and its 'value' will be used as the property name to look up in your object.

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
