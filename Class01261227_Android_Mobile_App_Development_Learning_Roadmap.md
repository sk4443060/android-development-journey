# My Android Mobile App Development Learning Roadmap

**My starting point:** Complete beginner\
**My first platform:** Android\
**My learning approach:** Understand, practise, build, test, and explain
--- without blindly copying code.

------------------------------------------------------------------------

## Index

-   [1. My Goal](#1-my-goal)
-   [2. My Selected Technology Stack](#2-my-selected-technology-stack)
    -   [How the technologies will work
        together](#how-the-technologies-will-work-together)
-   [3. The Learning Roadmap](#3-the-learning-roadmap)
    -   [Phase 1 --- Programming Foundations with
        JavaScript](#phase-1-programming-foundations-with-javascript)
    -   [Phase 2 --- TypeScript
        Foundations](#phase-2-typescript-foundations)
    -   [Phase 3 --- React Foundations](#phase-3-react-foundations)
    -   [Phase 4 --- React Native and Android App
        Basics](#phase-4-react-native-and-android-app-basics)
    -   [Phase 5 --- NativeWind Styling](#phase-5-nativewind-styling)
    -   [Phase 6 --- Zustand State
        Management](#phase-6-zustand-state-management)
    -   [Phase 7 --- MySQL Database
        Foundations](#phase-7-mysql-database-foundations)
    -   [Phase 8 --- Node.js and API
        Integration](#phase-8-nodejs-and-api-integration)
    -   [Phase 9 --- Professional App
        Development](#phase-9-professional-app-development)
-   [4. Project Ladder](#4-project-ladder)
-   [5. How I Will Learn from Official
    Documentation](#5-how-i-will-learn-from-official-documentation)
    -   [Example: Adding a task to a
        list](#example-adding-a-task-to-a-list)
    -   [Documentation habits](#documentation-habits)
-   [6. My Study Routine](#6-my-study-routine)
-   [7. Rules I Will Follow](#7-rules-i-will-follow)
-   [8. How My Teacher Will Guide Me](#8-how-my-teacher-will-guide-me)
-   [9. My First Class --- Environment
    Check](#9-my-first-class-environment-check)
-   [10. Official Documentation Bookmark
    List](#10-official-documentation-bookmark-list)
-   [My Commitment](#my-commitment)

------------------------------------------------------------------------

## 1. My Goal

I want to become an independent mobile app developer.

I am not learning only to follow tutorials or finish one application. I
want to learn how to:

-   Understand a problem before writing code.
-   Break a large problem into small tasks.
-   Choose the right tool for each task.
-   Read and use official documentation.
-   Write code by myself.
-   Find and fix errors.
-   Build, test, and improve Android applications.
-   Connect an app to a secure backend and database.
-   Explain why I wrote the code in a particular way.

I will start from zero. I will not assume that I already know
programming, JavaScript, React, databases, or mobile development.

## 2. My Selected Technology Stack

I will focus on a small set of technologies. I will not keep changing
stacks or adding tools without a clear reason.

  ---------------------------------------------------------------------
  Technology                         What I will use it for
  ---------------------------------- ----------------------------------
  JavaScript                         Learn the programming foundations
                                     used by React Native

  TypeScript                         Write JavaScript with clear data
                                     types

  React                              Understand components, props,
                                     state, and hooks

  React Native                       Build the Android app interface
                                     and behaviour

  Expo                               Set up and run React Native
                                     projects more easily

  NativeWind                         Style React Native components with
                                     Tailwind-like utility classes

  Zustand                            Manage shared application state

  Node.js                            Build the server-side part of the
                                     application later

  MySQL                              Store application data in a
                                     database
  ---------------------------------------------------------------------

**Important:** Tailwind CSS is made for web development. For React
Native, I will use **NativeWind**, which provides a Tailwind-style
workflow for React Native. I will follow the documentation for the exact
NativeWind version used in my project.

### How the technologies will work together

My future application will use this general structure:

``` text
Android phone
    |
    |  React Native app
    |  TypeScript + NativeWind
    |  Zustand when shared state is needed
    |
    |  HTTPS requests
    v
Node.js + Express.js API
    |
    |  Database queries
    v
MySQL database
```

The mobile app will **not connect directly to MySQL**. The Node.js +
Express.js API will sit between the app and the database. This helps
protect database credentials and lets the server check permissions and
validate requests.

## 3. The Learning Roadmap

I will learn each topic when I have enough foundation to use it. I will
not try to learn every technology at the same time.

### Phase 1 --- Programming Foundations with JavaScript

**Purpose:** Learn how to give instructions to a computer and solve
small problems.

Topics:

-   What programming is
-   Values and variables
-   Strings, numbers, and booleans
-   Basic operators
-   Conditions (`if`, `else`)
-   Loops
-   Functions
-   Arrays
-   Objects
-   Basic problem-solving
-   Reading simple error messages

**Practice:** Small exercises such as checking a number, calculating a
total, finding an item in a list, and writing simple functions.

**Move forward when:** I can write and explain small JavaScript programs
without following a tutorial line by line.

Official learning resource: [MDN JavaScript
Guide](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide)

### Phase 2 --- TypeScript Foundations

**Purpose:** Learn how to describe the shape of data and catch many
mistakes before running the app.

Topics:

-   What TypeScript adds to JavaScript
-   Basic types
-   Type inference
-   Arrays and object types
-   Type aliases
-   Interfaces
-   Function parameter and return types
-   Optional properties
-   Union types
-   Basic generics when needed

**Practice:** Give types to the data and functions from my JavaScript
exercises.

**Move forward when:** I can describe the data used by a small feature
and understand common TypeScript errors.

Official resource: [TypeScript
Handbook](https://www.typescriptlang.org/docs/handbook/intro.html)

### Phase 3 --- React Foundations

**Purpose:** Understand the way React builds user interfaces from
reusable components.

Topics:

-   What a component is
-   JSX and TSX
-   Components and composition
-   Props
-   State
-   Events
-   `useState`
-   `useEffect` when appropriate
-   Rendering lists
-   Conditional rendering
-   Sharing data between components

**Practice:** Build small interface exercises and explain how data moves
through components.

**Move forward when:** I can build a small React interface and explain
the difference between props and state.

Official resource: [React Learn](https://react.dev/learn)

### Phase 4 --- React Native and Android App Basics

**Purpose:** Use React concepts to build a real mobile interface.

Topics:

-   How React Native differs from web React
-   `View`, `Text`, and `Image`
-   `TextInput` and `Pressable`
-   `ScrollView` and `FlatList`
-   Flexbox layouts
-   Styling
-   Handling user input
-   Screen-to-screen navigation
-   Keyboard behaviour
-   Android emulator and device testing
-   Basic platform differences

**Practice:** Build simple Android screens and connect user actions to
app behaviour.

**Move forward when:** I can create a few screens, move between them,
display lists, and handle user input.

Official resources:

-   [React Native
    Introduction](https://reactnative.dev/docs/getting-started)
-   [Expo Documentation](https://docs.expo.dev/)
-   [React Native
    Components](https://reactnative.dev/docs/components-and-apis)

### Phase 5 --- NativeWind Styling

**Purpose:** Make app screens clear, consistent, and easier to maintain.

Topics:

-   Utility classes
-   Spacing and sizing
-   Flexbox
-   Colours and typography
-   Borders and rounded corners
-   Reusable style patterns
-   Responsive layouts where needed
-   NativeWind configuration for the chosen version

**Practice:** Recreate simple screen layouts and improve the design of
earlier projects.

**Move forward when:** I can style common mobile layouts and understand
how the NativeWind setup works.

Official resource: [NativeWind
Documentation](https://www.nativewind.dev/)

### Phase 6 --- Zustand State Management

**Purpose:** Manage data that needs to be shared by different parts of
an app.

Topics:

-   What application state means
-   Local component state versus shared state
-   When a shared store is useful
-   Creating a store
-   State updates and actions
-   Reading selected parts of a store
-   TypeScript with Zustand
-   Avoiding unnecessary global state

**Practice:** Add shared state to a small app only when the feature
needs it.

**Move forward when:** I can explain why a value belongs in component
state or a shared Zustand store.

Official resource: [Zustand
Documentation](https://zustand.docs.pmnd.rs/)

### Phase 7 --- MySQL Database Foundations

**Purpose:** Understand how applications store and retrieve structured
information.

Topics:

-   What a database is
-   Tables, rows, and columns
-   Data types
-   Primary keys
-   Foreign keys
-   Creating tables
-   Adding, reading, updating, and deleting records (CRUD)
-   Filtering and sorting
-   Relationships
-   JOIN queries
-   Basic database design

**Practice:** Design a small database for tasks, expenses, or products
and write SQL queries.

**Move forward when:** I can design a few related tables and write basic
CRUD and JOIN queries.

Official resource: [MySQL Documentation](https://dev.mysql.com/doc/)

### Phase 8 --- Node.js and API Integration

**Purpose:** Build the secure connection between the mobile app and
MySQL.

Topics:

-   What a server does
-   Node.js fundamentals
-   What HTTP is
-   Requests and responses
-   REST API concepts
-   JSON
-   Routes and controllers
-   Input validation
-   Connecting Node.js to MySQL
-   Error handling
-   Authentication and authorization
-   Connecting React Native to the API
-   Protecting secrets and credentials

We may use Express.js for the API when we reach this phase. It is not
part of the first lessons.

**Practice:** Build an API that can create, read, update, and delete
records, then connect a mobile app to it.

Official resources:

-   [Node.js Learn](https://nodejs.org/en/learn)
-   [Express Documentation](https://expressjs.com/)
-   [MySQL Documentation](https://dev.mysql.com/doc/)

### Phase 9 --- Professional App Development

**Purpose:** Make applications more reliable and prepare them for real
users.

Topics will include:

-   Loading, empty, success, and error states
-   Form validation
-   Secure authentication
-   API and network error handling
-   Data persistence
-   Testing
-   Debugging
-   Performance basics
-   App permissions
-   Android builds
-   APK and Android App Bundle (AAB)
-   Release preparation
-   Google Play publishing process

I will learn these topics as they become relevant to a project.

**Learning order:** Node.js fundamentals first, Express.js next, then
MySQL integration and the connection from the Android app to the API. I
will not install or study Express.js during the first beginner lessons.

## 4. Project Ladder

Each project will introduce a small number of new ideas. I will not
build a large application before understanding the basics.

  ---------------------------------------------------------------------
  Project                            Main learning goals
  ---------------------------------- ----------------------------------
  1\. Counter App                    Components, button presses,
                                     numbers, and state

  2\. Calculator                     Functions, conditions, operators,
                                     and input

  3\. To-Do App                      Arrays, objects, TypeScript, and
                                     CRUD in the app

  4\. Expense Tracker                Multiple screens, navigation,
                                     NativeWind, and Zustand

  5\. Shopping App                   API, Node.js, MySQL, products,
                                     cart, and orders
  ---------------------------------------------------------------------

These are learning projects. I may build extra mini-exercises between
them.

A project is not complete just because it runs. I should be able to
explain its main components, data flow, important functions, and errors
I fixed.

## 5. How I Will Learn from Official Documentation

Official documentation will be my main technical reference. Tutorials
can help me understand an idea, but I will not depend on tutorials as my
only source.

For each new feature, I will follow this process:

1.  State the problem in simple words.
2.  Identify which technology is responsible for that part.
3.  Search that technology's official documentation.
4.  Read the relevant concept and example.
5.  Check the version and setup requirements.
6.  Close the example and try to write my own solution.
7.  Run the app and test the behaviour.
8.  Return to the documentation if I get stuck.
9.  Write a short note about what I learned.

### Example: Adding a task to a list

I may need more than one official guide:

-   React Native [Pressable](https://reactnative.dev/docs/pressable)
    explains how to respond to a press.
-   React [State](https://react.dev/learn/state-a-components-memory)
    explains how a component can remember changing data.
-   TypeScript [Object
    Types](https://www.typescriptlang.org/docs/handbook/2/objects.html)
    explains how to describe a task object.
-   NativeWind [Documentation](https://www.nativewind.dev/) explains the
    styling approach.

I will not read every documentation page from beginning to end. I will
learn how to find the right page for the problem I am solving.

### Documentation habits

-   Prefer official documentation for setup, APIs, and version-specific
    behaviour.
-   Check whether a guide is for the same major version as my installed
    package.
-   Read prerequisites before following a setup guide.
-   Understand configuration files before changing them.
-   Do not combine setup instructions from different versions.
-   If documentation and a tutorial disagree, investigate the version
    and prefer the official guidance for my installed version.

## 6. My Study Routine

My suggested daily routine is 2--3 focused hours. I can adjust it to my
real schedule.

  Activity                        Suggested time
  ----------------------------- ----------------
  Understand one concept              30 minutes
  Read official documentation         30 minutes
  Write code independently            60 minutes
  Test, debug, and review             30 minutes

I will spend more time practising than watching videos.

After every five or six lessons, I will have a revision session. I will
try to solve earlier exercises again without looking at my old solution.

## 7. Rules I Will Follow

1.  **No blind copy-paste.** I will understand code before using it.
2.  **No unnecessary packages.** I will add a library only when I
    understand why I need it.
3.  **No rushing.** I will move forward after I can use and explain the
    current concept.
4.  **No memorising code.** I will focus on understanding the logic.
5.  **Errors are part of learning.** I will read error messages and
    investigate them.
6.  **Small steps matter.** I will build small features before combining
    them into larger applications.
7.  **I will explain my work.** If I cannot explain a feature, I need
    more practice.
8.  **I will write my own code.** Hints and examples are allowed, but I
    will make the final implementation myself.

## 8. How My Teacher Will Guide Me

For each lesson, I want this teaching structure:

1.  **Concept:** Explain the topic from zero in easy English.
2.  **Why:** Explain why the concept exists and what problem it solves.
3.  **Thinking:** Show me how a developer approaches the problem.
4.  **Official documentation:** Give me the relevant official page and
    explain what to look for.
5.  **Practice:** Give me a small task to complete independently.
6.  **Challenge:** Give me a slightly different problem to test my
    understanding.
7.  **Review:** Review my approach and code after I share it.
8.  **Revision:** Help me identify what I should practise again.

Please do not immediately give me the complete solution when I am stuck.
Start with a question or hint. Give a stronger hint if I still cannot
proceed. Show a complete example only when it is needed to explain the
concept, and make sure I understand it.

Do not assume I know basic programming terms. Explain new terms in
simple English.

## 9. My First Class --- Environment Check

Before creating my first project, I will check my development tools.

Open the VS Code terminal using **Terminal → New Terminal**.

Run these commands one at a time:

``` bash
node -v
npm -v
java -version
adb devices
```

What they check:

  ---------------------------------------------------------------------
  Command                            Purpose
  ---------------------------------- ----------------------------------
  `node -v`                          Checks the installed Node.js
                                     version

  `npm -v`                           Checks the installed npm version

  `java -version`                    Checks the Java version available
                                     in the terminal

  `adb devices`                      Checks whether Android devices or
                                     emulators are visible to Android
                                     Debug Bridge
  ---------------------------------------------------------------------

I will share the command results with my teacher. If a command fails, I
will share the exact error instead of trying random fixes.

I will not install or change anything until I understand what is
missing.

## 10. Official Documentation Bookmark List

These are the main resources for my learning journey:

  -----------------------------------------------------------------------------------------
  Topic             Official resource
  ----------------- -----------------------------------------------------------------------
  JavaScript        [MDN JavaScript
                    Guide](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide)

  TypeScript        [TypeScript
                    Handbook](https://www.typescriptlang.org/docs/handbook/intro.html)

  React             [React Learn](https://react.dev/learn)

  React Native      [React Native Docs](https://reactnative.dev/docs/getting-started)

  Expo              [Expo Docs](https://docs.expo.dev/)

  NativeWind        [NativeWind Docs](https://www.nativewind.dev/)

  Zustand           [Zustand Docs](https://zustand.docs.pmnd.rs/)

  MySQL             [MySQL Docs](https://dev.mysql.com/doc/)

  Node.js           [Node.js Learn](https://nodejs.org/en/learn)

  Express.js        [Express Docs](https://expressjs.com/)
  -----------------------------------------------------------------------------------------

I will use the documentation that matches the version of each tool in my
project.

------------------------------------------------------------------------

## My Commitment

I understand that becoming a developer takes time. I may feel confused,
make mistakes, or need to repeat a lesson. That is normal.

I will measure progress by what I can build and explain independently
--- not by how many tutorials I have watched.

**My first goal is simple: learn the foundations, complete the Counter
App, and understand every important line I write.**

One small step at a time.
