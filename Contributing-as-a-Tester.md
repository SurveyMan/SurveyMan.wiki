Unlike running the SurveyMan program from a release, testing requires access to the SurveyMan source code. If you know how to run the SurveyMan release, you can test the code.

To get started with testing, you must do the following:

1. Clone the SurveyMan repository. If you aren't sure how to do this, check out [this link](https://help.github.com/articles/fork-a-repo).
2. Install the [`leiningen` build tool](http://leiningen.org/).
3. Install [`make`](http://www.gnu.org/software/make/) (or `nmake` on Windows).

You can run all our available tests by navigating to the top-level SurveyMan source folder in the terminal and executing `make test`. This will download all of the dependencies, compile the code, and execute a series of tests. It requires an internet connection and will test Mechanical Turk, so make sure you have Mechanical Turk credentials.

We are a small team with limited resources, so we cannot test the code on all the platforms our users might want to use. Just running this test suite locally helps a lot! Please post any problems you see to our [issues page](https://github.com/etosch/SurveyMan/issues).