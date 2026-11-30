# JS Basic — Foundational JavaScript Problems

<p align="center">
  <strong>Core JavaScript Fundamentals • Small Executable Problems • Learn-by-Doing</strong>
</p>

<p align="center">
  A structured collection of small, focused JavaScript exercises designed to build
  strong fundamentals through readable implementations, executable examples,
  experimentation, and practical problem solving.
</p>

<p align="center">

  <a href="https://developer.mozilla.org/en-US/docs/Web/JavaScript" target="_blank">
    <img src="https://img.shields.io/badge/JavaScript-ES5%2FES6%2B-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript ES5 ES6+ Documentation" />
  </a>

  <a href="https://nodejs.org/docs/latest/api/" target="_blank">
    <img src="https://img.shields.io/badge/Node.js-LTS-339933?style=for-the-badge&logo=node.js&logoColor=white" alt="Node.js LTS Documentation" />
  </a>

  <a href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide" target="_blank">
    <img src="https://img.shields.io/badge/Learning-Foundations-2563EB?style=for-the-badge" alt="JavaScript Learning Foundations" />
  </a>

  <a href="https://nodejs.org/docs/latest/api/" target="_blank">
    <img src="https://img.shields.io/badge/Style-Executable%20Examples-111827?style=for-the-badge" alt="Executable Examples with Node.js" />
  </a>

  <a href="https://opensource.org/license/mit" target="_blank">
    <img src="https://img.shields.io/badge/License-MIT-16A34A?style=for-the-badge" alt="MIT License" />
  </a>

</p>

<p align="center">
  <a href="#overview">Overview</a> •
  <a href="#learning-model">Learning Model</a> •
  <a href="#topics-covered">Topics</a> •
  <a href="#repository-structure">Structure</a> •
  <a href="#getting-started">Getting Started</a> •
  <a href="#coding-standards">Standards</a> •
  <a href="#contributing">Contributing</a>
</p>

---

# Overview

**JS Basic** is a foundational JavaScript problem collection focused on helping developers build strong language fundamentals through small, independent, executable examples.

Each file is designed around a simple principle:

> **One concept. One focused example. One opportunity to experiment.**

Instead of combining many concepts into a single large application, the collection breaks JavaScript fundamentals into small problems that can be:

- Read quickly
- Executed immediately
- Modified safely
- Compared with alternative implementations
- Rewritten from memory
- Used as interview preparation material

The examples are intentionally lightweight and avoid unnecessary frameworks or external dependencies.

---

# Why This Collection Exists

JavaScript fundamentals are the foundation for everything built later with:

```text
JavaScript
   ↓
React
   ↓
Node.js
   ↓
TypeScript
   ↓
Full-Stack Applications
```

Before working with advanced frameworks and abstractions, developers need a reliable understanding of:

- Variables
- Functions
- Arrays
- Objects
- Control flow
- Scope
- Closures
- Asynchronous behavior
- Modern ECMAScript syntax

This collection focuses on those fundamentals through practical repetition.

---

# Learning Philosophy

The recommended learning cycle is:

```text
Read
 ↓
Understand
 ↓
Run
 ↓
Modify
 ↓
Break
 ↓
Debug
 ↓
Rewrite
 ↓
Explain
```

The objective is not to memorize source code.

The objective is to understand the behavior well enough to reproduce the solution independently.

---

# Learning Model

Each file should ideally answer four questions:

```text
1. What is the concept?
2. How does it work?
3. What does the implementation produce?
4. What happens when the input changes?
```

A typical exercise can therefore be treated as:

```text
Problem / Concept
       ↓
Implementation
       ↓
Example Input
       ↓
Execution
       ↓
Output
       ↓
Experimentation
```

---

# Topics Covered

The collection focuses on core JavaScript concepts and practical language behavior.

## Primitive & Reference Types

Examples covering:

- Strings
- Numbers
- Booleans
- `null`
- `undefined`
- Objects
- Arrays
- Reference behavior

---

## Variables & Control Flow

Core language constructs include:

- `const`
- `let`
- Conditional statements
- `if / else`
- `switch`
- Comparison operators
- Logical operators
- Ternary expressions

---

## Loops & Iteration

Examples include:

```text
for
for...of
for...in
while
do...while
```

These examples focus on understanding iteration mechanics and choosing an appropriate looping construct.

---

## Functions

The collection covers common function patterns such as:

- Function declarations
- Function expressions
- Arrow functions
- Parameters
- Return values
- Default parameters
- Function composition

---

## Arrays

Array-focused examples include methods such as:

```text
map
filter
reduce
find
forEach
includes
indexOf
push
pop
```

The goal is to understand both what each method does and when it is useful.

---

## Objects

Examples explore:

- Object creation
- Property access
- Property mutation
- Property deletion
- `Object.keys()`
- `Object.values()`
- `Object.entries()`
- `for...in`

---

## Scope

The collection introduces important JavaScript scope concepts:

```text
Global Scope
    ↓
Function Scope
    ↓
Block Scope
    ↓
Lexical Scope
```

Understanding scope is essential for later topics such as closures, modules, and asynchronous programming.

---

## Closures

Closure-oriented exercises demonstrate how functions can retain access to variables from their lexical environment.

Conceptually:

```text
Outer Function
      ↓
Creates Variable
      ↓
Returns Inner Function
      ↓
Inner Function Remembers State
```

---

## Hoisting

Examples explore the behavior of:

- Variable declarations
- Function declarations
- `var`
- `let`
- `const`

The intention is to understand JavaScript execution behavior rather than simply memorizing rules.

---

## Event Loop & Asynchronous Behavior

The collection introduces foundational ideas behind:

```text
Call Stack
   ↓
Web / Runtime APIs
   ↓
Task Queue
   ↓
Microtask Queue
   ↓
Event Loop
```

These concepts become particularly important when moving into:

- Promises
- `async/await`
- Timers
- Fetch
- Node.js

---

# ES6+ Topics

Modern JavaScript examples include:

- Destructuring
- Spread syntax
- Rest parameters
- Template literals
- Classes
- Arrow functions
- Modern array methods
- Block-scoped variables

The goal is to become comfortable reading and writing modern JavaScript syntax.

---

# Problem Style

Each exercise is intentionally small.

Instead of:

```text
One giant example
     ↓
Multiple concepts
     ↓
Hard to isolate
```

the collection follows:

```text
One file
   ↓
One primary concept
   ↓
One focused implementation
   ↓
One clear output
```

This makes experimentation faster and debugging easier.

---

# File Naming Convention

Files use descriptive **kebab-case** names.

Examples:

```text
array.js
array-push-pop.js
array-include-indexOf.js

function.js
function-return.js
function-parameter.js

for-loop.js
for-of-loop.js
while-loop.js

object-entries.js
object-delete.js
object-for-in-loop.js
```

Descriptive filenames make the collection searchable without requiring users to open every file first.

---

# Repository Structure

```text
js-basic/
│
├── README.md
│
├── array.js
├── array-push-pop.js
├── array-include-indexOf.js
│
├── function.js
├── function-return.js
├── function-parameter.js
│
├── for-loop.js
├── for-of-loop.js
├── while-loop.js
│
├── object-entries.js
├── object-delete.js
├── object-for-in-loop.js
│
└── ...
```

The collection intentionally uses a flat, easy-to-browse structure because the primary goal is quick concept discovery and execution.

---

# Running an Example

The examples are designed to run directly with Node.js.

From the parent repository:

```powershell
cd js-basic
```

Then execute an example:

```powershell
node array.js
```

or:

```powershell
node function-return.js
```

or:

```powershell
node object-entries.js
```

The exact output depends on the individual example.

---

# Prerequisites

Recommended environment:

- Node.js LTS
- npm
- Git
- A code editor such as VS Code

No frontend framework or build system is required for the basic examples.

---

# Recommended Learning Workflow

## Step 1 — Choose a Topic

Pick one concept you want to understand.

Example:

```text
Functions
```

---

## Step 2 — Find the Relevant File

Look for an appropriately named file:

```text
function-return.js
```

---

## Step 3 — Read Before Running

First understand:

- Inputs
- Variables
- Control flow
- Function behavior
- Expected output

---

## Step 4 — Execute

```bash
node function-return.js
```

---

## Step 5 — Modify

Change the input or implementation.

For example:

```js
const result = calculate(10);
```

Change to:

```js
const result = calculate(25);
```

Observe the behavior.

---

## Step 6 — Rebuild It Yourself

Close the original file and implement the problem without looking at the solution.

This step is where memorization turns into understanding.

---

## Step 7 — Explain It

Try to answer:

```text
Why does this work?
Why was this syntax used?
What happens with invalid input?
What is the complexity?
Could it be written differently?
```

---

# Coding Contract

Because these are educational examples, the files intentionally remain lightweight.

## Inputs

Examples may:

- Define local variables
- Accept function parameters
- Use simple values
- Demonstrate small data structures

## Outputs

Most examples either:

- Log output with `console.log()`
- Return a value
- Demonstrate a JavaScript behavior

## Error Handling

Primitive exercises may intentionally avoid complex production-grade error handling.

The purpose is to isolate the language concept first.

More advanced repositories can introduce comprehensive validation later.

---

# Edge Cases

When experimenting with a solution, consider:

### Empty Values

```text
""
[]
{}
```

### Nullish Values

```text
null
undefined
```

### Boundary Values

```text
0
1
-1
Number.MAX_SAFE_INTEGER
```

### Large Collections

Consider how an algorithm behaves as input size increases.

For example:

```text
O(n²)
```

may behave very differently from:

```text
O(n)
```

when the dataset becomes large.

---

# Mutation vs Immutability

Array examples should help distinguish between methods that mutate data and methods that produce new values.

For example, developers should understand the difference between:

```text
push()
pop()
splice()
```

and:

```text
map()
filter()
slice()
```

This becomes increasingly important when working with React state and functional programming patterns.

---

# JavaScript Execution Model

A deeper understanding of JavaScript requires more than syntax.

The collection encourages exploration of:

```text
Source Code
    ↓
Parsing
    ↓
Execution Context
    ↓
Call Stack
    ↓
Runtime APIs
    ↓
Queues
    ↓
Event Loop
```

This provides a conceptual bridge toward advanced JavaScript.

---

# Interview Preparation

These exercises can also be used as a lightweight interview-preparation resource.

Common discussion areas include:

```text
Variables
Functions
Arrays
Objects
Scope
Closures
Hoisting
Iteration
Mutation
Callbacks
Async behavior
ES6+
```

For each problem, practice explaining:

1. What the code does.
2. Why it works.
3. What happens for edge cases.
4. Whether there is another approach.
5. The expected time and space complexity when applicable.

---

# From Basic to Advanced

This folder can be viewed as the first layer of a broader JavaScript learning path.

```text
JS Basic
   ↓
Arrays & Objects
   ↓
Functions
   ↓
Scope & Closures
   ↓
Asynchronous JavaScript
   ↓
DOM & Browser APIs
   ↓
Modern JavaScript
   ↓
Advanced JavaScript
   ↓
TypeScript
   ↓
React / Node.js
```

The purpose of the basic layer is to make the later layers easier to understand.

---

# Coding Standards

Keep examples:

- Short
- Focused
- Readable
- Executable
- Dependency-free where possible
- Easy to modify

Prefer:

```js
const userName = "Alex";
```

over:

```js
const x = "Alex";
```

Use names that communicate intent.

---

# Recommended JavaScript Style

Prefer modern syntax where it improves clarity:

```js
const values = [1, 2, 3];

const doubled = values.map((value) => value * 2);
```

Use `let` only when reassignment is necessary.

Avoid unnecessary global variables.

Keep examples focused on the concept being demonstrated.

---

# Comments

Comments should explain **why**, not merely repeat the code.

Poor:

```js
// Add two numbers
const result = a + b;
```

Better:

```js
// Keep the calculation separate so the function can be reused.
const result = add(a, b);
```

For educational examples, short contextual comments are encouraged.

---

# Dependency Philosophy

The basic collection intentionally avoids external dependencies whenever possible.

A fundamental JavaScript concept should generally be demonstrated with JavaScript itself.

Instead of:

```text
JavaScript concept
+
large dependency
```

prefer:

```text
JavaScript concept
+
native language feature
```

This keeps the examples portable and easier to understand.

---

# Testing & Validation

The folder does not require a dedicated automated test framework for every primitive example.

The simplest validation method is:

```bash
node example-file.js
```

For pure reusable functions, automated tests can be added later.

Recommended future tools include:

- Jest
- Vitest
- Node.js built-in test runner

---

# Example Future Test

A pure function can eventually be tested like this:

```js
import test from "node:test";
import assert from "node:assert/strict";

test("adds two numbers", () => {
  assert.equal(add(2, 3), 5);
});
```

The important architectural principle is to keep logic independently callable whenever practical.

---

# Quality Checklist

Before considering an example complete:

```text
[ ] Filename describes the concept
[ ] Example has a clear purpose
[ ] Variables have meaningful names
[ ] Code is easy to read
[ ] Output is understandable
[ ] Edge cases considered
[ ] No unnecessary dependencies
[ ] Example can be executed independently
[ ] Comments explain important reasoning
```

---

# Contributing

Contributions are welcome.

The easiest way to contribute is to add a small, focused JavaScript example that teaches one meaningful concept.

## Contribution Rules

### One Primary Concept Per File

Avoid combining unrelated concepts.

### Descriptive Filename

Use kebab-case.

Example:

```text
array-find-first-even.js
```

### Include an Example

Prefer a small runnable demonstration:

```js
console.log(findFirstEven([1, 3, 4, 7]));
```

### Keep Dependencies Out

Do not add a package when native JavaScript is sufficient.

### Explain Non-Obvious Behavior

Add concise comments where the behavior may not be immediately obvious.

---

# Contribution Workflow

Create a branch:

```bash
git checkout -b feature/add-array-examples
```

Add the new example:

```text
js-basic/
└── array-find-first-even.js
```

Run it:

```bash
node array-find-first-even.js
```

Then commit:

```bash
git add .
git commit -m "feat(js-basic): add array search example"
```

Push:

```bash
git push origin feature/add-array-examples
```

Open a Pull Request with a short explanation of what the example teaches.

---

# Pull Request Checklist

Before submitting:

```text
[ ] File uses kebab-case
[ ] One main concept is demonstrated
[ ] Code is readable
[ ] Example runs successfully
[ ] Output is understandable
[ ] No unnecessary dependency added
[ ] Comments are concise
[ ] Existing examples are not broken
[ ] Commit message is descriptive
```

---

# Git Commit Convention

Recommended Conventional Commit-style messages:

```text
feat(js-basic): add array iteration example
feat(js-basic): add function parameter examples
feat(js-basic): add object entries example
fix(js-basic): correct loop example output
refactor(js-basic): simplify array example
docs(js-basic): improve fundamentals guide
test(js-basic): add validation for utility examples
chore(js-basic): organize foundational examples
```

Avoid vague messages such as:

```text
update
changes
final
new code
fix
```

---

# Roadmap

## Fundamentals

```text
[x] Variables
[x] Control flow
[x] Functions
[x] Arrays
[x] Objects
[x] Loops
```

## Language Concepts

```text
[x] Scope
[x] Closures
[x] Hoisting
[x] ES6+ syntax

[ ] Promises
[ ] async/await
[ ] Event loop deep dive
[ ] Modules
[ ] Prototypes
[ ] `this`
```

## Engineering Improvements

```text
[ ] Add automated tests
[ ] Add complexity notes
[ ] Add expected output to every file
[ ] Add learning metadata
[ ] Add topic index
[ ] Add difficulty levels
[ ] Add CI validation
```

---

# Future Structure

As the collection grows, it can evolve from a flat folder into a more structured learning system:

```text
js-basic/
│
├── fundamentals/
│   ├── variables/
│   ├── control-flow/
│   └── operators/
│
├── functions/
│   ├── declarations/
│   ├── parameters/
│   └── returns/
│
├── arrays/
│   ├── basics/
│   ├── methods/
│   └── problems/
│
├── objects/
│   ├── properties/
│   ├── methods/
│   └── iteration/
│
├── scope/
├── closures/
├── hoisting/
└── async/
```

This structure should only be introduced when the number of examples makes it genuinely useful.

---

# Engineering Perspective

The purpose of this folder is not to demonstrate sophisticated architecture.

It is to build the foundation required for sophisticated architecture later.

The progression is:

```text
Small Problem
     ↓
Correct Solution
     ↓
Clear Reasoning
     ↓
Reusable Pattern
     ↓
Strong Fundamentals
     ↓
Advanced Engineering
```

A developer who understands the fundamentals can make better decisions when working with larger abstractions.

---

# What This Collection Demonstrates

From a portfolio and learning perspective, this collection demonstrates:

### JavaScript Fundamentals

Understanding of the core language and common syntax.

### Problem Solving

Ability to translate small requirements into working implementations.

### Code Readability

Use of meaningful names and focused examples.

### Practical Experimentation

Examples are executable and easy to modify.

### Interview Preparation

The concepts overlap with common entry-level and intermediate JavaScript discussions.

### Learning Discipline

The repository encourages understanding through repetition and experimentation rather than passive reading.

---

# Project Philosophy

> **Small problems build strong fundamentals. Strong fundamentals make complex systems easier to build.**

The purpose of `js-basic` is therefore simple:

```text
Learn
 ↓
Practice
 ↓
Experiment
 ↓
Understand
 ↓
Build
```

# Maintainer

<p align="center">
  <strong>Md Abu Kayser</strong>
</p>

<p align="center">
  Full-Stack Engineer
</p>

<p align="center">
  <a href="https://github.com/lxfx057">
    GitHub
  </a>
  •
  <a href="mailto:lukefinaldi@gmail.com">
    Email
  </a>
</p>

For collaboration, technical discussions, portfolio reviews, or professional opportunities, please reach out through GitHub or email.

---

<p align="center">
  <a href="#js-basic--foundational-javascript-problems">⬆ Back to top</a>
</p>

<p align="center">
  <strong>Learn the fundamentals. Practice deliberately. Build with confidence.</strong>
</p>

<p align="center">
  Built with JavaScript and a commitment to understanding the language deeply.
</p>
