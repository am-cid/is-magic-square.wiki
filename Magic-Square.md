# Magic_Square
This class allows you to read and process magic squares from a text file, check if they are valid magic squares, and print them with color-coded elements.

## Process
1. take `Path` input and validate if file exists
2. read file and put all lines into `list[list[int]]` where `list[int]` is each line and `int` is each value in a line
3. compute sums of each row, column and diagonal
    - put into `dict[str:int]` where `str` is the identifier of where the sum belongs to (`row_1, diagonal_2, column_3`) and `int` is the corresponding sum
4. based on computed sums, check if magic square input is a valid magic square (*all sums are equal*)
5. define text color for each value in `list[list[int]]` based on whether it is part of a valid row/column/diagonal or an invalid row/column/diagonal
    - for more information on what each text color means, see [Methods](https://github.com/am-cid/is-magic-square/wiki/Magic-Square#methods)

## Attributes
- **is_magic_square** -> *bool*
    - True if the magic square is valid, False otherwise.
- **row_count** -> *int*:
    - The number of rows in the magic square.
- **column_count** -> *int*:
    - The number of columns in the magic square.
- **diagonal_count** -> *int=2*:
    - The number of diagonals (always 2) in the magic square.
- **total_counts** -> *int*:
    - The total count of rows, columns, and main 2 diagonals in the magic square.
- **row_sums** -> *list[int]*:
    - The sums for each row from top to bottom.
- **column_sums** -> *list[int]*:
    - The sums for each column from left to right.
- **diagonal_sums** -> *list[int]*:
    - The sums for both diagonals.
- **sums** -> *list[int]*:
    - All the sums for each row, column, and diagonal in a list.

## Methods
- **print_magic_square()**: Prints the magic square with color-coded elements and sums.
    - **white** = value is part of a **valid** row/column/diagonal
    - **blue** = value is part of **1 invalid** column, row, or diagonal
    - **yellow** = value is part of any combination of **2 invalid** column, row, or diagonal
    - **red** = value is part of all **3 invalid** column, row, and diagonal
    - these can help the user determine which value/s can be changed for the magic square to be valid
    - assigning colors to a value is handled by the private function `Magic_Square._define_text_color()`

**Definition of Terms**
- ***valid*** *(for row/columns/diagonals)*
    - sum of row/column/diagonal **is equal** to the sum of the majority
- ***invalid*** *(for row/columns/diagonals)*
    - sum of row/column/diagonal **is not equal** to the sum of the majority
- ***sum of the majority***
    - the **most occuring sum** among all sums of rows, columns, diagonals
    - must be over 50% of the total number of sums for it to be considered **sum of the majority**
    - if below 50%, the user will be notified by a **log message** and will just take the **most occuring sum** regardless of percentage

## Notes
- This class uses ANSI escape codes to add color to elements based on their properties within the magic square.

