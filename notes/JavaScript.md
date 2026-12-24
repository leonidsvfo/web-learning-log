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

Source: [The Odin Project, Organizing Code with Objects](https://www.theodinproject.com/lessons/node-path-javascript-organizing-code-with-objects)
