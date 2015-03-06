There are many opportunities for individuals of varying backgrounds to contribute to SurveyMan. To get started, it would help for contributors to have some familiarity with how the system is used.

1. Clone the Runner repository: `git clone git@github.com:SurveyMan/Runner.git`.
2. Build `runner.jar`: `make package`
3. Type `java -jar runner.jar` for usage. You can find some examples surveys in the [test folder](https://github.com/SurveyMan/Runner/tree/master/src/test/resources/data/samples). Try running a survey using the default settings.

For background reading on the SurveyMan language, take a look at our [2014 OOPSLA paper](http://people.cs.umass.edu/~emery/pubs/SurveyMan-preprint-OOPSLA2014.pdf). You can find more [detailed explanations of the language](http://blogs.umass.edu/etosch/?s=surveyman) on @etosch's blog. [This post](http://blogs.umass.edu/etosch/2014/03/18/survey-language-essentials/) is a good starting point.

## Blocks Language Starter Task
The blocks language logic will need to modify the [surveyman.js module](http://github.com/SurveyMan/surveyman.js) to have more of the functionality of [SurveyMan](http://githib.com/SurveyMan/SurveyMan). 

* Write a unit test for one of the survey components (e.g., Question, Block, Option) in [survey.js](https://github.com/SurveyMan/surveyman.js/blob/gh-pages/survey.js). [tests/globals.js](https://github.com/SurveyMan/surveyman.js/blob/gh-pages/tests/globals.js) contains some surveys in json form. The core logic of the blocks language will be using an augmented version of [surveyman.js module](http://github.com/SurveyMan/surveyman.js).

* Implement a first pass drag and drop interface for survey blocks. Create a div called "pallet" and a div called "toolbox." Put one square in the "toolbox" div. This square represents a [Block](https://github.com/SurveyMan/surveyman.js/blob/gh-pages/survey.js#L79). Color this block yellow and give it a label, "Create Block." Implement the drag and drop callbacks necessary to drag the block from the tool box and drop a __new__ block shape into the "pallet" div. This new block shape should have a new unique id (it does not have to bind to the Block object for this task).

