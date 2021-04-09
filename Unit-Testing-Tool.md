# Unittest

Unit Testing is the first level of software testing where the smallest testable parts of the software are tested to determine whether they are fit for use. It determines the quality of your code.

To achieve this, unit test supports some important concepts in an object-oriented way:
### Test fixture
A test fixture represents the preparation needed to perform one or more tests, and any associated cleanup actions. This may involve, for example, creating temporary or proxy databases, directories, or starting a server process.
### Test case
A test case is the individual unit of testing. It checks for a specific response to a particular set of inputs. Unittest provides a base class, TestCase, which may be used to create new test cases.
### Test suite
A test suite is a collection of test cases, test suites, or both. It is used to aggregate tests that should be executed together.
### Test runner
A test runner is a component that orchestrates the execution of tests and provides the outcome to the user. The runner may use a graphical interface, a textual interface, or return a special value to indicate the results of executing the tests.

## Assert Methods
Basic terms used in the code :
* assertEqual() – This statement is used to check if the result obtained is equal to the expected result.
* assertTrue() / assertFalse() – This statement is used to verify if a given statement is true or false.
* assertRaises() – This statement is used to raise a specific exception.

![](https://github.com/FahimaNoor/SublimeTrial/blob/master/Real_Estate_Portal/Unit%20Testing%20Tool/AssertMethod.png)
## Naming Convention
We will name our test files test_file.py. This naming convention will group together all of the test files.
Eg. circle.py, test_circle.py.

## Program:
![](https://github.com/FahimaNoor/SublimeTrial/blob/master/Real_Estate_Portal/Unit%20Testing%20Tool/Program.png)


## Run the program: 
![](https://github.com/FahimaNoor/SublimeTrial/blob/master/Real_Estate_Portal/Unit%20Testing%20Tool/Run%20Program.png)


## How to write the Unit test:
![](https://github.com/FahimaNoor/SublimeTrial/blob/master/Real_Estate_Portal/Unit%20Testing%20Tool/Unittest%20File.png)

## Run the Unit test:
![](https://github.com/FahimaNoor/SublimeTrial/blob/master/Real_Estate_Portal/Unit%20Testing%20Tool/Run%20Unittest%20File.png)

## Test File Result
![](https://github.com/FahimaNoor/SublimeTrial/blob/master/Real_Estate_Portal/Unit%20Testing%20Tool/Unittest%20Result.png)
## Useful links

[Watch How to Perform Unit Testing](https://www.youtube.com/watch?v=1Lfv5tUGsn8&t=8s)

[Assert Method List](https://docs.python.org/3/library/unittest.html#assert-methods)

[Detailed Information about the Unit Test in Python](https://www.datacamp.com/community/tutorials/unit-testing-python)

[More Examples](https://docs.python-guide.org/writing/tests/)

