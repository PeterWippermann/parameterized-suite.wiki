This repository also contains [a set of test cases](https://github.com/PeterWippermann/parameterized-suite/tree/master/src/test/java/com/github/peterwippermann/junit4/parameterizedsuite) to help you understand how to apply `ParameterizedSuite`.

# Two test cases and Q&A objects as parameters
The parameter that shall be shared between the tests is [QuestionAndAnswer](https://github.com/PeterWippermann/parameterized-suite/blob/master/src/test/java/com/github/peterwippermann/junit4/parameterizedsuite/QuestionAndAnswer.java). It contains a question and the respective answer. For simplification three Q&As have been predefined as constants.

```java
public class QuestionAndAnswer {
    public static final QuestionAndAnswer COLOUR_OF_GRASS = new QuestionAndAnswer("What's the colour of grass?", "It's green!");
    public static final QuestionAndAnswer NUMBER_OF_CONTINENTS =
            new QuestionAndAnswer("How many continents are there on Earth?", "That depends. Something between four and seven!");
    public static final QuestionAndAnswer THE_KING = new QuestionAndAnswer("Who's left the building?", "That's Elvis, of course!");

    private String question;
    private String answer;
```

Now we've got two test classes. Both are `Parameterized` and expect a Q&A object:  
1. [QuestionReaderTest](https://github.com/PeterWippermann/parameterized-suite/blob/master/src/test/java/com/github/peterwippermann/junit4/parameterizedsuite/QuestionReaderTest.java) "reads" the question portion of that Q&A object by printing it to `System.out`.  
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
1. We want to instantiate our set of parameters only once and reuse these objects in both test cases.  
1. The execution order of the test cases is important: We want to start with the first question followed by the first answer. Than continue with the second and third Q&A.

# Shortcomings of JUnit's standard Suite
Take a look at [ExampleNormalSuite](https://github.com/PeterWippermann/parameterized-suite/blob/master/src/test/java/com/github/peterwippermann/junit4/parameterizedsuite/ExampleNormalSuite.java). 
```java
@RunWith(Suite.class)
@SuiteClasses({QuestionReaderTest.class, AnswerReaderTest.class})
public class ExampleNormalSuite {
}
```
This example demonstrates how a "non-parameterized" `Suite` runs all combinations of test cases and parameters as well, but  
* the parameter objects are created in every test class and not only once at the suite level
* the execution order is "all parameters by test case", not "all test cases per parameter" as desired

<img src="https://raw.githubusercontent.com/wiki/PeterWippermann/parameterized-suite/img/standard_suite_exec_order.png" alt="Execution order of test classes with JUnit 4's standard Suite" width="400"/>

The console output therefore is:
> Question: What's the colour of grass?  
> Question: How many continents are there on Earth?  
> Answer: It's green!  
> Answer: That depends. Something between four and seven!

# Successful example with ParameterizedSuite
[ExampleParameterizedSuite](https://github.com/PeterWippermann/parameterized-suite/blob/master/src/test/java/com/github/peterwippermann/junit4/parameterizedsuite/ExampleParameterizedSuite.java) is the parameterized version of the same test suite. It defines a set of three parameters.

```java
@RunWith(ParameterizedSuite.class)
@SuiteClasses({QuestionReaderTest.class, AnswerReaderTest.class})
public class ExampleParameterizedSuite {
    @Parameters(name = "Q&A: {0}")
    public static Object[] params() {
        return new Object[][] {{QuestionAndAnswer.THE_KING}, {QuestionAndAnswer.COLOUR_OF_GRASS}, {QuestionAndAnswer.NUMBER_OF_CONTINENTS}};
}
```

As you can see below, the execution order of the tests is different:  
The root test suite has a sub-node for every Q&A object from the parameter set (e.g. _"[Q&A: Who's left the building?]"_).  
For each of these Q&As the QuestionReaderTest and AnswerReaderTest are executed - we call this _forking_.  
Since these tests are `Parameterized` they also introduce another level in the test execution hierarchy for their parameters (_"[Question: Who's left the building?]"_ and _"[Answer for: Who's left the building?]"_; these patterns are defined in `@Parameters(name="...")`). But since the tests run in a _fork_, only a single parameter of the set is passed to them.

<img src="https://raw.githubusercontent.com/wiki/PeterWippermann/parameterized-suite/img/parameterized_suite_exec_order.png" alt="Execution order of test classes with ParameterizedSuite" width="400"/>

Now in the console question and answer are put in the right order.

> Question: Who's left the building?  
> Answer: That's Elvis, of course!  
> Question: What's the colour of grass?  
> Answer: It's green!  
> Question: How many continents are there on Earth?  
> Answer: That depends. Something between four and seven!