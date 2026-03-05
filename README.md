🧩 Sudoku Solver using Backtracking Algorithm

This project is developed as part of Prodigy Infotech Internship – Task 04.

It is a Python-based Sudoku Solver that uses the Backtracking Algorithm to solve a 9×9 Sudoku puzzle efficiently.

📌 Project Description

The Sudoku Solver is a console-based Python application that:

Solves a 9×9 Sudoku puzzle

Uses the Backtracking Algorithm

Allows users to:

Load a predefined example puzzle

Enter a custom puzzle manually

Displays both unsolved and solved Sudoku grids

The algorithm recursively tries numbers from 1 to 9 and checks if placing a number follows Sudoku rules.

🧠 Algorithm Used – Backtracking

Backtracking is a recursive problem-solving technique that:

Finds an empty cell.

Tries numbers from 1 to 9.

Checks if the number is valid:

Not repeated in the row

Not repeated in the column

Not repeated in the 3×3 subgrid

If valid, place the number.

If it leads to a dead end, backtrack and try another number.

🛠️ Technologies Used

Python 3

Standard Python libraries

