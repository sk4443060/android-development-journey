
# P1 – Day 1 – Class 4: Basic Operators

## Learning Phase
**Phase 1: JavaScript Fundamentals**

## Topic
Basic Operators in JavaScript

---

# 1. What are Operators?

Operators are special symbols used to perform operations on values and variables.

Example:

```javascript
let a = 10;
let b = 5;

console.log(a + b);
```

Output:
```text
15
```

Here, `+` is an arithmetic operator that adds two numbers.

JavaScript has several categories of operators:

1. Arithmetic Operators
2. Assignment Operators
3. Comparison Operators
4. Logical Operators
5. Increment and Decrement Operators

---

# 2. Arithmetic Operators

Arithmetic operators are used to perform mathematical calculations.

| Operator | Meaning | Example | Result |
|---|---|---|---:|
| `+` | Addition | `10 + 5` | 15 |
| `-` | Subtraction | `10 - 5` | 5 |
| `*` | Multiplication | `10 * 5` | 50 |
| `/` | Division | `10 / 5` | 2 |
| `%` | Modulus | `10 % 3` | 1 |
| `**` | Exponentiation | `2 ** 3` | 8 |

### Important: Modulus Operator (%)

The modulus operator returns the remainder after division.

Example:

```javascript
console.log(10 % 3);
```

Output:
```text
1
```

Explanation:

10 divided by 3 gives a quotient of 3 and a remainder of 1.

### Important: Division Operator (/)

JavaScript can return decimal values when division does not produce a whole number.

Example:

```javascript
console.log(15 / 4);
```

Output:
```text
3.75
```

---

# 3. Assignment Operators

Assignment operators assign or update values in variables.

| Operator | Example | Equivalent |
|---|---|---|
| `=` | `x = 10` | Assign 10 |
| `+=` | `x += 5` | `x = x + 5` |
| `-=` | `x -= 5` | `x = x - 5` |
| `*=` | `x *= 2` | `x = x * 2` |
| `/=` | `x /= 2` | `x = x / 2` |

Example:

```javascript
let price = 100;

price += 50;

console.log(price);
```

Output:
```text
150
```

---

# 4. Comparison Operators

Comparison operators compare two values and return a Boolean result (`true` or `false`).

| Operator | Meaning | Example | Result |
|---|---|---|---|
| `>` | Greater than | `10 > 5` | true |
| `<` | Less than | `10 < 5` | false |
| `>=` | Greater than or equal | `10 >= 10` | true |
| `<=` | Less than or equal | `5 <= 10` | true |
| `===` | Strict equality | `10 === 10` | true |
| `!==` | Strict inequality | `10 !== 5` | true |

### Difference Between == and ===

```javascript
console.log(10 == "10");
console.log(10 === "10");
```

Output:
```text
true
false
```

- `==` compares values after possible type conversion.
- `===` compares both value and data type.

**Best Practice:** Prefer `===` for strict equality in JavaScript.

---

# 5. Logical Operators

Logical operators combine or reverse conditions.

| Operator | Meaning | Example |
|---|---|---|
| `&&` | AND | `true && true` |
| `||` | OR | `true || false` |
| `!` | NOT | `!true` |

Example:

```javascript
console.log(true && true);
console.log(true && false);

console.log(true || false);
console.log(false || false);

console.log(!true);
```

Output:
```text
true
false
true
false
false
```

### Understanding

- AND (`&&`): Both conditions must be true.
- OR (`||`): At least one condition must be true.
- NOT (`!`): Reverses the Boolean value.

---

# 6. Increment and Decrement Operators

These operators increase or decrease a numeric variable by 1.

### Increment (++)

```javascript
let count = 5;

count++;

console.log(count);
```

Output:
```text
6
```

### Decrement (--)

```javascript
let count = 5;

count--;

console.log(count);
```

Output:
```text
4
```

---

# 7. Practice Exercises

## Exercise 1 – Predict the Output

### Student Submission

```javascript
let a = 15;
let b = 4;

console.log(a + b); // 19
console.log(a - b); // 11
console.log(a * b); // 60
console.log(a / b); // 3
console.log(a % b); // 3
console.log(a ** 2); // 225
```

### Evaluation

| Expression | Student Answer | Correct Answer | Status |
|---|---:|---:|---|
| `a + b` | 19 | 19 | Correct |
| `a - b` | 11 | 11 | Correct |
| `a * b` | 60 | 60 | Correct |
| `a / b` | 3 | 3.75 | Incorrect |
| `a % b` | 3 | 3 | Correct |
| `a ** 2` | 225 | 225 | Correct |

### Important Corrections

**Division:**

`15 / 4` returns `3.75`, not `3`.

JavaScript supports decimal results from division.

**Modulus:**

`15 % 4` returns `3` because 3 is the remainder.

Calculation:

- 4 × 3 = 12
- 15 − 12 = 3

### Correct Output

```text
19
11
60
3.75
3
225
```

---

## Exercise 2 – Product Calculation

### Problem Statement

Create variables for:

- Product price: 2000
- Quantity: 3
- Discount: 500

Calculate:

1. Total price before discount.
2. Final price after discount.
3. Check whether final price is greater than 5000.
4. Check whether quantity is greater than 0.

### Student Submission

```javascript
let productPrice = 2000;
let quantity = 0;
let discount = 500;

// 1. Total price before discount.
console.log(`Total price of the ${quantity} products is ${quantity*productPrice}.`);

// 2. Final price after discount.
console.log(`Final price of the ${quantity} products after discount is ${(quantity*productPrice)-discount}.`);

// 3. Is final price greater than 5000?
console.log(`${(((quantity*productPrice)-discount) > (quantity*productPrice)) ? "Yes" : "No"}`);

// 4. Is quantity greater than 0?
console.log(`${quantity>0 ? "Yes, the quantity is greater than 0." : "No, The quantity is not grater than 0."}`);
```

### Evaluation and Corrections

**Correction 1: Quantity**

The exercise specified quantity as 3, but the submitted code used 0.

Correct value:

```javascript
let quantity = 3;
```

**Correction 2: Final Price Comparison**

The original comparison checked whether the final price was greater than the total price.

However, the question asked whether the final price was greater than 5000.

Correct comparison logic:

```javascript
finalPrice > 5000
```

**Correction 3: Calculation**

Total price before discount:

```text
2000 × 3 = 6000
```

Final price:

```text
6000 - 500 = 5500
```

Final price is greater than 5000:

```text
true
```

Quantity is greater than 0:

```text
true
```

### Suggested Improved Code

```javascript
let productPrice = 2000;
let quantity = 3;
let discount = 500;

let totalPrice = productPrice * quantity;
let finalPrice = totalPrice - discount;

console.log(`Total price: ${totalPrice}`);
console.log(`Final price after discount: ${finalPrice}`);

console.log(
    finalPrice > 5000 ? "Yes" : "No"
);

console.log(
    quantity > 0
        ? "Yes, quantity is greater than 0."
        : "No, quantity is not greater than 0."
);
```

### Expected Output

```text
Total price: 6000
Final price after discount: 5500
Yes
Yes, quantity is greater than 0.
```

---

## Exercise 3 – Understanding Conditions

### Student Submission

```javascript
let age = 20;
let hasLicense = true;

console.log(age >= 18 && hasLicense === true);
console.log(age < 18 || hasLicense === false);
console.log(!hasLicense);
```

### Evaluation

| Expression | Student Answer | Correct Answer | Status |
|---|---|---|---|
| `age >= 18 && hasLicense === true` | true | true | Correct |
| `age < 18 || hasLicense === false` | false | false | Correct |
| `!hasLicense` | false | false | Correct |

All three answers are correct.

### Expected Output

```text
true
false
false
```

---

# 8. Additional Learning: Ternary Operator

During the exercise, the student independently used the ternary operator.

Example:

```javascript
let discountAvailable = true;

let discountStatus = discountAvailable
    ? "With Discount"
    : "Without Discount";

console.log(discountStatus);
```

Output:

```text
With Discount
```

Basic structure:

```javascript
condition ? valueIfTrue : valueIfFalse;
```

The ternary operator is a concise way to choose between two expressions based on a condition.

This topic will be studied in more detail during the conditions lesson.

---

# 9. Key Learning Outcomes

After this lesson, the student has learned:

- Arithmetic operators and mathematical calculations.
- Assignment operators and variable updates.
- Comparison operators and Boolean results.
- Difference between `==` and `===`.
- Logical operators: AND, OR and NOT.
- Increment and decrement operators.
- Using operators in practical product calculations.
- Using comparison results with the ternary operator.
- Predicting program output before running code.

---

# 10. Student Performance

**Overall Evaluation: 8/10**

| Skill | Evaluation |
|---|---|
| Arithmetic Operators | Needs more practice |
| Assignment Operators | Introduced |
| Comparison Operators | Needs practice |
| Logical Operators | Excellent |
| Template Literals | Good |
| Ternary Operator | Good independent discovery |
| Problem Understanding | Improving |

### Areas to Improve

1. Understand the difference between division and modulus.
2. Read the exact comparison condition in a problem statement.
3. Convert problem statements into correct calculations before writing code.
4. Check variable values against the original requirements.

---

# Class Status

- Phase: P1 – JavaScript Fundamentals
- Day: 1
- Class: 4
- Topic: Basic Operators
- Theory: Completed
- Practice: Submitted and evaluated
- Revision: Product calculation correction required
- Status: In Progress

**Next Topic:** Conditions in JavaScript (after completing the current lesson and receiving approval to proceed).
