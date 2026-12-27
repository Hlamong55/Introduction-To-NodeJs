# Module 5: JavaScript Module Systems (CommonJS vs ESM) 📦

This module explores JavaScript's module systems and function scope concepts: **CommonJS (CJS), ECMAScript Modules (ESM), and Immediately Invoked Function Expression (IIFE).**

---

## 📂 Project Structure

```text
.
├── commonjs/
│   ├── file1.js
│   ├── file2.js
│   └── utils/
│       └── add.js
│
├── esm/
│   ├── file1.mjs
│   ├── file2.mjs
│   └── file3.mjs
│
└── IIFE/
    ├── file1.js
    └── file2.js
```

---

## 🔹 1. CommonJS (`commonjs/`)

CommonJS is the traditional module format used natively by Node.js. It evaluates and loads modules synchronously.

### Key Concepts & Code Breakdown:

- **Exporting values (`commonjs/file1.js`):**

  ```javascript
  const a = 100;
  const b = 50;

  module.exports = { a, b };
  ```

- **Exporting functions (`commonjs/utils/add.js`):**

  ```javascript
  function add(x, y) {
    return x + y;
  }

  module.exports = add;
  ```

- **Importing with `require`, Destructuring & Aliasing (`commonjs/file2.js`):**

  ```javascript
  const { a: x, b: y } = require("./file1.js");
  const add = require("./utils/add.js");

  console.log("Additions : ", add(x, y));
  ```

### How to Run CommonJS:

```bash
node commonjs/file2.js
```

**Output:**

```text
Additions : 150
```

---

## 🔹 2. ECMAScript Modules (`esm/`)

ESM is the official ECMAScript standard for JavaScript modules. It uses static analysis, making it tree-shakeable and browser-compatible.

### Key Concepts & Code Breakdown:

- **Default Export (`esm/file1.mjs`):**

  ```javascript
  const a = 100;
  export default a;
  ```

- **Named Exports (`esm/file3.mjs`):**

  ```javascript
  export const a = 100;
  export const b = 100;
  ```

- **Default & Named Imports with Aliasing (`esm/file2.mjs`):**

  ```javascript
  import a from "./file1.mjs";
  import { b as value } from "./file3.mjs";

  console.log(value);
  ```

### How to Run ESM:

```bash
node esm/file2.mjs
```

**Output:**

```text
100
```

---

## 🔹 3. Immediately Invoked Function Expression (IIFE)

IIFE stands for **Immediately Invoked Function Expression**. It is a JavaScript function that is defined and executed immediately after its creation.

IIFEs are commonly used to create a private scope and prevent variable name conflicts.

### Key Concepts & Code Breakdown:

- **Variable Declaration and Scope (`IIFE/file1.js`):**

  ```javascript
  var a = 10;
  var a = 20;

  // console.log(a);

  let b = 100;
  b = 50;

  // console.log(b);

  (() => {
    let x = 100;
    console.log(x);
  })();

  (() => {
    let x = 200;
    console.log(x);
  })();
  ```

  Here:
  - `var` allows redeclaration of the same variable.
  - `let` allows reassignment but does not allow redeclaration in the same scope.
  - Each IIFE creates its own scope.
  - The same variable name `x` can be used in different IIFEs without conflict.

- **Multiple IIFEs (`IIFE/file2.js`):**

  ```javascript
  (() => {
    function f1() {
      console.log("Bijoy");
    }

    f1();
  })();

  (() => {
    function f1() {
      console.log("Hlamong");
    }

    f1();
  })();
  ```

  Here:
  - Both functions are executed immediately.
  - Each IIFE has its own local scope.
  - The function name `f1` can be reused without creating a naming conflict.

### How to Run IIFE:

Run the first file:

```bash
node IIFE/file1.js
```

**Output:**

```text
100
200
```

Run the second file:

```bash
node IIFE/file2.js
```

**Output:**

```text
Bijoy
Hlamong
```

---

## ⚖️ CommonJS vs ESM vs IIFE Comparison

| Feature | CommonJS (CJS) | ECMAScript Modules (ESM) | IIFE |
| :--- | :--- | :--- | :--- |
| **Purpose** | Module system | Module system | Function scope |
| **Import Syntax** | `require()` | `import` | Not required |
| **Export Syntax** | `module.exports` | `export` | Not required |
| **Execution** | Runtime loading | Module-based loading | Immediately executed |
| **Scope** | Module scope | Module scope | Function scope |
| **File Extension** | `.js` (default in CommonJS) | `.mjs` or `.js` with `"type": "module"` | `.js` |
| **Main Use** | Node.js modules | Modern JavaScript modules | Private scope and avoiding variable conflicts |

**Note:** CommonJS and ESM are module systems, whereas IIFE is a JavaScript function pattern used to create an isolated scope. They serve different purposes.
