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


## Assertions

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


## Command-line Interface
The command-line interface allows you to interact with an application or program through your operating system command line, terminal, or console by beginning your code with a text command. When you want to run tests in Python, you can use the unittest module from the command line to run tests from modules, classes, or even individual test methods. This also allows you to run multiple files at one time. 

To call an entire module: `python -m unittest test_module1 test_module2 `

To call a test class: `python -m unittest test_module.TestClass`

To call a test method: `python -m unittest test_module.TestClass.test_method`

Test modules can also be called using a file path, as written below:
`python -m unittest tests/test_something.py`

[source: https://docs.python.org/3/library/unittest.html]
In each instance, the structure of the command remained the same, with the test class and test method being added to the original module that was called. 

You can also use the command line for test discovery, for running all of the tests in a single project, or even for just a subset of tests. 


## Unit Test Design Patterns
One pattern that you can use for unit tests is made up of three phases: arrange, act, and assert. Arrange represents the preparation of the environment for testing; act represents the action, or the objective of the test, performed; and assert represents whether the results checked are expected or not. 

Imagine building a system for a library. The objective is to test whether a new book can be added to the library's collection and then to check if the book is in the collection. Using the above structure of arrange, act, and assert, consider the following example code:

- What’s given (arrange): A library with a collection of books

- When to test (act): A new book is added to the collection

- Then check (assert): The new book should be present in the library's collection
[View Library.py](https://github.com/AveragePotat/Python-Basics/blob/29263c3dc9122f6653f0cf5fb2868db3315e0353/Library.py)

Tests can be grouped together according to the features they test. In **unittest**, this functionality is known as a test suite, and it allows developers to organize how and in which order their tests are run. 


In each respective phase, an instance of the library class was created. The title of the book was defined as “Python Design Patterns,” a new book was added to the library using the **add_book** method, and a check was run to see if the new book was successfully added to the library’s collection using the **has_book** method.  


## Test Suites
Testing can be time-intensive, but there are ways that you can optimize the testing process. The following methods and modules allow you to define instructions that execute before and after each test method:

- **setUp()** can be called automatically with every test that’s run to set up code. 

**tearDown()** helps clean up after the test has been run. 

If setUp()raises an exception during the test, the unittest framework considers this to be an error and the test method is not executed. If **setUp()** is successful, **tearDown()** runs even if the test method fails. You can add these methods to your unit tests, which you can then include in a test suite. Test suites are collections of tests that should be executed together—so all of the topics covered in this reading can be included within a test suite. 

Consider the following code example to see how each of these unit testing components is used together and run within a test suite:
[View SetUp_and_TearDown.py](https://github.com/AveragePotat/Python-Basics/blob/29263c3dc9122f6653f0cf5fb2868db3315e0353/SetUp_and_TearDown.py)

In the example, a global counter is initialized in **setUpModule**. The counter is incremented in the **setUp** method before each test starts. After each test is completed, the **tearDown** method checks the test result and appends it to the temporary file. During module teardown in **tearDownModule**, the temporary file is copied to another directory and the original file is deleted.  

# pytest

Pytest is a powerful Python testing tool that assists programmers in writing more effective and stable programs. It helps to simplify the process of writing, organizing and executing tests. It can be used to write a variety of tests including: integration, end-to-end, and functional tests. It supports automatic test discovery and generates informative test reports. 

Pytests are written with functions that use the operation, assert(). An assert is a commonly used debugging tool in Python that allows programmers to include sanity checks in their code. They ensure certain conditions or assumptions hold true during runtime. If the condition provided to assert() turns out to be false, it indicates a bug in the code, an exception is raised, and halts the program’s execution. Typically, code provides an assert condition followed by an optional message. 


# Key takeaways
The real strength of unit testing is when you combine it with exceptions. Because exceptions are objects, the object-oriented nature of the unittest framework makes them synergize well together. Assertions help to document expected behavior, create more specific test codes, and help to safeguard against future changes. Unit testing is also a way to optimize a process within the software development lifecycle—through automated testing. Remember, writing code is important, but writing strong tests is even more so!


For more information on unittest and unit testing, visit 
https://docs.python.org/3/library/unittest.html
 
