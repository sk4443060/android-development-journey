
# P1 – Day 1 – Class 5: Conditions in JavaScript

## Learning Phase
Phase 1 – JavaScript Fundamentals

## Day
Day 1

## Class
Class 5

## Topic
Conditions and Decision Making in JavaScript

---

# 1. What are Conditions?

Conditions are used in programming to make decisions based on whether a particular condition is true or false.

In real life, we make decisions based on different situations.

### Real-world Example

Consider an online shopping website:

- If a product is available in stock, show the "Add to Cart" button.
- If a product is not available, show "Out of Stock".

The website checks a condition and performs an action based on its result.

This concept is called Decision Making in programming.

### Why Do We Need Conditions?

Without conditions, a program would execute instructions without considering different situations.

Conditions allow programs to:

- Make decisions.
- Handle different situations.
- Validate user input.
- Control program execution.
- Perform different actions based on data.

### Conditions and Boolean Values

A condition generally produces a Boolean result:

- `true`
- `false`

Example:

```javascript
let age = 20;

console.log(age >= 18);
```

Output:

```text
true
```

The expression `age >= 18` is a condition because it evaluates to either true or false.

---

# 2. The if Statement

The `if` statement executes a block of code only when a specified condition is true.

## Syntax

```javascript
if (condition) {
    // Code executes if condition is true
}
```

### Example 1: Age Verification

```javascript
let age = 20;

if (age >= 18) {
    console.log("You are eligible to vote.");
}
```

Output:

```text
You are eligible to vote.
```

### How Does It Work?

1. JavaScript reads the value of `age`.
2. It checks whether `age >= 18`.
3. The condition evaluates to true.
4. JavaScript executes the code inside the if block.

### Example 2: False Condition

```javascript
let age = 15;

if (age >= 18) {
    console.log("You are eligible to vote.");
}
```

Output:

```text
```

There will be no output because the condition is false.

### Important Points

- `if` is a JavaScript keyword.
- The condition is written inside parentheses `()`.
- The code to execute is written inside curly braces `{}`.
- If the condition is false, JavaScript skips the if block.

### Practice Exercise

Predict the output:

```javascript
let productPrice = 2500;

if (productPrice > 2000) {
    console.log("Premium Product");
}

if (productPrice < 2000) {
    console.log("Budget Product");
}
```

Questions:

1. Which condition is true?
2. Which condition is false?
3. What is the final output?
4. Why does JavaScript skip one of the blocks?

---

# 3. The if...else Statement

The `if...else` statement is used when we want to execute one block of code if a condition is true and another block if the condition is false.

Unlike a simple if statement, if...else provides an alternative action.

## Syntax

```javascript
if (condition) {
    // Executes when condition is true
} else {
    // Executes when condition is false
}
```

### Example 1: Age Verification

```javascript
let age = 16;

if (age >= 18) {
    console.log("You are eligible to vote.");
} else {
    console.log("You are not eligible to vote.");
}
```

Output:

```text
You are not eligible to vote.
```

### How Does It Work?

1. JavaScript checks the condition.
2. If the condition is true, the if block executes.
3. If the condition is false, the else block executes.
4. Only one of these two blocks executes.

### Example 2: Product Availability

```javascript
let stockAvailable = false;

if (stockAvailable === true) {
    console.log("Product is available.");
} else {
    console.log("Out of Stock.");
}
```

Output:

```text
Out of Stock.
```

### Example 3: Even or Odd Number

```javascript
let number = 8;

if (number % 2 === 0) {
    console.log("Even Number");
} else {
    console.log("Odd Number");
}
```

Output:

```text
Even Number
```

Explanation:

The modulus operator checks the remainder after division by 2.

- Remainder 0 means even.
- Otherwise, the number is odd.

### Practice Exercise

Create a variable named `accountBalance`.

Requirements:

- If the balance is 1000 or greater, print "Sufficient Balance".
- Otherwise, print "Insufficient Balance".

---

# 4. The else if Statement

The `else if` statement is used when we need to check multiple conditions.

It allows a program to evaluate conditions one by one until it finds a true condition.

## Syntax

```javascript
if (condition1) {
    // Executes if condition1 is true
} else if (condition2) {
    // Executes if condition2 is true
} else if (condition3) {
    // Executes if condition3 is true
} else {
    // Executes if all conditions are false
}
```

### Example 1: Student Grading System

```javascript
let marks = 75;

if (marks >= 90) {
    console.log("Grade A");
} else if (marks >= 75) {
    console.log("Grade B");
} else if (marks >= 60) {
    console.log("Grade C");
} else if (marks >= 40) {
    console.log("Grade D");
} else {
    console.log("Fail");
}
```

Output:

```text
Grade B
```

### How Does It Work?

For marks = 75:

1. `marks >= 90` → false.
2. `marks >= 75` → true.
3. JavaScript executes the Grade B block.
4. The remaining conditions are skipped.

### Important: Order of Conditions

The order of conditions matters.

Incorrect example:

```javascript
let marks = 95;

if (marks >= 40) {
    console.log("Pass");
} else if (marks >= 90) {
    console.log("Grade A");
}
```

Output:

```text
Pass
```

Why?

Because 95 is already greater than 40. JavaScript executes the first true condition and skips the remaining else if conditions.

Correct approach:

```javascript
let marks = 95;

if (marks >= 90) {
    console.log("Grade A");
} else if (marks >= 75) {
    console.log("Grade B");
} else if (marks >= 60) {
    console.log("Grade C");
} else if (marks >= 40) {
    console.log("Grade D");
} else {
    console.log("Fail");
}
```

Output:

```text
Grade A
```

### Example 2: Discount System

```javascript
let purchaseAmount = 6000;

if (purchaseAmount >= 10000) {
    console.log("20% Discount");
} else if (purchaseAmount >= 5000) {
    console.log("10% Discount");
} else if (purchaseAmount >= 2000) {
    console.log("5% Discount");
} else {
    console.log("No Discount");
}
```

Output:

```text
10% Discount
```

### Practice Exercise

Create a program that checks a person's age:

- Below 13: Child
- 13 to 19: Teenager
- 20 to 59: Adult
- 60 and above: Senior Citizen

Use `if...else if...else`.

---

# 5. Nested if Statements

A nested if statement means placing one if statement inside another if statement.

It is useful when a decision depends on multiple levels of conditions.

## Syntax

```javascript
if (condition1) {

    if (condition2) {
        // Executes when both conditions are true
    }

}
```

### Example 1: Login Validation

Imagine a website login system.

A user must:

1. Have an active account.
2. Enter the correct password.

```javascript
let accountActive = true;
let passwordCorrect = true;

if (accountActive === true) {

    if (passwordCorrect === true) {
        console.log("Login Successful");
    } else {
        console.log("Incorrect Password");
    }

} else {
    console.log("Account is Inactive");
}
```

Output:

```text
Login Successful
```

### How Does It Work?

1. JavaScript checks whether the account is active.
2. If the account is active, it checks the password.
3. If the password is correct, login succeeds.
4. If the password is incorrect, an error message appears.
5. If the account is inactive, the inner password condition is never checked.

### Example 2: Shopping Eligibility

```javascript
let productAvailable = true;
let paymentSuccessful = true;

if (productAvailable === true) {

    if (paymentSuccessful === true) {
        console.log("Order Confirmed");
    } else {
        console.log("Payment Failed");
    }

} else {
    console.log("Product is Out of Stock");
}
```

Output:

```text
Order Confirmed
```

### Nested if vs else if

These are different concepts.

**else if:**
Used to check multiple alternative conditions.

**Nested if:**
Used when one condition needs to be checked inside another condition.

### Practice Exercise

Create a program for an online examination system.

Requirements:

1. Check whether the student is registered.
2. If registered, check whether the examination fee is paid.
3. If the fee is paid, print "You can attend the examination".
4. If the fee is not paid, print "Please pay your examination fee".
5. If the student is not registered, print "Registration Required".

Use nested if statements.

---

# 6. Ternary Operator

The ternary operator is a shorter way to write a simple if...else statement.

It is called a ternary operator because it uses three operands:

1. Condition
2. Value or expression if true
3. Value or expression if false

## Syntax

```javascript
condition ? valueIfTrue : valueIfFalse;
```

### Example 1: Age Verification

Using if...else:

```javascript
let age = 20;

if (age >= 18) {
    console.log("Adult");
} else {
    console.log("Minor");
}
```

Using the ternary operator:

```javascript
let age = 20;

let result = age >= 18 ? "Adult" : "Minor";

console.log(result);
```

Output:

```text
Adult
```

Both examples produce the same result.

### Example 2: Product Discount

```javascript
let purchaseAmount = 6000;

let discountStatus = purchaseAmount >= 5000
    ? "Discount Available"
    : "No Discount Available";

console.log(discountStatus);
```

Output:

```text
Discount Available
```

### Example 3: Store a Boolean Result

```javascript
let quantity = 5;

let isQuantityValid = quantity > 0;

console.log(isQuantityValid);
```

Output:

```text
true
```

Note: When the required result is already true or false, we do not need a ternary operator just to produce that Boolean value.

### Nested Ternary Operator

A ternary operator can be placed inside another ternary operator.

Example:

```javascript
let marks = 85;

let grade = marks >= 90
    ? "A"
    : marks >= 75
        ? "B"
        : marks >= 60
            ? "C"
            : "Fail";

console.log(grade);
```

Output:

```text
B
```

Nested ternaries can become difficult to read. For multiple conditions, `if...else if` is often clearer.

### if...else vs Ternary Operator

| if...else | Ternary |
|---|---|
| Uses multiple lines and blocks | Shorter expression |
| Suitable for complex logic | Suitable for simple decisions |
| Can execute multiple statements | Selects between expressions |
| Usually easier for complex branching | Can become difficult when nested |

### Practice Exercise

Create a variable named `isLoggedIn`.

If true, store "Welcome Back" in a variable named `message`.

Otherwise, store "Please Login".

Use the ternary operator.

---

# 7. Practical Decision-Making Problems

The following problems combine the concepts learned in this class.

## Problem 1: Voting Eligibility

Requirements:

- Create a variable named `age`.
- If age is 18 or greater, print "Eligible to Vote".
- Otherwise, print "Not Eligible to Vote".

Concepts:
- Variables
- Comparison Operators
- if...else

## Problem 2: Product Availability

Requirements:

- Create a Boolean variable `stockAvailable`.
- If true, print "Add to Cart".
- Otherwise, print "Out of Stock".

Concepts:
- Boolean
- if...else

## Problem 3: Shopping Discount Calculator

Requirements:

- Product price = 2000
- Quantity = 3
- Calculate total price.
- If total is 5000 or greater, apply a 10% discount.
- Otherwise, apply a 5% discount.
- Display the final amount.

Concepts:
- Arithmetic Operators
- Comparison Operators
- if...else

## Problem 4: Student Result System

Requirements:

- Create a variable named `marks`.
- 90 and above: Grade A
- 75 to 89: Grade B
- 60 to 74: Grade C
- 40 to 59: Grade D
- Below 40: Fail

Concepts:
- if
- else if
- else

## Problem 5: Login Validation

Requirements:

- Create Boolean variables `accountActive` and `passwordCorrect`.
- Check whether the account is active.
- If active, check whether the password is correct.
- Display the appropriate message.

Concepts:
- Nested if
- Boolean
- Comparison Operators

## Problem 6: Online Examination Eligibility

Requirements:

- Check whether the student is registered.
- If registered, check whether the examination fee is paid.
- If both conditions are satisfied, allow the student to attend the examination.
- Otherwise, display the appropriate message.

Concepts:
- Nested if
- Decision Making

---

# 8. Student Practice and Submissions

This section will contain the student's original code submissions.

For every exercise, record:

- Problem statement
- Original student code
- Expected output
- Evaluation
- Mistakes and corrections
- Improved code

The original submissions should be preserved to track learning progress.

---

# 9. Evaluation and Corrections

The teacher will evaluate each exercise based on:

1. Understanding of the problem.
2. Correct use of conditions.
3. Correct use of operators.
4. Logical accuracy.
5. Code readability.
6. Ability to explain the solution.

Exercises should not be considered complete until they have been evaluated.

---

# 10. Key Learning Outcomes

After completing this class, the student should understand:

- What conditions are.
- How decision making works in programming.
- How to use if statements.
- How to use if...else statements.
- How to check multiple conditions using else if.
- How nested if statements work.
- How to use the ternary operator.
- When to choose if...else instead of ternary.
- How to solve practical decision-making problems.
- How to translate real-world requirements into programming logic.

---

# 11. Official Documentation

### MDN – Control Flow and Error Handling

https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Control_flow_and_error_handling

### MDN – Conditional (Ternary) Operator

https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Conditional_operator

---

# 12. Class Progress and Status

| Section | Topic | Status |
|---|---|---|
| 1 | What are Conditions? | Theory Covered |
| 2 | if Statement | Theory Covered |
| 3 | if...else Statement | Theory Covered |
| 4 | else if Statement | Theory Covered |
| 5 | Nested if Statements | Theory Covered |
| 6 | Ternary Operator | Theory Covered |
| 7 | Practical Decision-Making Problems | Exercises Pending |
| 8 | Student Practice and Submissions | In Progress |
| 9 | Evaluation and Corrections | Pending |
| 10 | Key Learning Outcomes | Documented |

## Final Class Status

- Phase: P1 – JavaScript Fundamentals
- Day: Day 1
- Class: Class 5
- Topic: Conditions in JavaScript
- Theory: Documented
- Practical Exercises: Pending
- Evaluation: Pending
- Completion: Not Yet Completed

**Next Topic:** Loops in JavaScript (after completing this class and receiving approval).
