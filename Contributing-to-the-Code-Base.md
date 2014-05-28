So you've decided that you want to contribute to the code base. Great! To cause minimum pain for all parties involved, we ask that you adhere to these rules:

1. **Every pull request must have exactly one issue associated with it.** This means no surprise features additions and no fixes for unreported bugs. If you would like to add a feature, create an issue for it first and wait for a response. If you've found a bug, report that bug first and then issue the pull request. It's possible the bug isn't really a bug and it's possible that the feature isn't there for a reason. Think about submitting issues as putting lock on the thing you want to work on.
2. **Only one semantic change per pull request.** This follows from (1). Please don't try to get around (1) by sneaking in changes that don't have issues. Suppose you've implemented feature X and are ready to go. You also happen to see some piece of code that has some formatting you don't like, or contains some code that you think is just plain ugly. Maybe you spot what you think is a bug. RESIST TEMPTATION AND DO NOT CHANGE ANYTHING OUTSIDE WHAT YOU SAY YOU'RE CHANGING.  
3. **Always run tests locally.** This means executing `make test` before issuing the pull request. Since `make test` doesn't test everything, you should also try to build the jar and run a survey locally, and run a survey on Mechanical Turk, just to be sure that everything is a-okay.
4. **New features require new tests** Anything you submit that isn't a bug fix (as in, classified as a bug fix on the issues page) needs to have tests associated with it. If it's something that needs to be tested manually, please write a description of how to do so in the body of the pull request. 
5. **Only issue pull requests to `untested`.**

## What/How to test

In addition to running `make test`, you will want to try: 

1. building the jar
2. running a test survey locally with the jar
3. running a test survey on mechanical turk with the jar
4. processing the output of the survey with the jar

You can run through the whole process by setting your `numparticipants` parameter in `params.properties` to 1, or recruiting friends to take the survey on Mechanical Turk's Sandbox.

The only exception to these rules is when @etosch pushes from `untested` into `master`.