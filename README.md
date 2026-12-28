# University-Department-and-Course-Management-System-Using-Nested-Structures-in-C
This program is a **University Course Management System**. It stores details of Sreenidhi University and lets you view and search its courses through a menu.

**1. Data storage**

The code uses nested structures. `University` holds an address, contact details and departments, and each `Department` holds its courses. Each `Course` has a code, title, instructor, credits and enrollment. All the data is typed directly into a `static const` variable called `uni`, so it can't be changed while the program runs.

**2. Helper functions**

- `contains()` checks whether one piece of text appears inside another, ignoring capital and small letters.
- `sameText()` checks whether two strings match exactly, again ignoring case.
- `printCourse()` prints one course in a neat row.
- `readLine()` shows a prompt, reads what you type and removes the newline at the end.

**3. Main features**

- `showAll()` prints the university details and every course, department by department.
- `showTotals()` adds up credits and students for each department, then prints a grand total.
- `search()` finds courses by code (full match) or by instructor name (part of the name is enough). If nothing matches, it says "No course found."

**4. The menu**

`main()` repeats the menu until you enter 0:

| Choice | What it does |
|---|---|
| 1 | Show all details |
| 2 | Show totals |
| 3 | Search by course code |
| 4 | Search by instructor |
| 0 | Exit |

For example, if you choose 4 and type `ramesh`, it shows **CS101** (Programming in C) and **CS301** (Operating Systems).
