# unittest

## Concepts
Unittest relies on the following concepts:

**Test fixture**: This refers to preparing to perform one or more tests. In addition, test fixtures also include any actions involved in testing cleanup. This could involve creating temporary or proxy databases, directories, or starting a server process.

**Test case**: This is the individual unit of testing that looks for a specific response to a set of inputs. If needed, TestCase is a base class provided by unittest and can be used to create new test cases.

**Test suite**: This is a collection of test cases, test suites, or a combination of both. It is used to compile tests that should be executed together.

**Test runner**: This runs the test and provides developers with the outcome’s data. The test runner can use different interfaces, like graphical or textual, to provide the developer with the test results. It can also provide a special value to developers to communicate the test results. 


# pytest

Pytest is a powerful Python testing tool that assists programmers in writing more effective and stable programs. It helps to simplify the process of writing, organizing and executing tests. It can be used to write a variety of tests including: integration, end-to-end, and functional tests. It supports automatic test discovery and generates informative test reports. 

Pytests are written with functions that use the operation, assert(). An assert is a commonly used debugging tool in Python that allows programmers to include sanity checks in their code. They ensure certain conditions or assumptions hold true during runtime. If the condition provided to assert() turns out to be false, it indicates a bug in the code, an exception is raised, and halts the program’s execution. Typically, code provides an assert condition followed by an optional message. 


# Unit Tests

## Test Cases
The building blocks of unit tests within the **unittest **module are test cases, which enable developers to run multiple tests at once. To write test cases, developers need to write subclasses of **TestCase** or use **FunctionTestCase**. 

To perform a specific test, the **TestCase** subclass needs to implement a test method that starts with the name **test**. This identifier is what informs the test runner about which methods represent tests.

Examine the following example for test cases: [View TestStringMethod.py](https://github.com/AveragePotat/Python-Basics/blob/1f0b1088b6a926420894e1d4c894d14f5880860a/TestStringMethods.py)

