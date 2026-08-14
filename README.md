#  Increasing Letter Triangle in Python

A Python implementation of an **Increasing Letter Triangle** using nested loops and character conversion.

The pattern starts from `A` on every row and progressively adds the next alphabet characters as the number of columns increases.

##  Pattern Preview

For `N = 5`:

```text
A
A B
A B C
A B C D
A B C D E
```

##  How It Works

The program uses nested loops:

* The **outer loop** controls the rows.
* The **inner loop** determines how many letters are printed in each row.
* `chr(65 + j)` converts numeric ASCII values into uppercase letters.

For example:

```python
chr(65) → A
chr(66) → B
chr(67) → C
```

The inner loop runs from `0` to `i`, so each new row contains one additional letter.

##  Implementation

```python
class Solution:
    def pattern14(self, N):
        for i in range(N):
            for j in range(i + 1):
                print(chr(65 + j), end=" ")
            print()


sol = Solution()
N = 5
sol.pattern14(N)
```

##  Logic

For `N = 5`, the number of letters printed in each row is:

```text
1 → A
2 → A B
3 → A B C
4 → A B C D
5 → A B C D E
```

Notice that every row **restarts from `A`** rather than continuing from the previous row.

## 📊 Complexity

| Metric              | Complexity |
| ------------------- | ---------- |
| **Time Complexity** | **O(N²)**  |
| **Auxiliary Space** | **O(1)**   |

The total number of characters printed is:

```text
1 + 2 + 3 + ... + N
```

which results in **O(N²)** time.

Only a few variables are used, so the auxiliary space is **O(1)**.

## 🧩 Concepts Practiced

* Nested `for` loops
* Character generation
* ASCII values
* `chr()` function
* Pattern printing
* Loop control

## 📁 Project Structure

```text
📦 Increasing-Letter-Triangle
├── 📄 Increasing Letter Triangle Pattern.py
├── 📘 README.md
└── 📜 LICENSE
```

## 🎯 Example

### Input

```text
N = 4
```

### Output

```text
A
A B
A B C
A B C D
```

## 💡 Key Concept

The expression:

```python
chr(65 + j)
```

is responsible for converting numbers into uppercase letters.

```text
65 → A
66 → B
67 → C
68 → D
...
```
