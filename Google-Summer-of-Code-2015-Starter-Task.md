There are many opportunities for individuals of varying backgrounds to contribute to SurveyMan. To get started, it would help for contributors to have some familiarity with how the system is used.

1. Clone the Runner repository: `git clone git@github.com:SurveyMan/Runner.git`.
2. Build `runner.jar`: `make package`
3. Type `java -jar runner.jar` for usage. You can find some examples surveys in the [test folder](https://github.com/SurveyMan/Runner/tree/master/src/test/resources/data/samples). Try running a survey using the default settings.

For background reading on the SurveyMan language, take a look at our [2014 OOPSLA paper](http://people.cs.umass.edu/~emery/pubs/SurveyMan-preprint-OOPSLA2014.pdf). You can find more [detailed explanations of the language](http://blogs.umass.edu/etosch/?s=surveyman) on @etosch's blog. [This post](http://blogs.umass.edu/etosch/2014/03/18/survey-language-essentials/) is a good starting point.

__Please Note__ SurveyMan is currently maintained by one developer and the documentation may be out of date in some repositories. Please report any documentation issues in the appropriate repository's issue service. If you are able to correct the documentation yourself, please do so via a pull request. We appreciate any constructive feedback you may be able to provide!

## R Interface Starter Task
To implement an R interface for SurveyMan, you'll need to understand the SurveyMan language and be comfortable in R. You'll also need to communicate across software components and be comfortable with creative problem solving. This starter task is basically a tracer bullet.

The SurveyMan language has implementations in both [Java](http://github.com/SurveyMan/SurveyMan) and [Python](http://github.com/SurveyMan/SMPy). Install one of these implementations. Now try to instantiate a survey using rJava or rPython as appropriate. After you instantiate the survey, call the jsonize method on the survey object (both the Java and Python survey objects support this method). Validate that json against the [survey_output json schema](http://surveyman.github.io/Schemata/survey_output.json).

You may find bugs in the code as you complete the task. If you do, please post to the appropriate issues service. 

Here are some general comments about this task:

* Load a Survey CSV into an R data frame. Although the Java code supports reading from a CSV directly into a Java Survey object, we expect our users to generate their surveys using existing data frames. For the starter task, assume the entire survey exists in one data frame (i.e., the one you'll load in from a CSV). It's possible that rPython and/or rJava only support evaling strings, and don't have any mapping between R objects and their respective objects. If so, you may be stuck having to just call something like `json <- rJava.exec('Survey s = new CSVParser(new CSVLexer("some_survey.csv")).parse(); s.jsonize();')`.

* This project doesn't strictly require that you interface with prior implementations; we just think that doing so will make things easier. If using rJava or rPython is not appropriate, we can always just implement the SurveyMan language in R. You may opt to implement a simple survey object in R for the starter task instead. Take a look at the language specification if you decide to do this. I recommend implementing a subset of the language (e.g., no blocks, only exclusive questions) and a jsonize function that converts the R survey into json that passes the validation mentioned above. If you cannot find json schema validation implemented in R ([there aren't any implementations listed on the json-schema website](http://json-schema.org/implementations.html)), you may copy and paste into a web interface to ensure that the schema validates. 

## Blocks Language Starter Task
The blocks language logic will need to modify the [surveyman.js module](http://github.com/SurveyMan/surveyman.js) to have more of the functionality of [SurveyMan](http://githib.com/SurveyMan/SurveyMan). 

* Write a unit test for one of the survey components (e.g., Question, Block, Option) in [survey.js](https://github.com/SurveyMan/surveyman.js/blob/gh-pages/survey.js). [tests/globals.js](https://github.com/SurveyMan/surveyman.js/blob/gh-pages/tests/globals.js) contains some surveys in json form. The core logic of the blocks language will be using an augmented version of [surveyman.js module](http://github.com/SurveyMan/surveyman.js).

* Implement a first pass drag and drop interface for survey blocks. Create a div called "pallet" and a div called "toolbox." Put one square in the "toolbox" div. This square represents a [Block](https://github.com/SurveyMan/surveyman.js/blob/gh-pages/survey.js#L79). Color this block yellow and give it a label, "Create Block." Implement the drag and drop callbacks necessary to drag the block from the tool box and drop a __new__ block shape into the "pallet" div. This new block shape should have a new unique id (it does not have to bind to the Block object for this task).

