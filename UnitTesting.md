# Unit Testing

Unit testing is the basis for TDD (Test Driven Development) where a developer designs tests before creating the actual program. Unit tests aim to validate a singular aspect of a program, and tipically you would end up with many of them; usually you will have more lines of tests than the actual program.

An important rule in unit testing is for each test to test **a single feature** of the program, not more.

Unit testing is not exhaustive. You should also consider integration testing and system testing. Also unit testing can be incorporated into regression testing and be the basics for continuous integration.

See [this page](https://cs.lmu.edu/~ray/notes/unittesting/) for advice on doing unit testing.

For Java we use [JUnit](https://junit.org/junit5/). See [this page](http://users.csc.calpoly.edu/~jdalbey/205/Resources/JUnit_Style.html) for pointers on using JUnit.

## Concepts

defensive programming

testing, test driven development

unit testing, advantages and disadvantages

## Tasks

### Unit Test Example

Enter the `09-unit-testing/array/` subfolder in the [repository](https://github.com/razvand/secure-programming-java.git). Check the source code file `ArrayShiftTest.java`.

Based on [OOP Lab 5 from inf.ed.ac.uk](http://www.inf.ed.ac.uk/teaching/courses/inf1/op/Labs/2008/doc/lab5_with_solutions.html).

Download the JUnit jar file from [here](https://search.maven.org/search?q=g:junit%20AND%20a:junit). Compile the source code file using:

    javac -cp .:junit-4.13-beta-3.jar ArrayShiftTest.java

We need properly fill the `ArrayTest.java` source code file that defines the class under test properly; we use TDD so we first define the interface and the tests and then we implement. Fill the `TODO` in `ArrayTest.java`. After properly creating the `ArrayTest` class recompile using the above command.

To test it run:

    java -cp .:junit-4.13-beta-3.jar junit.textui.TestRunner ArrayShiftTest

Add an `assertEquals()` call to the `testShiftOne()` method that simply checks the output length.

### Update Test Example

Move the call to `as.shiftOne(inArray)` in the `setUp()` function. Now create test methods with the following names:

  * `testShiftFirst()`
  * `testShiftLength()`
  * `testShiftElements()`

### Even More

Enter the `09-unit-testing/array-mult/` subfolder in the [repository](https://github.com/razvand/secure-programming-java.git). Check the source code files.

Fill the `TODO` items in `ArrayMultTest.java`. Then use them to test the program.

### Unit Test Exercise

Do the exercise [here](http://home.htw-berlin.de/~kleinen/classes/ws2013/info1/labs/exercise-09/).
