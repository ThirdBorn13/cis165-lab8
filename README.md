# cis165-lab8
## Program Plan

- Create a named constant called `PI` with a value of 3.14159.
- Create an integer variable called `choice` to store the user's menu selection.
- Use `double` variables to store the radius, length, width, base, height and calculated area.
- Display a menu containing the three geometry calculations and an option to quit.
- Ask the user to enter a choice between 1 and 4.
- Use a `switch` statement to determine which calculation should be performed.
- Ask the user for the dimensions required for their selected shape.
- Check whether any of the dimensions are negative before calculating the area.
- Calculate the area using the appropriate formula and store the result in `area`.
- Display the calculated area using a clear label and five decimal places.
- End the program without calculating an area if the user selects option 4.
- Display an error message if the user enters an invalid menu choice.
- Test all menu options, negative dimensions, zero and decimal values.

## Formulas Used

### Circle

Area = PI × radius × radius

The value of PI is stored as a named constant of 3.14159.

### Rectangle

Area = length × width

### Triangle

Area = base × height × 0.5

## Expected Calculations

### Test 1: Area of a Circle

Choice = 1

Radius = 2

Area = 3.14159 × 2 × 2

Area = 12.56636

Expected result: 12.56636

### Test 2: Area of a Rectangle

Choice = 2

Length = 3

Width = 4.5

Area = 3 × 4.5

Area = 13.5

Expected result: 13.50000

### Test 3: Area of a Triangle

Choice = 3

Base = 5

Height = 3

Area = 5 × 3 × 0.5

Area = 7.5

Expected result: 7.50000

### Test 4: Quit

Choice = 4

Expected result: The program displays an exit message and ends without requesting dimensions or calculating an area.

### Tests 5 and 6: Invalid Menu Choices

Choices = 0 and 5, entered in separate runs.

Expected result: An invalid menu choice error is displayed.

### Tests 7–11: Negative Dimensions

Each dimension is tested separately using a value of -1. Any other required dimension is given a positive value.

Expected result: An error message is displayed and the area calculation is not performed.

### Test 12: Zero Radius

Choice = 1

Radius = 0

Area = 3.14159 × 0 × 0

Area = 0

Expected result: 0.00000

### Test 13: Additional Valid Calculation

Choice = 3

Base = 2.5

Height = 4.2

Area = 2.5 × 4.2 × 0.5

Area = 5.25

Expected result: 5.25000

This additional test checks whether the program correctly handles decimal dimensions and performs floating-point calculations without losing the decimal portion of the result.

## Testing Results

The program uses `fixed` and `setprecision(5)` to display all calculated areas to five decimal places.

| Program/test | Inputs | Expected result | Actual result (AI-assisted testing) | Match or correction |
|---|---|---|---|---|
| Circle | 1, 2 | Area: 12.56636 | Area of the circle: 12.56636 | Match |
| Rectangle | 2, 3, 4.5 | Area: 13.50000 | Area of the rectangle: 13.50000 | Match |
| Triangle | 3, 5, 3 | Area: 7.50000 | Area of the triangle: 7.50000 | Match |
| Quit | 4 | Exit without calculation | Exiting Geometry Calculator. | Match |
| Invalid choice 0 | 0 | Invalid choice error | Error: invalid menu choice. | Match |
| Invalid choice 5 | 5 | Invalid choice error | Error: invalid menu choice. | Match |
| Negative radius | 1, -1 | Negative radius error | Error: radius cannot be negative. | Match |
| Negative length | 2, -1, 2 | Negative dimension error | Error: dimensions cannot be negative. | Match |
| Negative width | 2, 2, -1 | Negative dimension error | Error: dimensions cannot be negative. | Match |
| Negative base | 3, -1, 2 | Negative dimension error | Error: dimensions cannot be negative. | Match |
| Negative height | 3, 2, -1 | Negative dimension error | Error: dimensions cannot be negative. | Match |
| Zero radius | 1, 0 | Area: 0.00000 | Area of the circle: 0.00000 | Match |
| Additional decimal test | 3, 2.5, 4.2 | Area: 5.25000 | Area of the triangle: 5.25000 | Match |

## Final Testing

During AI-assisted testing, the program was compiled using C++17 with the `-Wall` and `-Wextra` compiler options. All 13 tests matched the expected results, and no compiler warnings were produced.

No temporary changes to the source code were required because all test values were entered by the user when running the program. The final source file was recompiled, and the assigned circle calculation was repeated successfully.


## Code Explanations

### 1. How does your selection logic send each choice to the right calculation?

The program uses a `switch` statement to compare the user's choice with the available menu options. Each `case` contains the instructions for a particular calculation. Choice 1 calculates the area of a circle, choice 2 calculates the area of a rectangle and choice 3 calculates the area of a triangle.

Choice 4 ends the program, while the `default` case displays an error message for any invalid menu choice. The `break` statements prevent the program from continuing into the next case after completing the selected calculation.

### 2. Why is radius * radius correct while radius ^ 2 is not?

Multiplying the radius by itself squares the radius, which is required when calculating the area of a circle. In C++, the `^` operator represents the bitwise XOR operator rather than exponentiation. Therefore, `radius * radius` is the correct way to square the radius in this program.

### 3. Why does the triangle calculation use 0.5 rather than integer division 1 / 2?

In C++, dividing two integers produces an integer result. Therefore, `1 / 2` would produce 0 instead of 0.5. This could cause the calculated area to incorrectly equal zero. Using 0.5 ensures that the calculation uses a floating-point value and produces the correct area.

### 4. Where do you check negative dimensions, and how do you handle zero and choice 4?

Each shape has an `if` statement that checks its dimensions before calculating the area. If any dimension is less than zero, the program displays an error message and ends.

Zero is allowed because the conditions only check for values less than zero rather than values less than or equal to zero. A dimension of zero therefore produces an area of zero.

Choice 4 has its own case in the `switch` statement. It displays an exit message and ends the program without requesting any dimensions or calculating an area.

## Compilation and Execution Instructions

Compile the program using:

`g++ -std=c++17 -Wall -Wextra geometry.cpp -o geometry`

Run the program using:

`./geometry`

The Geometry Calculator menu will be displayed. Enter a number between 1 and 4 and provide the required dimensions when prompted.

The program processes one menu choice per run. To perform another calculation, run the program again.


## Program Assumptions

The program assumes that the user enters numerical values. Negative dimensions are rejected, but zero is accepted. The program processes one menu selection per run and does not use loops, additional functions or nonnumeric input recovery, as these are not required by the assignment.
