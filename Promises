## 🧠 1. What *is* a Promise?

A **Promise** is just an **object that represents a value that will exist in the future** — success or failure.

Think of it as a *container for a future value*.

---

### 🍔 Analogy:

You ordered a burger 🍔 (async operation).
The cashier gives you a **token** — that's your **Promise**.

* You **don’t have the burger yet**, but you’ll get it soon.
* When your burger is ready → promise gets **fulfilled**.
* If they mess up your order → promise gets **rejected**.

---

### 🧩 States of a Promise:

1. **Pending** – Still waiting (burger being cooked).
2. **Fulfilled** – Success! (burger delivered).
3. **Rejected** – Something went wrong (kitchen fire 🔥).

---

## ⚙️ 2. Creating a Promise

```js
const myPromise = new Promise((resolve, reject) => {
  const success = true;

  setTimeout(() => {
    if (success) {
      resolve("Burger is ready 🍔");
    } else {
      reject("Sorry, we burnt it 🔥");
    }
  }, 2000);
});

console.log("Order placed! Waiting...");
myPromise.then(msg => console.log(msg)).catch(err => console.log(err));
```

🧩 Output:

```
Order placed! Waiting...
Burger is ready 🍔   // after 2s
```

---

## 🧱 3. `then`, `catch`, and `finally`

```js
myPromise
  .then(result => {
    console.log("Resolved:", result);
  })
  .catch(error => {
    console.log("Rejected:", error);
  })
  .finally(() => {
    console.log("Order completed (success or fail).");
  });
```

🧩

* `.then()` handles **success**
* `.catch()` handles **errors**
* `.finally()` runs **always**

---

## ⛓️ 4. Promise Chaining

Each `.then()` returns **a new promise**, allowing chaining.

```js
new Promise((resolve) => {
  resolve(2);
})
.then(num => {
  console.log(num); // 2
  return num * 2;
})
.then(num => {
  console.log(num); // 4
  return num * 3;
})
.then(num => {
  console.log(num); // 12
});
```

💡 You can think of this like a **pipe** of transformations.

---

## 🕸️ 5. Error Propagation

If an error happens anywhere in the chain, it jumps to the next `.catch()`.

```js
Promise.resolve("Start 🚀")
  .then(() => {
    throw new Error("Oops!");
  })
  .then(() => console.log("Never runs"))
  .catch(err => console.log("Caught:", err.message));
```

---

## 🕰️ 6. Async/Await (Promise Syntax Sugar)

Async/await makes Promises look like synchronous code.

```js
function burgerOrder() {
  return new Promise(resolve => {
    setTimeout(() => resolve("Burger 🍔"), 2000);
  });
}

async function getBurger() {
  console.log("Ordering...");
  const burger = await burgerOrder();
  console.log("Got:", burger);
}

getBurger();
```

✅ Behind the scenes → `await` **pauses** execution until the promise resolves.

---

## ⚡ 7. Promise Combinators

| Method                 | Description                                           | Example                        |
| ---------------------- | ----------------------------------------------------- | ------------------------------ |
| `Promise.all()`        | Waits for all promises, fails fast if one rejects     | `Promise.all([p1, p2])`        |
| `Promise.allSettled()` | Waits for all, regardless of success/failure          | `Promise.allSettled([p1, p2])` |
| `Promise.race()`       | Resolves/rejects with **first settled** promise       | `Promise.race([p1, p2])`       |
| `Promise.any()`        | Resolves with **first fulfilled**, ignores rejections | `Promise.any([p1, p2])`        |

Example:

```js
const fast = new Promise(res => setTimeout(() => res("Fast ✅"), 1000));
const slow = new Promise(res => setTimeout(() => res("Slow ⏳"), 3000));

Promise.race([fast, slow]).then(console.log); // Fast ✅
```

---

## 🧩 8. Microtasks & Macrotasks (important!)

Promises go into the **microtask queue** — they run **before** timeouts.

```js
console.log("Start");

setTimeout(() => console.log("Timeout ⏰"), 0);

Promise.resolve().then(() => console.log("Promise 🧠"));

console.log("End");
```

🧩 Output:

```
Start
End
Promise 🧠
Timeout ⏰
```

Because:

* Synchronous code → runs first.
* Then → Microtasks (Promises).
* Then → Macrotasks (Timeouts, I/O, etc).

---

## 🧠 9. Practice Scenarios (for mastery)

👉 Try predicting outputs before running them:

### Example 1

```js
Promise.resolve()
  .then(() => console.log(1))
  .then(() => console.log(2));

console.log(3);
```

Output:

```
3
1
2
```

---

### Example 2

```js
async function test() {
  console.log("A");
  await null;
  console.log("B");
}
test();
console.log("C");
```

Output:

```
A
C
B
```

Explanation:

* `await` pauses inside async → next lines go to **microtask queue**.

---

## 🔥 10. Challenge Yourself

1. Create a fake API using `setTimeout` + `Promise`.
2. Chain multiple calls like:

   ```js
   getUser()
     .then(user => getPosts(user.id))
     .then(posts => getComments(posts[0].id))
     .catch(err => console.error(err));
   ```
3. Then refactor it with `async/await`.

---

## 💎 Bonus: Promise vs Callback vs Async/Await

| Concept     | Style                             | Problem               |
| ----------- | --------------------------------- | --------------------- |
| Callback    | Old-style (`callback(err, data)`) | Callback Hell 😵      |
| Promise     | Cleaner chaining (`then/catch`)   | Nested if not managed |
| Async/Await | Looks sync, uses Promises         | Must use try/catch    |

---
