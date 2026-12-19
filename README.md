# Student Report Card

A beginner-friendly Python project that stores students' names and marks, checks that marks are valid, and displays each student's grade.

## Features

- Uses a `Student` class to represent each student.
- Uses a constructor (`__init__`) to set the student's name and marks.
- Calculates a result from the student's marks.
- Rejects marks outside the valid range of 0 to 100.
- Stores several students in a list and displays their results.

## Grade rules

| Marks | Grade / result |
| --- | --- |
| 90–100 | A |
| 75–89 | B |
| 50–74 | C |
| Below 50 | Needs improvement |

## Requirements

- Python 3
- No extra packages are required.

## Run the project

1. Save the Python code in a file named `main.py`.
2. Open Command Prompt or a terminal in the folder containing the file.
3. Run:

   ```bash
   python main.py
   ```

   On some Windows computers, use `py main.py` instead.

## Example output

```text
Student: Anu
Marks: 86
Grade: B

Student: Ravi
Marks: 42
Result: Needs improvement
```

Your exact output depends on the students and marks entered in `main.py`.

## Concepts practiced

Classes, objects, constructors, instance attributes (`self`), methods, conditionals, lists, and exception handling.
