# Alphadoku-Solver
Solves Alphadoku: aSudoku-style puzzle that uses a 25x25 grid and the 25 letters of the English alphabet (A to Y) instead of numbers. (Much more complicated than sudoku)
This is a DLV implimentation, a form of answer set programming

# Rules
Rules of 25x25 Alphadoku:
The grid is 25 rows x 25 columns, divided into 25 regions (usually 5x5 blocks).
You must fill in the grid so that:
Each row contains every letter from A to Y exactly once.
Each column contains every letter from A to Y exactly once.
Each 5x5 box contains every letter from A to Y exactly once.

# How it works
The solver takes in a starting puzzle entered by the user, and uses constraints to only return valid solutions

# How to run
Install DLV. The edb currently is filled out as an example of a starting puzzle, empty it and enter in your puzzle in the same format. Run all three files together and the solver will return correct coordinates of all letters
