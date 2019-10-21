Concurrency in very simple terms means that two or more processes (or threads) run together, but not at the same time. Only one process executes at once.

meaning they’ll perform a file I/O asynchronously without blocking the main thread. (*non-blocking I/O)

an I/O functions is non-blocking; it will continue in the background asynchronously and the program will simply move on to the next line of code without waiting for the I/O function to complete. And this is why we pass in a ‘callback function’ to execute after our asynchronous I/O function completes

To overcome callback hell promise is used, sort of chain an infinite set of Promises, all asynchronous, but runs line-by-line as our brains expect code to run!


Enter: Async and Await; The dynamic duo!
These bad boys are all about making async code even more readable and maintainable — so much so than chained promises. These allow us to write asynchronous code that is synonymous to “normal” sync (blocking) code we’d usually see in syntax in other programming languages.
Async and Await requires a couple of things:
await can ‘wait’ for a async function to resolve or reject a value and allows us to handle the return value without using .then() or .catch()
async is a special keyword attached to function declarations to let the Node interpreter know that it’s an asynchronous function.
e.g. async function foo(){...} or async () => {...}
Important! await can only be used inside an async function.