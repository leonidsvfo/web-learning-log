# JavaScript Objects: more in deep

## 1. What is an object

An object is a container that groups related data together under names. Instead of keeping separate variables such as `userName`, `userAge` and `userEmail`, you can store everything in a single object, where each piece of data is stored under a label called a **key**. Each key is paired with a **value**, and together they form a **property**.

You can picture an object as a cabinet with labeled files: every piece of data lives in its own file, and you find it by reading the label.

Keys are strings (or symbols), while values can be anything: numbers, text, booleans, arrays, functions, even other objects. This is what sets objects apart from **primitives** (string, number, boolean...), which hold just one simple value. Objects hold collections of data and more complex entities. Arrays and functions are objects too, so objects show up in almost every part of the language.

## 2. Creation

There are two ways to create an empty object. The first, **object literal**, uses curly braces and is the one you will use almost always. The second, **object constructor**, does the same thing but is longer and rarely used.

```js
let user = {};            // object literal (the usual way)
let user = new Object();  // object constructor (not recommended)
```

## 3. Properties inside the literal

You don't have to start with an empty object: you can put properties inside the braces right away, written as `key: value` pairs separated by commas. The colon separates the name from its value, and the comma separates one property from the next.

If a key is made of more than one word, it has to be wrapped in quotes, otherwise JavaScript wouldn't know where the name ends. You are also allowed to leave a comma after the last property (a "trailing comma"). It looks odd, but it makes it easier to add, remove or reorder lines later, because every line looks the same.

```js
let user = {
  name: "John",          // key "name", value "John"
  age: 30,
  "likes birds": true,   // multiword key: must be quoted
};                       // trailing comma is allowed
```

The general pattern is always the same, whatever the object contains:

```js
const objectName = {
  member1Name: member1Value,
  member2Name: member2Value,
};
```

## 4. Accessing properties

Once an object exists, you need a way to read what is inside it. JavaScript gives you two notations, and each has its place.

### Dot notation

This is the simplest and most readable form: you write the object name, a dot, and the key. The object acts like a namespace, so you always have to start from its name to reach what is inside.

```js
user.name;     // "John"
user.age;      // 30
```

The limit is that the key must look like a valid variable name: no spaces, it can't start with a digit, and it can't contain special characters other than `$` and `_`.

### Bracket notation

Square brackets work with any string, including keys that dot notation can't handle. Their real strength is that what goes inside the brackets can be an expression or a variable, so the key can be decided while the program is running (for example from user input).

```js
user["likes birds"];   // works with any string

let key = "name";
user[key];             // key taken from a variable
user.key;              // WRONG: looks for the literal key "key" -> undefined
```

Be careful with that last line: dot notation never looks inside variables. `user.key` means "the property literally called key", not "the property whose name is stored in the variable `key`".

**Rule of thumb:** use dot notation when the key is known and simple, and switch to brackets when the key is dynamic or unusual.

## 5. Modifying: add, change, delete

Objects are not frozen after creation. You can add new properties, update existing ones and remove them whenever you want. Assigning to a key that exists updates it, while assigning to a key that doesn't exist creates it. Brackets are also what lets you add a property whose name comes from a variable, something dot notation can't do. To remove a property completely, use the `delete` operator.

```js
user.isAdmin = true;        // add
user.age = 45;              // update
user["eyes"] = "hazel";     // add (bracket)
user[myVar] = myValue;      // add with a dynamic name (bracket only)
delete user.age;            // delete
delete user["likes birds"]; // delete (bracket)
```

## 6. Methods and `this`

When the value of a property is a function, that property is called a **method**. It is how an object gets the ability to do something with its own data, not just store it. The other properties, the ones that simply hold data, are what we usually call the properties of the object.

Inside a method you often need to refer to the object itself, and that is what `this` is for. It means "the object this method was called on". Because of that, the same method definition can work for many different objects, each time using its own data.

```js
const person = {
  name: "Bob",
  age: 32,
  introduceSelf() {                         // shorthand syntax
    console.log(`Hi! I'm ${this.name}.`);
  },
  // equivalent long form: introduceSelf: function () {...}
};

person.introduceSelf();   // "Hi! I'm Bob."
```

The shorthand `introduceSelf() {...}` is just a shorter way of writing `introduceSelf: function () {...}`, and it is the one most people use.

## 7. Nested objects

A property's value can itself be an object or an array, which lets you build structured data with several levels. To reach the inner values, you simply chain the access operators one after the other, going one level deeper at each step.

```js
const person = {
  name: { first: "Bob", last: "Smith" },
  hobbies: ["chess", "music"],   // an array as a value
};

person.name.first;               // "Bob" (chain the dots)
person["name"]["last"];          // "Smith"
person.hobbies[0];               // "chess"
```

## 8. Shortcuts when creating objects

These two features don't add new abilities, but they save typing and make the code cleaner.

### Computed properties

Sometimes the name of a property isn't known in advance and depends on a variable. Putting the variable in square brackets inside the literal tells JavaScript to use its value as the key. It does the same as creating an empty object and assigning with brackets afterwards, but it looks neater, and you can use full expressions inside the brackets.

```js
let fruit = "apple";
let bag = { [fruit]: 5 };                  // { apple: 5 }
let bag2 = { [fruit + "Computers"]: 5 };   // { appleComputers: 5 }
```

### Property value shorthand

It is very common to build an object from variables that already have the same name as the keys you want. In that case you can write the name once instead of repeating it, and JavaScript understands that it is both the key and the variable that holds the value. You can mix shorthand and normal properties in the same object.

```js
function makeUser(name, age) {
  return { name, age };   // same as { name: name, age: age }
}
```

## 9. Property name limitations

Property names are much more flexible than variable names. Reserved words such as `for`, `let` or `return` can't be used as variable names, but they are perfectly fine as keys.

```js
const obj = { for: 1, let: 2, return: 3 };
```

Keys that are not strings are automatically converted into strings. For example, the number `0` becomes the string `"0"`, so `obj[0]` and `obj["0"]` point to the same property.

There is one special case, `__proto__`: you can't set it to a value that isn't an object, because it has a special role in how JavaScript handles inheritance. You will meet it again when studying prototypes.

## 10. Checking if a property exists

Reading a property that doesn't exist doesn't throw an error: it just gives you `undefined`. So the easiest check is to compare the result with `undefined`.

```js
user.noSuchProperty === undefined;   // true if missing (no error thrown)
```

There is also the `in` operator, which asks directly "does this object have a property with this name?". The name on the left must be a string, so it goes in quotes. If you leave out the quotes, JavaScript treats it as a variable and uses the name stored inside it.

```js
"age" in user;                       // true / false
let key = "age";
key in user;                         // no quotes = name taken from the variable
```

Why do we need `in` if comparing with `undefined` works? Because of one edge case: a property can exist and still hold the value `undefined`. Comparing with `undefined` would wrongly say that it doesn't exist, while `in` answers correctly. In practice this is rare, since `null` is normally used for "empty" or "unknown" values.

```js
let obj = { test: undefined };
obj.test;          // undefined (ambiguous)
"test" in obj;     // true (it really exists)
```

## 11. Iterating over keys: `for..in`

To go through all the properties of an object one by one, there is a special loop called `for..in`. It is completely different from the classic `for(;;)` loop. At every round, the loop variable holds the name of one key, and you use bracket notation to get the matching value (dot notation wouldn't work, as explained in section 4).

```js
for (let key in user) {
  console.log(key);        // the key name
  console.log(user[key]);  // the value (needs brackets)
}
```

**In what order do the keys come out?** Objects are ordered in a special way:
1. First come the **integer** keys (strings that convert to an integer and back without changing, like `"49"`), sorted in ascending order.
2. Then all the other keys, in the order they were **created**.

This can be surprising: if you store phone codes like `"49"`, `"41"` and `"1"`, they will come out as 1, 41, 49 regardless of how you wrote them. A common trick is to add a `+` in front (`"+49"`), which makes the key a non-integer and so keeps the insertion order.

## 12. Objects vs primitives: copy or reference

This is one of the most important ideas about objects, and it explains many surprising bugs.

**Primitives are copied by value.** When you assign a primitive variable to another one, the second variable gets its own independent copy. Changing one doesn't affect the other.

```js
let data = 42;
let dataCopy = data;
dataCopy = 43;
console.log(data);      // 42
```

**Objects are copied by reference.** A variable holding an object doesn't contain the object itself, only a reference that points to it. When you assign it to another variable, you copy the reference, so both variables point to the same object. Changing the object through one of them is visible through the other.

```js
const obj = { data: 42 };
const objCopy = obj;
objCopy.data = 43;
console.log(obj);       // { data: 43 }  (same object)
```

This also explains why `const` works the way it does with objects: it prevents you from **reassigning** the variable to something else, but it doesn't stop you from **mutating** the object it points to.

The same behavior applies when you pass arguments to a function. A function that receives an object can modify the original, while a function that receives a primitive only modifies its own copy.

```js
function increaseCounterObject(o) { o.counter += 1; }   // changes the original
function increaseCounterPrimitive(p) { p += 1; }        // changes only the copy
```

One last detail: **mutating** an object and **reassigning** a variable are two different things. If several variables point to the same object, mutating it changes it for all of them. But reassigning one variable to a brand new object only changes that variable, and the others keep pointing to the old one.

```js
let animal = { species: "dog" };
let dog = animal;
animal = { species: "cat" };   // new object: `dog` is unaffected
console.log(dog);              // { species: "dog" }
```
---
Sources: javascript.info/object · MDN "JavaScript object basics" · The Odin Project "Object Basics"
