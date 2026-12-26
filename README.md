# Office management in C++

A console program that keeps the employees of an office in a **doubly linked list**. A university project for the course on data structures, from 2022.

- **Manager** (PIN `1234`): add, list, promote, suspend and delete employees, search by job title, or list everyone from director to intern
- **Guest:** see names and job titles only

## Run it

```bash
g++ -o office main.cpp
./office
```

It starts with seven made-up employees. Nothing is saved when you close it.

## Fixed in December 2026

I ran the old version with the compiler's memory checker (`g++ -fsanitize=address,undefined`) and found that a linked list is easy to get almost right:

| Problem | What happened |
|---|---|
| A new employee's `next` pointer was never set | The list ran on into random memory and crashed |
| Deleting the first employee left `head` pointing at freed memory | The next listing read deleted data |
| Suspending an unknown number used a null pointer | Crash |
| The name was skipped when adding an employee | The line break after the menu choice was read as the name |

All four cases now run clean under the same checker.
