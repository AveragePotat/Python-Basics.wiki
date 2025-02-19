# unittest

## Concepts
Unittest relies on the following concepts:

**Test fixture**: This refers to preparing to perform one or more tests. In addition, test fixtures also include any actions involved in testing cleanup. This could involve creating temporary or proxy databases, directories, or starting a server process.

**Test case**: This is the individual unit of testing that looks for a specific response to a set of inputs. If needed, TestCase is a base class provided by unittest and can be used to create new test cases.

**Test suite**: This is a collection of test cases, test suites, or a combination of both. It is used to compile tests that should be executed together.

**Test runner**: This runs the test and provides developers with the outcome’s data. The test runner can use different interfaces, like graphical or textual, to provide the developer with the test results. It can also provide a special value to developers to communicate the test results. 

## Test Cases
The building blocks of unit tests within the **unittest **module are test cases, which enable developers to run multiple tests at once. To write test cases, developers need to write subclasses of **TestCase** or use **FunctionTestCase**. 

To perform a specific test, the **TestCase** subclass needs to implement a test method that starts with the name **test**. This identifier is what informs the test runner about which methods represent tests.

Examine the following example for test cases: [View TestStringMethod.py](https://github.com/AveragePotat/Python-Basics/blob/1f0b1088b6a926420894e1d4c894d14f5880860a/TestStringMethods.py)


# pytest

Pytest is a powerful Python testing tool that assists programmers in writing more effective and stable programs. It helps to simplify the process of writing, organizing and executing tests. It can be used to write a variety of tests including: integration, end-to-end, and functional tests. It supports automatic test discovery and generates informative test reports. 

Pytests are written with functions that use the operation, assert(). An assert is a commonly used debugging tool in Python that allows programmers to include sanity checks in their code. They ensure certain conditions or assumptions hold true during runtime. If the condition provided to assert() turns out to be false, it indicates a bug in the code, an exception is raised, and halts the program’s execution. Typically, code provides an assert condition followed by an optional message. 

# Assertions

The **TestCase** class also employs its own **assert** methods that work similarly to the assert statement: if a test fails, an exception is raised with an explanatory message, and **unittest** identifies the test case as a failure. In the above example, there are several assertions used:

- An **assertEqual()** to check for an expected result

- An **assertTrue()** and an **assertFalse()** to verify a condition

- An **assertRaises()** to verify that a specific exception gets raised

Each of these assert methods is used in place of the standard assert statement so the test runner can gather all the test results and generate a report.


Below is a list of commonly used assert methods in the TestCase class. For more information on each method, select the embedded link in the list provided.    

- The [assertEqual(a, b)](https://docs.python.org/3/library/unittest.html#unittest.TestCase.assertEqual)
 method checks that a == b

- The [assertNotEqual(a, b)](https://docs.python.org/3/library/unittest.html#unittest.TestCase.assertNotEqual)
 method checks that a != b

- The [assertTrue(x)](https://docs.python.org/3/library/unittest.html#unittest.TestCase.assertTrue)
 method checks that bool(x) is True

- The [assertFalse(x)](https://docs.python.org/3/library/unittest.html#unittest.TestCase.assertFalse)
 method checks that bool(x) is False

- The 
[assertIs(a, b)](https://docs.python.org/3/library/unittest.html#unittest.TestCase.assertIs)
 method checks that a is b

- The [assertIsNot(a, b)](https://docs.python.org/3/library/unittest.html#unittest.TestCase.assertIsNot)
 method checks that a is not b

- The 
[assertIsNone(x)](https://docs.python.org/3/library/unittest.html#unittest.TestCase.assertIsNone)
 method checks that x is None

- The [assertIsNotNone(x)](https://docs.python.org/3/library/unittest.html#unittest.TestCase.assertIsNotNone)
 method checks that x is not None

- The [assertIn(a, b)](https://docs.python.org/3/library/unittest.html#unittest.TestCase.assertIn)
 method checks that a in b

- The 
[assertNotIn(a, b)](https://docs.python.org/3/library/unittest.html#unittest.TestCase.assertNotIn)
 method checks that a not in b

- The [assertIsInstance(a, b)](https://docs.python.org/3/library/unittest.html#unittest.TestCase.assertIsInstance)
 method checks that isinstance(a, b)

- The 
[assertNotIsInstance(a, b)](https://docs.python.org/3/library/unittest.html#unittest.TestCase.assertNotIsInstance)
 method checks that not isinstance(a,  

You can also use assert methods to generate exceptions, warnings, and log messages. For example, another important assert method in unit testing is **assertRaises**. It allows you to test whether exceptions are raised when they should be, ensuring that your program can handle errors. **assertRaises** also allows developers to check which specific exception type is raised, ensuring that the correct error handling is in place.