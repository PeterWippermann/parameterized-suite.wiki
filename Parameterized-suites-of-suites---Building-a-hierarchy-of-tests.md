# How do you parameterize a Suite that consists of more Suites?
All the `Suite`s in your hierarchy of tests should be replaced with `ParameterizedSuite`.

At minimum it would suffice to "parameterize" only the suite at the top-level. That `ParameterizedSuite` would run a fork for every parameter, thus executing its child `Suite`s and their tests.  
But then you're unable to spawn tests from sub-level suites! If you'd try, the tests wouldn't find their parameters in the `ParameterContext`.

If you parameterize also sub-level suites, you can also spawn the test execution from there! That's something you'd normally like to do from your IDE. Suites on all levels will be able to fork then by parameter and initialise the `ParameterContext` appropriately.

If a sub-level `ParameterizedSuite` is executed as part of a superior `ParameterizedSuite`'s fork, this will be recognised. The sub-level suite will run in "forked mode" and not fork again.

# Best practices  
1. You should extract the generation of parameters to a single place and reuse it in all of your suites.  
2. In your "parameter factory" method:  
  * Check, if the ParameterContext has already been populated.
  * If yes, return its content.
  * Else, return a hardcoded set of parameters.

