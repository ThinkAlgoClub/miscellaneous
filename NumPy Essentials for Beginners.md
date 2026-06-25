# NumPy Essentials

---

## 1. What is NumPy and Why Should You Care?

**NumPy** (Numerical Python) is a library that lets you do math on entire lists of numbers at once.

**The Golden Rule of NumPy:** 
> *If you are writing a `for` loop to do math on a list, you are doing it wrong.*

- **Python Lists** are slow because they process one item at a time.
- **NumPy Arrays** process ALL items simultaneously (like a super-fast calculator).

---

## 2. Getting Started (The First Step)
Before you do anything else, you must import NumPy. By convention, we call it `np`.

```python
import numpy as np

# Now you are ready!
```

---

## 3. Concept 1: The "No-Loop" Rule (Arithmetic)

**The Problem:** Add 18% tax to a list of prices.
- **❌ Ugly Python (Slow):** Uses a `for` loop.
- **✅ Beautiful NumPy (Fast):** Uses `array * 1.18` (One line!).

**Code Example:**
```python
import numpy as np

# The old way (Python list)
prices_list = [10, 20, 30, 40, 50]
taxed_list = []
for item in prices_list:
    taxed_list.append(item * 1.18)
print("Loop result:", taxed_list)  # [11.8, 23.6, 35.4, 47.2, 59.0]

# ---------- vs ----------

# The NumPy way (Array)
prices_np = np.array([10, 20, 30, 40, 50])
taxed_np = prices_np * 1.18
print("NumPy result:", taxed_np)   # [11.8 23.6 35.4 47.2 59.0]

# BONUS: You can do ALL math at once
print("Add 10:", prices_np + 10)
print("Divide by 2:", prices_np / 2)
print("Square:", prices_np ** 2)
```

---

## 4. Concept 2: Instant Statistics & Filters

### A) Statistics in One Word
You don't need to calculate sums or averages manually. NumPy has built-in functions.

```python
scores = np.array([45, 67, 89, 78, 95, 55])

print("Total:", np.sum(scores))      # 429
print("Average:", np.mean(scores))   # 71.5
print("Highest:", np.max(scores))    # 95
print("Lowest:", np.min(scores))     # 45
print("Std Dev:", np.std(scores))    # How spread out the numbers are
```

### B) Filtering (The Game Changer)
Instead of writing an `if` statement inside a loop, just ask NumPy to find things for you. **Read it like English.**

```python
ages = np.array([12, 19, 22, 17, 30, 15])

# Find adults (age >= 18)
adults = ages[ages >= 18]
print("Adults:", adults)  # [19 22 30]

# Find people between 18 and 25
middle = ages[(ages >= 18) & (ages <= 25)]
print("Between 18-25:", middle)  # [19 22]
```

---

## 5. Concept 3: 2D Tables & The "Axis" Trick

When you have a table (rows and columns), you must tell NumPy **which direction** to look.

**The Rule to Memorize:**
- **`axis=0`** → Look **VERTICALLY** (Top to Bottom). (Think: "0" looks like a pole going down).
- **`axis=1`** → Look **HORIZONTALLY** (Left to Right). (Think: "1" looks like a shelf going across).

**Example: Student Marks Table**

```python
import numpy as np

# 3 Students, 4 Subjects
marks = np.array([
    [80, 90, 75, 85],  # Student 1
    [70, 85, 90, 80],  # Student 2
    [95, 88, 92, 78]   # Student 3
])

# axis=1 -> Horizontal (Average of EACH student's marks)
student_avg = np.mean(marks, axis=1)
print("Avg per student:", student_avg)  # [82.5  81.25 88.25]

# axis=0 -> Vertical (Average of EACH subject across all students)
subject_avg = np.mean(marks, axis=0)
print("Avg per subject:", subject_avg)  # [81.66 87.66 85.66 81.0]

# No axis -> Total of ALL numbers
grand_total = np.sum(marks)
print("Grand total:", grand_total)  # 1033
```

---

## 6. Concept 4: Generating Fake Data & Broadcasting

### A) Creating Random Data Instantly
Need to test your code but don't have data? NumPy creates it for you in 1 second.

```python
# 10 random integers between 0 and 100
test_scores = np.random.randint(0, 100, size=10)
print("Random scores:", test_scores)

# 5 evenly spaced numbers between 1 and 10 (great for graphs)
x_axis = np.linspace(1, 10, 5)
print("Evenly spaced:", x_axis)  # [1.  , 3.25, 5.5 , 7.75, 10. ]
```

### B) Broadcasting (Updating Specific Columns)
What if you want to add 10 bonus points to only the first subject (Column 0) for ALL students?

```python
marks = np.array([
    [80, 90, 75, 85],
    [70, 85, 90, 80],
    [95, 88, 92, 78]
])

# The colon ':' means "ALL rows". '0' means "Column 0".
marks[:, 0] = marks[:, 0] + 10

print("After bonus to Subject 0:")
print(marks)
# Row 0 becomes [90, 90, 75, 85]
```

---

## 7. Capstone Project: The Store Manager

**Scenario:** You manage a small store with 3 products sold over 4 weeks. Analyze the sales data.

**Step-by-Step Solution (Try it yourself first!):**

```python
import numpy as np

# 1. Create data (3 products, 4 weeks)
sales = np.array([
    [120, 150, 130, 140],  # Product A
    [200, 190, 210, 220],  # Product B
    [50,  60,  55,  65]    # Product C
])

# 2. Total sales per product (Look horizontally)
total_per_product = np.sum(sales, axis=1)
print("Total per product:", total_per_product)

# 3. Average sales per week (Look vertically down weeks)
avg_per_week = np.mean(sales, axis=0)
print("Avg sales per week:", avg_per_week)

# 4. Find the best week (Index of the max average)
best_week = np.argmax(avg_per_week)  # argmax gives the index
print(f"Best week is Week {best_week + 1} with avg ${avg_per_week[best_week]:.2f}")

# 5. Find products that sold over 180 total
high_sellers = total_per_product[total_per_product > 180]
print("Top selling products:", high_sellers)
```

---

## The "NumPy Rescue Card" (Cut this out & keep it!)

**Stop writing loops for math! Use this cheat sheet instead.**

| Your Task | ❌ Ugly Python Loop | ✅ Beautiful NumPy (One Line!) |
| :--- | :--- | :--- |
| **Add 5 to everything** | `for i in range(len(arr)): arr[i]+=5` | `arr + 5` |
| **Total Sum** | `total=0; for x in arr: total+=x` | `np.sum(arr)` |
| **Find numbers > 50** | `new=[]; for x in arr: if x>50: new.append(x)` | `arr[arr > 50]` |
| **Average of Rows** | Nested `for` loops | `np.mean(arr, axis=1)` |
| **Average of Columns** | Nested `for` loops | `np.mean(arr, axis=0)` |
| **Generate 100 random ints** | `[random.randint(0,10) for _ in range(100)]` | `np.random.randint(0,10,100)` |
| **Multiply all by 2** | `for i in range(len(arr)): arr[i] *= 2` | `arr * 2` |

---

## Quick Reference: Most Used Functions

| Function | What it does |
| :--- | :--- |
| `np.array([1,2,3])` | Converts a list into a NumPy array |
| `np.arange(0, 10, 2)` | Creates `[0, 2, 4, 6, 8]` (like Python range) |
| `np.zeros(5)` | Creates `[0., 0., 0., 0., 0.]` |
| `np.ones(3)` | Creates `[1., 1., 1.]` |
| `np.mean(arr)` | Average |
| `np.sum(arr)` | Total |
| `np.max(arr)` / `np.min(arr)` | Highest / Lowest |
| `np.argmax(arr)` | Index position of the highest value |
| `np.where(arr > 5)` | Finds indices where condition is True |
| `np.random.randint(0,10,5)` | 5 random ints between 0-9 |

---

## Practice Questions

1.  **Temperature Converter:** Create an array of Celsius temperatures `[0, 20, 37, 100]`. Convert them to Fahrenheit using the formula `(C * 9/5) + 32` in one line.
2.  **Budget Tracker:** You have monthly expenses: `[1200, 1500, 1100, 1300]`. Find the average expense and the month with the highest expense.
3.  **Grade Filter:** You have grades `[55, 78, 92, 44, 88, 61]`. Create a new array that contains only the **passing grades** (above 60).


---

**Final Tip:** Whenever you sit down to write a Python script and think *"I need a loop for this math"*, stop. Look at this card. If the task is on this card, use NumPy. Your code will be faster, shorter, and look like a pro wrote it!
