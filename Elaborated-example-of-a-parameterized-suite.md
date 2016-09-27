This repository also contains [a set of test cases](https://github.com/PeterWippermann/parameterized-suite/tree/master/src/test/java/com/github/peterwippermann/junit4/parameterizedsuite) to help you understand how to apply `ParameterizedSuite`.

# Test scenario
The parameter that shall be shared between the tests is [QuestionAndAnswer](https://github.com/PeterWippermann/parameterized-suite/blob/master/src/test/java/com/github/peterwippermann/junit4/parameterizedsuite/QuestionAndAnswer.java). It contains a question and the respective answer. For simplification three Q&As have been predefined as constants.

Now we've got two test classes. Both are `Parameterized` and expect a Q&A object:  
1. [QuestionReaderTest](https://github.com/PeterWippermann/parameterized-suite/blob/master/src/test/java/com/github/peterwippermann/junit4/parameterizedsuite/QuestionReaderTest.java) "reads" the question of that Q&A object by printing it to `System.out`.  
2. [AnswerReaderTest](https://github.com/PeterWippermann/parameterized-suite/blob/master/src/test/java/com/github/peterwippermann/junit4/parameterizedsuite/AnswerReaderTest.java) prints the answer to `System.out`.

