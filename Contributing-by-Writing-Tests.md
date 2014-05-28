There are two ways you can contribute to writing tests : by writing test code and by writing test data. 

# Code
Test code can be written in any JVM language. We currently have tests in Java and Clojure, which are located in the `src/test` folder. If you are new to programming, you should use the existing Java and Clojure examples as a starting point.

Start by noting that there are files `TestLog.java` and 'testLog.clj`, which load in test data from `src/main/resources/test_data`. This is a csv file where the first entry is the relative file path, the second entry is the field separator, and the third entry is a boolean indicating whether we expect the survey to be executed successfully. 

In Clojure, after the files are loaded in, a fixed number of RandomRespondents are generated and stored for use in the Clojure tests, so they do not have to be re-generated for each test.

You can contribute tests by adding new files, or by adding new test to existing files. We strongly encourage adding new files, since it makes errors easier to trace.

The Java code uses JUnit. The Clojure code uses `clojure.test` and JUnit. 

After writing your new test, you can check whether it works by running 

`lein junit YourTest`

if you wrote your test in Java and

`lein test yourTest`

if you wrote your test in Clojure.

Note that `yourTest` is the class name. If you've added your test to an existing class, you will need to run the whole class and track the output.

# Examples

Since SurveyMan is a tool for collecting, cleaning, and analyzing data, we need examples of that data to test our pipeline. We support a variety of features, and need test surveys (and sometimes specialized tests) to test them all. We could also use tests of our analyses. This would basically be gold standard data, to validate our statistical techniques.

# Merging your tests

We expect you to have run your tests before issuing a pull request. If your code does not require personal information, you can update the `test_travis` entry in the Makefile; otherwise, the test will run locally, but not on travis.

Please include a brief description of what the test does in the pull request.