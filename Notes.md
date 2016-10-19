# Notes

The purpose of this simple application is to calculate the factorial of `n` where `n` is any given number. This is a simple task to complete and below I have described my approach and reasoning for that.

The beginning part of [Program.cs](https://github.com/michaelbarnes/FactorialCalculator/blob/master/src/FactorialCalculator/Program.cs) checks if command line arguments have been enters, reason being that there are two ways to specify the values to be calculated

* Command line arguments

If the user specifies command line arguments then the application will loop them and do the calculation for each of those and exit. Starting line 18 

* Standard Input

This allows the user to enter as many arguments as required. Starting line 48


Note the while loop on line 56 of Program.cs. This condition will always be true and the loop will continue, however if the user enters `exit` the loop will break, causing the process to exit. This is the mechanism used to stop the application from running, whereas in the first method the arguments are calculated as provided by the command line arguments.

Next we will cover the [Factorial](https://github.com/michaelbarnes/FactorialCalculator/blob/master/src/FactorialCalculator/Factorial.cs) class

Here you find two methods

## ValidateInput

This method is used to check if the input specified(regardless of source) is a valid number which we can used to calculate the factorial, before the calculation is executed because we dont want to pass invalid input in to the Calculate method. I used the try parse method to achieve this. If the try parse fails I throw a custom exception called InvalidInputException. This method is responsible for validation and can throw this error, so the calling methods will have to handle this in the event that the input is invalid. 

You will notice I used the `BigInteger` type, which can be found in the `System.Numerics` namespace.
The reasoning for this is that `BigInteger` can handle arbitrary large numbers and we know the result from calculating the factorial may give such a large result. 

## Calculate

This method handles the calculation. Note this is a recursive method because the problem we are trying to solve lends itself to the divide and conquer principle. We divide the original problem into smaller, more easily solvable instances of itself, solving (the smaller instance) and reassemble them into the final solution.

Some rules:

1.) The factorial of 0 will always be 1. Line 20

2.) We cannot calculate the factorial of a negative number. Line 23

Here again I have created a custom exception `FactorialException`, which the calling application will have to handle.

## Unit Tests

I have created and run some [unit tests](https://github.com/michaelbarnes/FactorialCalculator/blob/master/src/FactorialCalculator.UnitTests/FactorialTest.cs) on the methods mentioned above as they are the most important.

Cases:

1. Calculate the factorial with valid input

2. Try and catch the FactorialException with a negative number

3. Validate a number successfully

4. Try and catch the InvalidInputException by providing invalid input

5. Calculate the factorial of zero 

 






 