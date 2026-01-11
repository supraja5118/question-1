#Node.js Architecture

Node.js is a runtime environment that allows JavaScript to run outside the browser.
JavaScript Engine (V8)
V8 is an open-source JavaScript engine developed by Google.

It converts JavaScript code into machine code using Just-In-Time (JIT) compilation.

Responsibilities of V8:

Parsing JavaScript code

Executing JavaScript synchronously

Managing memory (garbage collection)


Node.js Core APIs
Core APIs are built-in modules provided by Node.js.

Examples:

fs – file system operations

http – creating servers

path – file path utilities

events – event handling

These APIs act as a bridge between JavaScript and the underlying system.

Many core APIs internally rely on libuv and native bindings.

Native Bindings
Native bindings connect JavaScript code with C/C++ code.

They allow Node.js to access low-level system features.

Used when JavaScript alone is not enough for performance or system access.

Example:

File system operations call native C++ functions through bindings.