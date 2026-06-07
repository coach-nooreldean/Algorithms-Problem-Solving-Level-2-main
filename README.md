# Algorithms & Problem Solving — Level 2

Welcome to the **Algorithms & Problem Solving — Level 2** repository. This project contains a structured collection of **50 C++ programs** aimed at solving fundamental-to-intermediate algorithmic problems. These exercises are inspired by the structured curriculum of Abu-Hadhoud (Programming Advices), specifically designed to strengthen coding logic, problem-solving skills, and basic algorithm design in C++.

---

## 🚀 Key Learning Areas & Concepts Covered

This repository demonstrates proficiency in several fundamental computer science concepts:
- **Digit Manipulation & Modulo Arithmetic:** Splitting numbers, reversing digits, finding frequency, checking palindromes.
- **Pattern Generation:** Nested loops to print custom geometric shapes, number patterns, and alphabet structures.
- **Randomization:** Generating pseudo-random numbers, characters (capital, small, special, numeric), and security keys.
- **Array Operations:** Filtering, copying, searching (linear), shuffling, summing, averaging, and removing duplicates.
- **Custom Mathematical Functions:** Building manual replacements for standard functions (`abs`, `round`, `floor`, `ceil`, `sqrt`) using basic arithmetic logic.

---

## 📂 Project Structure

```bash
├── code/
│   ├── 1.cpp to 50.cpp   # Source files for each solution
│   ├── build/            # Build artifact directory
│   └── output/           # Compiled executable outputs
├── .gitignore            # Clean git configuration
└── README.md             # Project documentation (this file)
```

---

## 📊 Complete Problem Index

Below is a detailed index of all 50 solved challenges, along with the source files and core logic implemented in each:

| # | Problem Title | Source File | Core C++ Concepts Used |
|---|---------------|-------------|-------------------------|
| 1 | **Multiplication Table (1 to 10)** | [1.cpp](code/1.cpp) | Nested loops, `cout` formatting |
| 2 | **Prime Numbers from 1 to N** | [2.cpp](code/2.cpp) | Custom enums, loop optimization (`round(N/2)`) |
| 3 | **Perfect Number Checker** | [3.cpp](code/3.cpp) | Sum of divisors, arithmetic comparison |
| 4 | **Perfect Numbers from 1 to N** | [4.cpp](code/4.cpp) | Nested loops, helper function abstraction |
| 5 | **Print Digits in Reverse Order** | [5.cpp](code/5.cpp) | Modulo `% 10` extraction, integer division `/ 10` |
| 6 | **Sum of Digits** | [6.cpp](code/6.cpp) | Cumulative sum, digit extraction loops |
| 7 | **Reverse a Number** | [7.cpp](code/7.cpp) | Building reversed integer, printing logic |
| 8 | **Digit Frequency (Single)** | [8.cpp](code/8.cpp) | Counting specific digit occurrence in a number |
| 9 | **Digit Frequency (All Digits)** | [9.cpp](code/9.cpp) | Nested traversal of digits 0–9 to calculate frequency |
| 10 | **Print Digits in Order** | [10.cpp](code/10.cpp) | Number reversing followed by digit extraction |
| 11 | **Palindrome Number Checker** | [11.cpp](code/11.cpp) | Reverse comparison, boolean functions |
| 12 | **Inverted Number Pattern** | [12.cpp](code/12.cpp) | Decrementing loops, nested character/number printing |
| 13 | **Standard Number Pattern** | [13.cpp](code/13.cpp) | Incrementing loops, nested formatting |
| 14 | **Inverted Letter Pattern** | [14.cpp](code/14.cpp) | ASCII character manipulation, decrementing loops |
| 15 | **Standard Letter Pattern** | [15.cpp](code/15.cpp) | ASCII character casting, incrementing nested loops |
| 16 | **Letter Combinations (AAA to ZZZ)** | [16.cpp](code/16.cpp) | Triple nested loops, character ASCII bounds |
| 17 | **3-Letter Password Guesser** | [17.cpp](code/17.cpp) | Brute-force simulation, string comparison, loop counter |
| 18 | **Text Encryption & Decryption** | [18.cpp](code/18.cpp) | Simple caesar cipher shift, character manipulation |
| 19 | **Random Number Generator (1 to 10)** | [19.cpp](code/19.cpp) | Using `rand()`, `srand()` with `time(NULL)` |
| 20 | **Random Character Generator** | [20.cpp](code/20.cpp) | Switch cases, ASCII ranges for lower/upper/special/numbers |
| 21 | **License Key Generator** | [21.cpp](code/21.cpp) | Random word construction, formatted dash spacing |
| 22 | **Element Frequency in Array** | [22.cpp](code/22.cpp) | Array input, target matching, count accumulator |
| 23 | **Fill Array with Random Numbers** | [23.cpp](code/23.cpp) | Array traversal, populating with random integers |
| 24 | **Find Max Element in Array** | [24.cpp](code/24.cpp) | Linear array scanning, tracking maximum value |
| 25 | **Find Min Element in Array** | [25.cpp](code/25.cpp) | Linear array scanning, tracking minimum value |
| 26 | **Sum of Array Elements** | [26.cpp](code/26.cpp) | Loop summation, arithmetic array reduction |
| 27 | **Average of Array Elements** | [27.cpp](code/27.cpp) | Utilizing sum logic, floating-point division |
| 28 | **Copy Array** | [28.cpp](code/28.cpp) | Element-by-element array assignment |
| 29 | **Copy Prime Elements to New Array** | [29.cpp](code/29.cpp) | Conditional filtering, secondary array index tracker |
| 30 | **Sum of Two Arrays (Element-wise)** | [30.cpp](code/30.cpp) | Simultaneous double-array indexing |
| 31 | **Shuffle Array (Randomize)** | [31.cpp](code/31.cpp) | Custom swap mechanism, index randomized shuffling |
| 32 | **Copy Array in Reverse Order** | [32.cpp](code/32.cpp) | Double pointer mapping (`i` and `length - 1 - i`) |
| 33 | **Fill Array with Random Keys** | [33.cpp](code/33.cpp) | Array of strings, key generator integration |
| 34 | **Find Number in Array (Index Search)** | [34.cpp](code/34.cpp) | Linear search, returning matched index position |
| 35 | **Check Number Existence in Array** | [35.cpp](code/35.cpp) | Linear search, boolean lookup |
| 36 | **Semi-Dynamic Array Insertion** | [36.cpp](code/36.cpp) | Interactive user loops, updating array size reference |
| 37 | **Copy Array via Append Function** | [37.cpp](code/37.cpp) | Abstraction of insertion logic using pass-by-reference |
| 38 | **Copy Odd Numbers via Append** | [38.cpp](code/38.cpp) | Array filtering (odd only) and dynamic-like copy |
| 39 | **Copy Prime Numbers via Append** | [39.cpp](code/39.cpp) | Array filtering (prime only) and dynamic-like copy |
| 40 | **Copy Distinct Elements (Unique)** | [40.cpp](code/40.cpp) | Deduplication search filter prior to appending |
| 41 | **Palindrome Array Checker** | [41.cpp](code/41.cpp) | Array symmetry verification |
| 42 | **Count Odd Numbers in Array** | [42.cpp](code/42.cpp) | Counting elements satisfying `num % 2 != 0` |
| 43 | **Count Even Numbers in Array** | [43.cpp](code/43.cpp) | Counting elements satisfying `num % 2 == 0` |
| 44 | **Count Positive Numbers in Array** | [44.cpp](code/44.cpp) | Counting elements satisfying `num > 0` |
| 45 | **Count Negative Numbers in Array** | [45.cpp](code/45.cpp) | Counting elements satisfying `num < 0` |
| 46 | **Custom Absolute Value (`MyABS`)** | [46.cpp](code/46.cpp) | Manual sign checking and negation |
| 47 | **Custom Round Function (`MyRound`)** | [47.cpp](code/47.cpp) | Extracting fractional part, rounding threshold (`>= 0.5`) |
| 48 | **Custom Floor Function (`MyFloor`)** | [48.cpp](code/48.cpp) | Truncating floating-point numbers |
| 49 | **Custom Ceil Function (`MyCeil`)** | [49.cpp](code/49.cpp) | Incrementing float values if fractional part exists |
| 50 | **Custom Square Root (`MySqrt`)** | [50.cpp](code/50.cpp) | Re-implementing square root using `pow(num, 0.5)` |

---

## 🛠️ How to Compile and Run

To compile and execute any C++ file, use a standard compiler such as `g++`.

### Compilation

```bash
# Example: Compile problem 1
g++ -O3 code/1.cpp -o code/output/1
```

### Execution

```bash
# Run the compiled binary
./code/output/1
```

---

## 📈 Quality Review & Feedback

This codebase serves as a solid foundation for problem-solving. Below are structural insights and suggestions to elevate the code quality to professional standards:

### 🌟 Strengths
- **Logical Modularization:** Good segregation of tasks. Input fetching (`readpositivenumber`), logic computations (`checkprime`), and visual presentation are separated into clean, cohesive functions.
- **Readability:** Variables are named clearly according to their intent, making the solution flow easy to follow.
- **Comprehensive Coverage:** Excellent range of tasks progressing from basic loops to mathematical algorithms and custom libraries.

### 🛠️ Recommended Improvements
1. **Remove Compiled Binaries from Source Control:** 
   - Files without extensions (like `code/1`, `code/2`, etc.) are compiled executables. Keeping them in Git inflates repository size and is platform-dependent.
   - *Fix applied:* A `.gitignore` file has been added to exclude these binaries.
2. **Modernize Random Number Generation:**
   - The files use standard `rand()` and `srand()`, which are legacy C-style generators. They suffer from poor uniform distribution and are deterministic on small runs.
   - *Alternative:* Utilize `<random>` (`std::mt19937` and `std::uniform_int_distribution`) in modern projects.
3. **Use `std::vector` for Arrays:**
   - Arrays are currently declared with a fixed size limit (e.g., `arr[100]`), which risks buffer overflows if bounds are exceeded. 
   - *Alternative:* Using `std::vector<int>` allows for dynamically sized arrays, providing safety and standard-library utility functions.
4. **Optimizing Prime Checker (`2.cpp`, `29.cpp`, `39.cpp`):**
   - The primality check function loops from `2` to `num/2`. This is an `O(N)` operation.
   - *Optimization:* A loop checking up to `sqrt(num)` reduces runtime complexity to `O(√N)`, which is significantly faster for large numbers.
5. **Fix Typographical Errors in Prompts:**
   - Standardize spelling across functions and terminal output (e.g., changing `remender` to `remainder`, `positeve` to `positive`, and `spechalchar` to `specialchar`).