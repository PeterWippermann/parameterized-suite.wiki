This repository also contains [a set of test cases](https://github.com/PeterWippermann/parameterized-suite/tree/master/src/test/java/com/github/peterwippermann/junit4/parameterizedsuite) to help you understand how to apply `ParameterizedSuite`.

# Two test cases and Q&A objects as parameters
The parameter that shall be shared between the tests is [QuestionAndAnswer](https://github.com/PeterWippermann/parameterized-suite/blob/master/src/test/java/com/github/peterwippermann/junit4/parameterizedsuite/QuestionAndAnswer.java). It contains a question and the respective answer. For simplification three Q&As have been predefined as constants.

Now we've got two test classes. Both are `Parameterized` and expect a Q&A object:  
1. [QuestionReaderTest](https://github.com/PeterWippermann/parameterized-suite/blob/master/src/test/java/com/github/peterwippermann/junit4/parameterizedsuite/QuestionReaderTest.java) "reads" the question of that Q&A object by printing it to `System.out`.  
2. [AnswerReaderTest](https://github.com/PeterWippermann/parameterized-suite/blob/master/src/test/java/com/github/peterwippermann/junit4/parameterizedsuite/AnswerReaderTest.java) prints the answer to `System.out`.

Notice that these tests can also be run stand-alone, because if the `ParameterContext` is empty they produce a set of parameters by themselves containing two Q&As:
```java
@RunWith(Parameterized.class)
public class AnswerReaderTest {
    
    @Parameters(name = "Answer for: {0}")
    public static Iterable<Object[]> params() {
        if (ParameterContext.isParameterSet()) {
            return Collections.singletonList(ParameterContext.getParameter(Object[].class));
        }
        return Arrays.asList(new Object[][] {{QuestionAndAnswer.COLOUR_OF_GRASS}, {QuestionAndAnswer.NUMBER_OF_CONTINENTS}});
}
```

# Goal of the test suite
Now we want to instantiate our set of parameters only once and reuse these objects in both test cases. The execution order of the test cases is also important. We want to start with the first question followed by the first answer. Than continue with the second and third Q&A.

# Shortcomings of JUnit's standard Suite
[ExampleNormalSuite](https://github.com/PeterWippermann/parameterized-suite/blob/master/src/test/java/com/github/peterwippermann/junit4/parameterizedsuite/ExampleNormalSuite.java) 
```java
@RunWith(Suite.class)
@SuiteClasses({QuestionReaderTest.class, AnswerReaderTest.class})
public class ExampleNormalSuite {
}
```
This example demonstrates that with an "non-parameterized" `Suite` all combinations of test cases and parameters can be run as well, but  
* the parameter objects are created in every test class and not only once
* the execution order is "all parameters by test case", not "all test cases per parameter" as desired

<img src="https://raw.githubusercontent.com/wiki/PeterWippermann/parameterized-suite/img/standard_suite_exec_order.png" alt="Execution order of test classes with JUnit 4's standard Suite" style="width: 695px;"/>


