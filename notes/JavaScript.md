# JavaScript: Organizing Code with Objects (Syntax Reference)

## 1. Creating an object (object literal)

```js
const book = {
  title: "Dune",
  pages: 412,
  isRead: false,
  "publication year": 1965, // a key with spaces needs quotes
};
```

- Curly braces `{}` create the object.
- Each property is a `key: value` pair.
- Commas separate properties. A trailing comma is allowed.

---

## 2. Accessing properties

### Dot notation

```js
console.log(book.title); // "Dune"
console.log(book.pages); // 412
```

### Bracket notation

```js
console.log(book["title"]);            // "Dune"
console.log(book["publication year"]); // 1965
```

Use bracket notation when the key has spaces or is stored in a variable.

### Variables as keys

```js
const key = "pages";

console.log(book[key]); // 412 (uses the value of `key`)
console.log(book.key);  // undefined (looks for a property named "key")
```

---

## 3. Changing and adding properties

```js
book.isRead = true;            // change a value
book.author = "Frank Herbert"; // add a property
book["pages"] = 500;           // bracket notation works too
```

`const` stops you from reassigning the variable, but you can still change the object's contents.

```js
book.title = "Emma"; // OK
book = {};           // TypeError
```

---

## 4. Objects as data structures

### Separate variables

```js
const firstPlayerName = "Ada";
const firstPlayerScore = 3;
const secondPlayerName = "Alan";
const secondPlayerScore = 5;
```

### Grouped in objects

```js
const firstPlayer = { name: "Ada", score: 3 };
const secondPlayer = { name: "Alan", score: 5 };
```

The object name works as a **namespace**: both players can have a `name` property without conflicts.

---

## 5. Passing objects to functions

```js
function announceWinner(player) {
  console.log(`${player.name} wins with ${player.score} points!`);
}

announceWinner(secondPlayer); // "Alan wins with 5 points!"
```

One object argument replaces several separate ones. Backticks and `${}` form a **template literal**.

---

## 6. Methods

### Function as a property

```js
const lamp = {
  isOn: false,
  toggle: function () {
    this.isOn = !this.isOn;
  },
};
```

### Method shorthand

```js
const lamp = {
  isOn: false,
  toggle() {
    this.isOn = !this.isOn;
  },
};
```

### Calling a method

```js
lamp.toggle();
console.log(lamp.isOn); // true
```

---

## 7. The `this` keyword

In a method call, `this` refers to the object the method was called on.

```js
const product = {
  name: "Keyboard",
  price: 50,

  applyDiscount(percent) {
    this.price *= 1 - percent / 100;
  },

  getSummary() {
    return `${this.name}: €${this.price}`;
  },
};

product.applyDiscount(10);
console.log(product.getSummary()); // "Keyboard: €45"
```

`a *= b` is short for `a = a * b`.

### Arrow functions and `this`

Arrow functions don't get their own `this`, so avoid them for methods that need it.

```js
const user = {
  name: "Sam",
  wrong: () => console.log(this.name), // not "Sam"
  right() {
    console.log(this.name); // "Sam"
  },
};
```

---

## 8. Objects for abstract concepts

An object can also represent a system, such as a game, with both its state and its actions.

```js
const counterGame = {
  score: 0,
  target: 3,

  addPoint() {
    this.score += 1;
    if (this.hasWon()) {
      console.log("You win!");
    }
  },

  hasWon() {
    return this.score >= this.target;
  },

  reset() {
    this.score = 0;
  },
};

counterGame.addPoint();
counterGame.addPoint();
counterGame.addPoint(); // "You win!"
counterGame.reset();
```

Inside an object, one method calls another with `this.methodName()`.

---

## 9. Underscore properties

```js
const account = {
  _balance: 100, // "please don't touch this from outside"

  deposit(amount) {
    this._balance += amount;
  },

  getBalance() {
    return this._balance;
  },
};

account.deposit(50);
console.log(account.getBalance()); // 150
```

The `_` prefix is **only a convention**. `account._balance` is still accessible and editable.

---

## 10. Objects as machines

You can think of an object as a machine:

| Part of the object | Role in the machine |
|---|---|
| Properties | Its current state |
| Methods | Its buttons and controls |
| `_` properties | Internal parts you shouldn't touch |

---

## Quick reference

| Task | Syntax |
|---|---|
| Create an object | `const obj = { key: value };` |
| Read a property | `obj.key` or `obj["key"]` |
| Use a variable as key | `obj[variable]` |
| Add or change a property | `obj.key = value;` |
| Define a method | `name() { ... }` |
| Call a method | `obj.name();` |
| Access the object from a method | `this.key` |

---

# Prototypes, Inheritance and `this` in JavaScript

## 1. Prototypes explained

You often have an object that works and want another one that is **similar, with something extra**, without copying everything. JavaScript does this by linking objects together.

Each object has a hidden link, called `[[Prototype]]`, to another object (or to `null`). The linked object is called the **prototype**.

The rule: *if you ask an object for a property it does not have, JavaScript looks for it in the prototype.*

```js
let animal = {
  eats: true,
  walk() {
    console.log("I walk");
  }
};

let rabbit = Object.create(animal);
rabbit.jumps = true;

console.log(rabbit.jumps); // true  (its own)
console.log(rabbit.eats);  // true  (from animal)
rabbit.walk();             // "I walk" (method from animal)
```

Nothing is copied. `rabbit` **consults** `animal` when it needs to.

---

## 2. Linking a prototype

| Syntax | When to use it |
|---|---|
| `Object.create(proto)` | create a new object with that prototype |
| `Object.getPrototypeOf(obj)` | read the prototype |
| `Object.setPrototypeOf(obj, proto)` | change it on an existing object |
| `{ __proto__: proto }` | inside the braces, at creation time |
| `obj.__proto__` | old form: recognize it, avoid writing it |

---

## 3. The prototype chain

A prototype can have its own prototype. The search climbs one step at a time and stops at the **first** match.

```js
let animal = { eats: true };

let rabbit = Object.create(animal);
rabbit.jumps = true;

let longEar = Object.create(rabbit);
longEar.earLength = 10;

console.log(longEar.jumps); // true, from rabbit
console.log(longEar.eats);  // true, from animal
console.log(longEar.fly);   // undefined, not found anywhere
```

```
longEar → rabbit → animal → Object.prototype → null
```

`Object.prototype` is at the top, followed by `null`. That is why every object can use methods such as `hasOwnProperty`.

Two limits: the chain cannot form a loop, and each object has only **one** direct prototype.

---

## 4. Reading vs. writing

The prototype is used for **reading**. Writing and deleting act on the object itself.

```js
let user = { name: "John" };
let admin = Object.create(user);

console.log(admin.name); // "John"  (read from user)

admin.name = "Alice";    // creates name on admin

console.log(admin.name); // "Alice"
console.log(user.name);  // "John"  (untouched)

delete admin.name;
console.log(admin.name); // "John"  (the inherited one shows again)
```

### The exception: setters

If the prototype has a `set`, the assignment **runs that function**.

```js
let user = {
  name: "John",
  surname: "Smith",
  get fullName() {
    return `${this.name} ${this.surname}`;
  },
  set fullName(value) {
    [this.name, this.surname] = value.split(" ");
  }
};

let admin = Object.create(user);

admin.fullName = "Alice Cooper"; // the setter runs

console.log(admin.fullName); // "Alice Cooper"
console.log(user.fullName);  // "John Smith"
```

---

## 5. The shared object trap

`push` is not an assignment: it first **reads** the array, then modifies it.

```js
let hamster = {
  stomach: [],
  eat(food) {
    this.stomach.push(food);
  }
};

let speedy = Object.create(hamster);
let lazy = Object.create(hamster);

speedy.eat("apple");
console.log(lazy.stomach); // ["apple"]  problem!
```

The fix is to give each one its own array, before feeding them:

```js
speedy.stomach = [];
lazy.stomach = [];
```

**Practical rule:** methods go on the prototype, personal data goes on each object.

---

## 6. The `this` keyword

`this` depends on **how a function is called**, not on where it is written. Arrow functions are the exception.

### a) Method call: the object before the dot

```js
let animal = {
  sleep() {
    this.isSleeping = true;
  }
};
let rabbit = Object.create(animal);

rabbit.sleep();
console.log(rabbit.isSleeping); // true
console.log(animal.isSleeping); // undefined
```

### b) Plain function call

With no object involved, `this` is the global object (`window` in browsers). In strict mode it is `undefined`.

```js
function whoAmI() {
  "use strict";
  console.log(this);
}
whoAmI(); // undefined
```

### c) The "detached" method

A method **does not belong** to its object. The object only holds a reference to the function. `this` is decided at the moment of the call.

```js
let car = {
  brand: "Honda",
  getBrand() {
    return this.brand;
  }
};

console.log(car.getBrand()); // "Honda": car is before the dot

let f = car.getBrand;        // copies the function only, not car
console.log(f());            // no dot, so the link to car is lost
```

What `f()` does depends on the mode:

| Mode | `this` inside `f()` | Result |
|---|---|---|
| non-strict | global object | `undefined` (there is no global `brand`) |
| strict (also modules and classes) | `undefined` | `TypeError` |

Compare the two lines:

```js
car.getBrand();  // look up the function AND call it on car
car.getBrand;    // only look up the function
```

#### Where it happens in real code

You rarely write `let f = car.getBrand` on purpose. It usually happens when you **pass a method as a callback**.

**Timers**

```js
let user = {
  username: "anna",
  greet() {
    console.log(`Hi ${this.username}`);
  }
};

setTimeout(user.greet, 1000); // "Hi undefined"
```

`setTimeout` receives only the function. One second later it calls it without `user`.

**Event listeners**

```js
button.addEventListener("click", user.greet); // "Hi undefined"
```

Here the browser calls the function with `this` set to the **button**.

**Array methods**

```js
let printer = {
  prefix: ">",
  print(item) {
    console.log(this.prefix + " " + item);
  }
};

["a", "b"].forEach(printer.print); // prefix is lost
```

**Destructuring**

```js
let { greet } = user;
greet(); // same problem: greet is now a standalone function
```

#### Three ways to fix it

**1. Wrapper arrow function**

```js
setTimeout(() => user.greet(), 1000); // "Hi anna"
```

The call inside is `user.greet()`, so `user` is before the dot again.

**2. `bind`**

```js
setTimeout(user.greet.bind(user), 1000); // "Hi anna"
```

`bind` creates a new function permanently tied to `user`.

**3. A second argument, when the method offers one**

```js
["a", "b"].forEach(printer.print, printer); // "> a", "> b"
```

**Fix 1 and fix 2 are not identical.** The wrapper looks up `user` when it runs; `bind` captures the object immediately.

```js
let person = { username: "anna", greet() { console.log(this.username); } };

let viaArrow = () => person.greet();
let viaBind = person.greet.bind(person);

person = { username: "mark", greet() { console.log(this.username); } };

viaArrow(); // "mark"  (reads the variable now)
viaBind();  // "anna"  (still tied to the old object)
```

### d) `call`, `apply`, `bind`: choosing `this` yourself

Normally `this` comes from what is before the dot. These three methods, available on every function, let you **state it explicitly**.

| Method | Runs immediately? | How arguments are passed | Returns |
|---|---|---|---|
| `call` | yes | one by one | the function's result |
| `apply` | yes | in an array | the function's result |
| `bind` | **no** | one by one, now or later | a **new function** |

#### The problem they solve

```js
function introduce() {
  console.log(`I am ${this.name}`);
}

let anna = { name: "Anna" };
let mark = { name: "Mark" };
```

`anna.introduce()` fails, because `anna` has no `introduce` property. You can still run the function **on** `anna`:

```js
introduce.call(anna); // "I am Anna"
introduce.call(mark); // "I am Mark"
```

One function, different data, nothing copied into the objects.

#### `call`

The first argument becomes `this`. The others are passed to the function as usual.

```js
function order(dish, drink) {
  console.log(`${this.name}: ${dish} and ${drink}`);
}

order.call(anna, "pizza", "water"); // "Anna: pizza and water"
//         ^this  ^dish    ^drink
```

A typical use is **borrowing a method** from another object:

```js
let dog = {
  name: "Rex",
  describe() {
    return `This is ${this.name}`;
  }
};
let cat = { name: "Tom" };

console.log(dog.describe.call(cat)); // "This is Tom"
```

Another is reusing a constructor, as in section 8: `Hero.call(this, name, level)`.

#### `apply`

It works like `call`, but takes the arguments as **one array**.

```js
let choices = ["pasta", "wine"];
order.apply(mark, choices); // "Mark: pasta and wine"
```

It is handy when your data is already in an array:

```js
let numbers = [4, 9, 2];
console.log(Math.max.apply(null, numbers)); // 9
```

`null` is used because `Math.max` does not use `this`. Today you can also write `Math.max(...numbers)`.

#### `bind`

It does **not** run the function. It gives you a new one with `this` already set, to call whenever you want.

```js
let annaOrders = order.bind(anna);   // nothing is printed yet

annaOrders("salad", "juice");        // "Anna: salad and juice"
annaOrders("soup", "tea");           // "Anna: soup and tea"
```

You can also fix some arguments in advance:

```js
let annaPizza = order.bind(anna, "pizza");

annaPizza("water"); // "Anna: pizza and water"
annaPizza("cola");  // "Anna: pizza and cola"
```

#### Rules to remember

**A bound function cannot be rebound.** The first object passed to `bind` is the one that stays.

```js
let f = introduce.bind(anna);

f.call(mark);    // "I am Anna"
f.bind(mark)();  // "I am Anna"
```

**Arrow functions ignore all three** as far as `this` is concerned, because they have no `this` of their own.

```js
let arrow = () => this;
arrow.call(anna) === anna; // false
```

#### Which one should I use?

- Run it **now**, with separate values: `call`
- Run it **now**, with values in an array: `apply`
- Run it **later** (timer, event, callback): `bind`

### e) Arrow functions

An arrow function has no `this` of its own. It uses the one from the surrounding scope.

```js
let team = {
  name: "Red",
  players: ["Luke", "Sara"],
  print() {
    this.players.forEach(p => console.log(`${p} - ${this.name}`));
  }
};
team.print(); // "Luke - Red", "Sara - Red"
```

That is useful here. It is wrong for methods:

```js
let obj = {
  name: "Anna",
  greet: () => console.log(this.name) // this is NOT obj
};
```

---

## 7. Constructors and `new`

To create many objects with the same shape, use a **constructor function**, capitalized by convention.

```js
function Player(name, marker) {
  this.name = name;
  this.marker = marker;
}

let p1 = new Player("Steve", "X");
let p2 = new Player("Also Steve", "O");
```

`new` does four things:

1. creates an empty object
2. sets its prototype to `Player.prototype`
3. runs the function with `this` set to the new object
4. returns the object

Without `new`, none of this happens. You can guard against it:

```js
function Player(name) {
  if (!new.target) throw Error("You must use new");
  this.name = name;
}
```

### Shared methods

A method defined **inside** the constructor is duplicated for every instance. On the `prototype`, it exists only once:

```js
Player.prototype.sayHello = function () {
  console.log(`Hello, I'm ${this.name}`);
};
```

### Do not confuse them

- `[[Prototype]]`: the link an object **has**
- `.prototype`: a property of **functions**, used as the prototype of objects created with `new`

```js
Object.getPrototypeOf(p1) === Player.prototype; // true
p1 instanceof Player;                           // true
```

---

## 8. Inheritance between constructors

It takes **two steps**: inherit the data, then inherit the methods.

```js
function Hero(name, level) {
  this.name = name;
  this.level = level;
}
Hero.prototype.greet = function () {
  return `${this.name} says hello`;
};

function Warrior(name, level, weapon) {
  Hero.call(this, name, level); // 1. data
  this.weapon = weapon;
}
Object.setPrototypeOf(Warrior.prototype, Hero.prototype); // 2. methods

Warrior.prototype.attack = function () {
  return `${this.name} attacks with the ${this.weapon}`;
};

let w = new Warrior("Bjorn", 1, "axe");
console.log(w.greet());  // "Bjorn says hello"
console.log(w.attack()); // "Bjorn attacks with the axe"
```

Set up the chain **before** creating instances. And avoid this:

```js
Warrior.prototype = Hero.prototype; // wrong
```

It is not inheritance: both names point to the same object, so changing one changes the other.

---

## 9. Own and inherited properties

```js
let animal = { eats: true };
let rabbit = Object.create(animal);
rabbit.jumps = true;

console.log(Object.keys(rabbit)); // ["jumps"]  own only

for (let prop in rabbit) {
  console.log(prop, rabbit.hasOwnProperty(prop));
}
// jumps true
// eats false
```

`for...in` also visits inherited enumerable properties. `Object.keys` and `Object.values` do not.

---

## Summary

| Question | Answer |
|---|---|
| Missing property? | Climb the chain |
| Where does the chain end? | `Object.prototype`, then `null` |
| Where does `obj.x = ...` write? | On `obj`, unless there is a setter |
| What is `this` in `a.b()`? | `a` |
| Method passed as a callback? | `this` is lost: use `bind` or a wrapper |
| What is `this` in an arrow function? | The surrounding one |
| Where do methods go? | On the prototype |
| Where does data go? | On each object |

