# ENGR 102 Lab Topic 9 (optional)

## Activities
This **optional** lab consists of three activities. Please submit the following files to Gradescope.

1. [Writing Functions](#writing-functions)
2. [Double Factorial](#double-factorial)
3. [Shoelace Formula](#shoelace-formula)

## Writing Functions
Write a program named `writing_functions.py` that calculates the area of several regular polygons when given a side length. Your program should take as input from the user a value for side length and calculate the following values:
- The area of an equilateral triangle
- The area of a square
- The area of a regular pentagon
- The area of a regular hexagon
- The area of a regular dodecagon (12 sides)

Define a function for each shape that calculates the area and generates the output according to the example shown below. Use two (2) decimal places for the side length and three (3) for the area. Write a single program that outputs all calculations.

Example output (using input `1.25`):
```
Please enter the side length: 1.25
A triangle with side 1.25 has area 0.677
A square with side 1.25 has area 1.562
A pentagon with side 1.25 has area 2.688
A hexagon with side 1.25 has area 4.059
A dodecagon with side 1.25 has area 17.494
```


## Double Factorial
Write a function named `doublefactorial` in a file named `double_factorial.py` that takes in as a parameter one positive integer and returns the double factorial of that integer. Your program does NOT need to include print statements; output will be ignored. **Please remove ALL input statements for submission.**

The double factorial of a number `n`, denoted by `n!!`, is the product of all positive integers up to `n` that have the same parity (odd or even) as `n`. For example, `9!! = 9 x 7 x 5 x 3 x 1 = 945` and `6!! = 6 x 4 x 2 = 48`. The double factorial of zero is 1, by definition.

Examples:<br>
`doublefactorial(0)` will return `1`<br>
`doublefactorial(6)` will return `48`<br>
`doublefactorial(9)` will return `945`


## Shoelace Formula
The [shoelace formula](https://en.wikipedia.org/wiki/Shoelace_formula) is an algorithm to calculate the area of a simple polygon given the vertices. Its name comes from repeatedly cross-multiplying the coordinates, like threading shoelaces. You can view a nice [video explanation of the math here](https://www.youtube.com/watch?v=0KjG8Pg6LGk).

Create a program named `shoelace_formula.py` that utilizes the shoelace formula via the following steps:
1. Create a function named `getpoints` that takes in as an argument a string and returns a list of points of arbitrary length. The string passed to the function contains pairs of numbers separated by commas, with each pair separated by a space, as shown in the example output below. Have the function convert it to a list of points (the polygon's vertices). Each element in the list of points should itself be a list of one point. For the example shown below, your function should return: `[[3, 4], [5, 6], [9, 5], [12, 8], [5, 11]]`
2. Create a function named `cross` that takes in two arguments, both of which are a list of one point, and returns the cross-product. This is one step of the shoelace method. For example, if the points `[1, 2]` and `[3, 4]` are passed to the function, in that order, it will return `-2`. Cross product: `(1 * 4) - (2 * 3) = -2`
3. Create a function named `shoelace` that takes in as an argument a list of points and returns the area of the polygon calculated via the shoelace formula. The list of points passed to the function is the same list returned by your `getpoints` function. Your shoelace function should call your cross function.
4. Create a function named `main` that does not take in any arguments nor return any values. This function should take as input from the user a string of pairs of numbers separated by commas and spaces, for example `3,4 5,6 9,5 12,8 5,11`, and print the area of the polygon. Your `main` function should call your `getpoints` and `shoelace` functions. Format your output as shown in the example below.
5. Finally, in your main code type the following:
```python
if __name__ == '__main__':
    main()
```

You should **NOT** include any other executable lines in your main code.

Example output (using input `3,4 5,6 9,5 12,8 5,11`):
```
Please enter the vertices: 3,4 5,6 9,5 12,8 5,11
The area of the polygon is 30.0
```


Revised Summer 2026 SNR
