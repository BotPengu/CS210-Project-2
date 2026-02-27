# CS 210 – Project Two: Airgead Banking Investment Calculator

**Michael A. Silva | CS-210 | Southern New Hampshire University**

---

## Project Summary

This project was built for Airgead Banking, a client of Chada Tech, who wanted a tool to help high school students understand compound interest and why saving early matters. The app takes in an initial investment, monthly deposit, annual interest rate, and number of years, then spits out two tables — one showing growth without monthly deposits and one with them. The goal is pretty simple: show students side by side what a difference consistent saving makes over time. I planned it out with pseudocode first, then built it in C++ using object-oriented design to keep everything clean and organized.

---

## Reflection

### What did I do particularly well?

The input validation is what I'm most proud of here. I didn't want the program to just blow up if someone typed a letter instead of a number, so I built separate functions to handle that and layered in exception handling on top for things like negative values. It's not flashy but it makes the program actually usable, and I think that matters more than most people give it credit for.

### Where could I enhance this code?

The table formatting is probably the weakest part — I leaned on tab characters a lot and they don't play nicely when numbers get long. Swapping those out for proper `setw()` calls would fix that. I'd also like to get rid of `system("cls")` and `system("PAUSE")` since those are Windows-only and would break on anything else. Down the road, letting users export the results to a file would make it genuinely useful beyond just being a school project.

### What was most challenging, and how did I overcome it?

Getting the monthly compounding math right took me longer than I expected. The trick is that interest each month is calculated on the balance *plus* that month's deposit before the deposit actually gets added — and if you get that order wrong your numbers are off. I ended up working through it by hand with sample values and cross-checking against an online calculator until everything lined up. Having the pseudocode already written helped a lot because I could compare my logic line by line instead of trying to debug blind.

### What skills from this project are transferable?

Honestly, the pseudocode-first habit is something I'll keep using. It sounds like extra work but it saved me a ton of debugging time. Beyond that, building proper input validation, structuring a class with clean accessors and private members, and using exception handling are all things that show up in pretty much every real project.

### How did I make this program maintainable, readable, and adaptable?

I tried to be consistent with naming — `m_` for member variables, `t_` for parameters, camelCase for functions — so anyone reading it can tell what things are at a glance. Splitting everything across three files also helps because if something needs to change in the class logic, you're not digging through the main file to find it, and vice versa.

---

## Files Included

| File | Description |
|---|---|
| `Banking.h` | Class declaration for the `Banking` object |
| `Banking.cpp` | Implementation of the `Banking` class methods |
| `BankingMain.cpp` | Main program entry point; handles user I/O and program flow |
| `CS_210_Project_Two_Pseudocode.docx` | Pseudocode written before development to plan out the logic |

---

## How to Compile and Run

This was built in Visual Studio on Windows. To compile with g++:

```bash
g++ BankingMain.cpp Banking.cpp -o BankingCalculator
./BankingCalculator
```

> **Note:** `system("cls")` and `system("PAUSE")` are Windows-only. On Linux/macOS swap them out for `system("clear")` and a `cin.get()` pause.
