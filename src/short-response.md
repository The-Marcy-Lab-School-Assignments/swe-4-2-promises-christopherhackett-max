# Short Response Questions

## Question 1: Promise States

What are the three states of a Promise? For each state, explain what it represents and which Promise method (`.then()` or `.catch()`) is used to handle it.

**Your Answer:**

1. The first state of a **Promise** is **pending**. It means that the operation is still in progress.

2. The second state is **resolved**. This means that the operation was succesfull and is handeled using `.then()`

3. The third state is **rejected**. This means that the operation failed and is handeled using `.catch()`.

## Question 2: Callback Hell vs. Promise Chaining

Explain why deeply nested callbacks (callback hell) are problematic, and describe how Promise chaining with `.then()` solves this problem.

**Your Answer:**

**Callback hell** is problematic because it creates a large, hard to read, and potentially debug block of nested callbacks.

**Promise chaining** using `.then()` solves this problem becauses it allows us to stack multiple `.then()` methods to run many promise functions.

## Question 3: Error Handling with `.catch()`

If you have a chain of three `.then()` calls followed by a single `.catch()`, and the second `.then()` throws an error, what happens? Why is this behavior useful?

**Your Answer:**

When the second `.then()` throws an error, instead of going to the next `.then()` the chain would go to the `.catch()`.

This is useful because it allows for a **single handler** for all errors from any step of the chain.