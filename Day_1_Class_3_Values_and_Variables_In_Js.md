
# Day 1 – Class 3
## Phase 1: Programming Foundations with JavaScript
### Topic 2: Values and Variables

## 1. Learning Objectives

In this class, we learned:

- What a value is.
- What a variable is.
- How to declare a variable using `let`.
- How to use a variable's stored value.
- How to update a variable.
- The difference between `let` and `const`.
- How to display variable values using `console.log()`.
- How template literals can insert variable values into text.

---

## 2. What Is a Value?

A **value** is a piece of data that a program can use.

Examples:

```javascript
"Shubham"
25
50000
true
```

Examples of common kinds of values:

| Example | Meaning |
|---|---|
| `"Shubham"` | Text |
| `25` | Number |
| `50000` | Number |
| `true` | Boolean |

We will study strings, numbers, and booleans in more detail in a later topic.

---

## 3. What Is a Variable?

A **variable** is a named place used to store a value so that the program can use it later.

Example:

```javascript
let userName = "Shubham";
```

Parts of this statement:

| Part | Meaning |
|---|---|
| `let` | Keyword used to declare a variable |
| `userName` | Variable name |
| `=` | Assignment operator |
| `"Shubham"` | Value being assigned |
| `;` | Common statement-ending punctuation |

We can display the stored value:

```javascript
let userName = "Shubham";

console.log(userName);
```

Output:

```text
Shubham
```

`userName` refers to the variable's stored value. `"Shubham"` is a text value written directly in the code.

---

## 4. Can a Variable's Value Change?

Yes. A variable declared with `let` can be reassigned.

```javascript
let age = 25;

age = 26;

console.log(age);
```

Output:

```text
26
```

The second assignment replaces the value previously stored in `age`.

---

## 5. Difference Between let and const

Use `let` when you expect to reassign the variable:

```javascript
let score = 10;
score = 20;
```

Use `const` when you do not intend to reassign the variable:

```javascript
const country = "India";
```

Reassigning a `const` variable causes an error:

```javascript
const country = "India";
country = "Canada"; // Error
```

Beginner-friendly rule:

- Value may need to be reassigned: use `let`.
- Variable should not be reassigned: use `const`.

We are focusing on `let` and `const` rather than `var`.

---

## 6. Predict the Output Exercise

Code:

```javascript
let productPrice = 100;

productPrice = 200;

console.log(productPrice);
```

**Correct answer:**

```text
200
```

The variable first receives `100`, then it is reassigned to `200`. Therefore, `console.log()` displays `200`.

---

## 7. Student's Practical Exercise

**Task:** Create variables for a student management application and print their values.

Required information:

- Student name: Rahul
- Student age: 21
- Course fee: 15000
- Is the student registered? Yes

### Student's Submitted Code

```javascript
let studentName = "Shubham";
let studentAge = 21;
let courseFee = 15000;
let isStudentRegistered = "Yes";

console.log(`Age of ${studentName} is ${studentAge}. ${isStudentRegistered}, he is registered with Course fee ${courseFee}.`);
```

### Evaluation

**Score: 9/10 — Very Good Work.**

| Skill | Result |
|---|---|
| Variable declaration | Correct |
| Meaningful variable names | Correct |
| String value | Correct |
| Number values | Correct |
| `console.log()` | Correct |
| Template literal | Correct |
| Boolean value | Needs improvement |

### What the Student Did Well

1. Declared all four variables correctly using `let`.
2. Used meaningful variable names.
3. Stored the name as text and age and fee as numbers.
4. Used `console.log()` correctly.
5. Used a template literal with backticks and `${...}` to insert variable values into a sentence.

The student independently used a template literal. This is a positive sign of curiosity and practical experimentation.

### Correction: String vs Boolean

The submitted code uses:

```javascript
let isStudentRegistered = "Yes";
```

`"Yes"` is a **String**, because it is text inside quotation marks.

A Boolean has only two possible values:

```javascript
true
false
```

For a variable named `isStudentRegistered`, a Boolean is more appropriate:

```javascript
let isStudentRegistered = true;
```

Compare:

| Value | Type |
|---|---|
| `"Yes"` | String |
| `true` | Boolean |
| `"false"` | String |
| `false` | Boolean |

### Improved Version of the Student's Code

```javascript
let studentName = "Shubham";
let studentAge = 21;
let courseFee = 15000;
let isStudentRegistered = true;

console.log(`Age of ${studentName} is ${studentAge}. Registered: ${isStudentRegistered}. Course fee: ${courseFee}.`);
```

Expected output:

```text
Age of Shubham is 21. Registered: true. Course fee: 15000.
```

The original output was also valid JavaScript. The improvement is about choosing the more suitable data value, not fixing a syntax error.

---

## 8. Key Takeaways

- A value is a piece of data used by a program.
- A variable stores a value under a name.
- `let` allows a variable to be reassigned.
- `const` prevents reassignment.
- Strings contain text, numbers represent numeric values, and booleans represent `true` or `false`.
- `console.log()` displays information in the console.
- Template literals use backticks and `${...}` to insert values into text.
- Choose a data value that matches what the variable represents.

---

## 9. Class Completion

**Status:** Topic 2 — Values and Variables — Practised and Evaluated.

**Evaluation:** 9/10.

**Next Topic:** Strings, Numbers, and Booleans.

Move to the next topic only when the student writes **"next topic"**.
