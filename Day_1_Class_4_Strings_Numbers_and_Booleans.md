
# Day 1 – Class 4:
## Phase 1: Programming Foundations with JavaScript
### Topic 3: Strings, Numbers and Booleans

---

## 1. Learning Objectives

In this class, we learned:

- What Strings are.
- What Numbers are.
- What Booleans are.
- Different ways to write Strings.
- How to use Template Literals.
- How to identify data types using `typeof`.
- How JavaScript behaves when combining Strings and Numbers.
- How to distinguish between String and Boolean values.

---

## 2. Strings – Working with Text

A **String** is a data type used to represent text.

Examples:

```javascript
let firstName = "Shubham";
let country = "India";
let company = "Apical Codes";
let message = "Welcome to my application!";
```

JavaScript supports three ways to write Strings.

### Single Quotes

```javascript
let name = 'Shubham';
```

### Double Quotes

```javascript
let name = "Shubham";
```

### Backticks

```javascript
let name = `Shubham`;
```

All three are valid ways to create Strings.

### Template Literals

Template literals use backticks and allow us to insert variable values into text using `${...}`.

Example:

```javascript
let studentName = "Shubham";
let age = 21;

console.log(`My name is ${studentName} and I am ${age} years old.`);
```

Output:

```text
My name is Shubham and I am 21 years old.
```

The `${...}` syntax can contain a variable or a JavaScript expression.

---

## 3. Numbers – Working with Numeric Data

Numbers are used to represent numeric values, quantities, prices, calculations, and more.

Examples:

```javascript
let age = 26;
let price = 1500;
let temperature = 32.5;
let negativeNumber = -10;
```

JavaScript uses the `number` type for ordinary integers and decimal numbers.

Example:

```javascript
let productPrice = 500;
let discount = 50;

console.log(productPrice - discount);
```

Output:

```text
450
```

We can perform mathematical operations on numbers.

---

## 4. Booleans – True or False

A **Boolean** is a data type that has only two possible values:

```javascript
true
false
```

Examples:

```javascript
let isLoggedIn = true;
let isPaymentCompleted = false;
let isAvailable = true;
let hasDiscount = false;
```

Booleans are commonly used in applications to represent states.

For example, in a shopping application:

- Is the user logged in? `true`
- Is the payment completed? `false`
- Is the product available? `true`

We will use Booleans with conditions (`if` and `else`) in a later lesson.

### Important: String vs Boolean

These two values are different:

```javascript
let registered = true;
let registeredText = "true";
```

- `true` is a Boolean.
- `"true"` is a String.

Quotation marks make the value a String.

---

## 5. How to Identify Data Types Using typeof

JavaScript provides the `typeof` operator to identify the data type of a value.

Example:

```javascript
let name = "Shubham";
let age = 26;
let isRegistered = true;

console.log(typeof name);
console.log(typeof age);
console.log(typeof isRegistered);
```

Output:

```text
string
number
boolean
```

The `typeof` operator is useful when we want to check what kind of value a variable contains.

### Quick Reference

| Data Type | Examples | Purpose |
|---|---|---|
| String | `"Hello World"` | Text and characters |
| Number | `100`, `25.5`, `-10` | Numeric values |
| Boolean | `true`, `false` | True/false states |

---

## 6. How JavaScript Behaves with Different Data Types

JavaScript can behave differently depending on the types of values being used.

### Example 1: Adding Numbers

```javascript
console.log(10 + 20);
```

Output:

```text
30
```

Both values are Numbers, so JavaScript performs addition.

### Example 2: Combining Strings

```javascript
console.log("10" + "20");
```

Output:

```text
1020
```

Both values are Strings. The `+` operator joins the text together.

This process is called **String Concatenation**.

### Example 3: Combining a String and a Number

```javascript
console.log("Age: " + 26);
```

Output:

```text
Age: 26
```

JavaScript converts the number into text for this concatenation.

Understanding this behaviour will help us avoid mistakes while working with data.

---

## 7. Practice Exercise 1 – Identify the Data Types

**Task:** Identify the data type of each value.

Choose one answer for every question: String, Number, or Boolean.

1. `"Apical Codes"` — String, Number, or Boolean?
2. `25000` — String, Number, or Boolean?
3. `false` — String, Number, or Boolean?
4. `"1500"` — String, Number, or Boolean?
5. `19.5` — String, Number, or Boolean?

**Status:** Questions provided. Student's final answers are pending.

---

## 8. Practice Exercise 2 – Write Your Own Code

### Problem Statement

Build a small product information program.

Product details:

| Property | Value |
|---|---|
| Product name | Laptop |
| Price | 55000 |
| Discount available? | true |
| Brand | Dell |
| Stock available? | false |

### Requirements

1. Create variables for all five values.
2. Choose appropriate data types.
3. Print the data type of each variable using `typeof`.
4. Display product information in a readable sentence using template literals.

### Student's Submitted Code

```javascript
let productName = "Laptop";
let price = 55000;
let discountAvailable = false;
let brand = "Dell";
let stockAvailable = false;

let discountStatus = discountAvailable ? "With Discount" : "Without Discount";
let availableStatus = stockAvailable ? "Available" : "Not available";

console.log(`${brand} ${productName} ${discountStatus} is ${availableStatus}`);

console.log(`Data type of ${productName} is ${typeof productName}, ${price} is ${typeof price}, Discount is ${typeof discountAvailable}, ${brand} is ${typeof brand}, Stock Available is ${typeof stockAvailable},`);
```

---

## 9. Student Code Evaluation

**Score: 8.5/10 — Very Good Attempt**

### Evaluation Summary

| Requirement | Result |
|---|---|
| Product name variable | Correct |
| Price variable | Correct |
| Discount Boolean | Correct data type |
| Brand variable | Correct |
| Stock Boolean | Correct |
| `typeof` operator | Correct |
| Template literals | Correct |

### What the Student Did Well

1. Declared all five variables correctly.
2. Used meaningful variable names.
3. Used Strings for product name and brand.
4. Used a Number for the product price.
5. Used Booleans for discount and stock availability.
6. Used `typeof` correctly.
7. Used template literals to display product information.

### Improvement 1: Follow the Given Input

The original exercise specified:

```javascript
discountAvailable = true;
```

But the student used:

```javascript
let discountAvailable = false;
```

The data type was correct, but the value did not match the given problem statement.

### Improvement 2: Display the Product Price

The student correctly created the `price` variable but did not include it in the first product information message.

A better version:

```javascript
console.log(`${brand} ${productName} costs ${price}. ${discountStatus}. Stock: ${availableStatus}.`);
```

This displays more complete product information.

### Expected Output of the Original Code

```text
Dell Laptop Without Discount is Not available

Data type of Laptop is string, 55000 is number, Discount is boolean, Dell is string, Stock Available is boolean,
```

The original code is syntactically valid JavaScript.

---

## 10. Additional Concept Discovered: Ternary Operator

The student independently used the Ternary Operator.

Submitted code:

```javascript
let discountStatus = discountAvailable
    ? "With Discount"
    : "Without Discount";
```

This is a JavaScript conditional expression called the **Ternary Operator**.

Its basic structure is:

```javascript
condition ? valueIfTrue : valueIfFalse;
```

Meaning:

- If the condition is `true`, the first value is selected.
- If the condition is `false`, the second value is selected.

The student also used it for stock availability:

```javascript
let availableStatus = stockAvailable
    ? "Available"
    : "Not available";
```

### Important Note

The Ternary Operator has not yet been formally taught in this learning journey.

The student discovered and used it independently. This demonstrates curiosity and willingness to experiment.

We will study it in more detail during the Basic Operators and Conditions lessons.

---

## 11. Improved Version of the Student's Code

```javascript
let productName = "Laptop";
let price = 55000;
let discountAvailable = true;
let brand = "Dell";
let stockAvailable = false;

let discountStatus = discountAvailable
    ? "With Discount"
    : "Without Discount";

let availableStatus = stockAvailable
    ? "Available"
    : "Not available";

console.log(`${brand} ${productName} costs ${price}. ${discountStatus}. Stock: ${availableStatus}.`);

console.log(`Data type of ${productName} is ${typeof productName}, ${price} is ${typeof price}, Discount is ${typeof discountAvailable}, ${brand} is ${typeof brand}, Stock Available is ${typeof stockAvailable}.`);
```

Expected output:

```text
Dell Laptop costs 55000. With Discount. Stock: Not available.

Data type of Laptop is string, 55000 is number, Discount is boolean, Dell is string, Stock Available is boolean.
```

---

## 12. Key Takeaways

- Strings represent text.
- Numbers represent numeric values.
- Booleans represent `true` or `false`.
- JavaScript supports single quotes, double quotes, and backticks for Strings.
- Template literals use backticks and `${...}`.
- `typeof` helps identify a value's data type.
- Adding two Numbers performs mathematical addition.
- Adding two Strings joins their text together.
- A String containing `"true"` is not the same as the Boolean value `true`.
- The Ternary Operator can select a value based on a condition.

---

## 13. Class Completion Status

**Class:** Day 1 – Class 4

**Topic:** Strings, Numbers and Booleans

**Exercise 1:** Pending student answers.

**Exercise 2:** Completed and evaluated.

**Exercise 2 Score:** 8.5/10.

**Next Topic:** Basic Operators.

Move to the next topic only after the student completes Exercise 1 and the teacher evaluates the answers.

---

## 14. Official Documentation

Primary learning resource:

[MDN – JavaScript Data Types and Data Structures](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Data_structures)

Use official documentation as the primary source of learning. Tutorials can be used as supplementary resources.
