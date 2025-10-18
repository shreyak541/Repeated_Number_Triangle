# Numbers Repeated per Row (e.g., row i has only i)

This Python script prints a **right-angled triangle** of numbers where each row `i` contains the number `i`, repeated `i` times.

---

## What Is a Repeated Number Triangle?

In this pattern, the number of elements in each row equals the row number, and all values in that row are the same.  
It creates a simple numeric triangle often used in basic pattern-printing exercises.

**Example for n = 5:**
```
1
2 2
3 3 3
4 4 4 4
5 5 5 5 5
```


---

## How It Works

1. Prompts the user to enter the number of rows (`n`).  
2. Uses a loop from `1` to `n`.  
3. In each iteration, prints the number `i` repeated `i` times using string multiplication.

**Core Logic:**
```python
for i in range(1, n + 1):
    print((str(i) + " ") * i)
```

---

## How to Run

Save the file as `repeated_number_triangle.py` and execute:

```bash
python repeated_number_triangle.py
```