Download the build from [here] (http://cs.umass.edu/~etosch/surveyman.zip). The documentation will hold for whatever build is posted at the link. If you are having problems, try downloading and walking through a fresh install before posting issues.

If you have a previous version of surveyman installed, delete the home directory. You may want to save your config file elsewhere so you do not have to generate new keys.

After unzipping, double click on the file called "surveyman.jar." Two things should happen : (1) a folder called "logs" should be created in the folder where surveyman.jar lives and (2) a window should pop up with instructions on it. If nothing happens, report this as an issue with the contents of your logs/SurveyMan.log file. 

Note the contents of the first page; it specifies that you must create accounts with both [Amazon Web Services](https://aws.amazon.com) and [Amazon Mechanical Turk](https://www.mturk.com). If you have not set up these accounts yet, you should do so immediately. The Amazon Web Services registration will send a confirmation text message to your cell phone, so you should have that ready.

Once you have your Amazon accounts set up, you can proceed with the setup wizard. This should run only once; after you have completed the setup, running surveyman.jar will always begin with the experiment setup console. 

You can see the source for the latest release by finding the highest numbered tag. One the surveyman home page, find the green branch button. To the right of this button should be a grey button that says "branch : master". Clicking on this button will open a menu with two tabs. Click on the "tags" tab and find the highest number to see the code that generated the current production build.

Report any problems to [SurveyMan issues](https://github.com/etosch/SurveyMan/issues) and direct questions to @etosch.