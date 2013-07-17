# CSV Grammar

A survey is comprised of a header row and subsequent entry rows:

````
    <survey> ::= <header> newline <entries>
````
The header contains at a minumum the columns named "QUESTION" and "OPTIONS". The other semantically important columns have the following defaults:

* BLOCK - When there is no block column, all questions are assumed to be in the same block.
* RESOURCE - If there is no resource (i.e. an external file) named, this is an empty string and will not be used.
* EXCLUSIVE - The default is "true"/"yes", which visually corresponds to a radio button.
* ORDERED - The default is "false"/"no". This is used with the PERTURB column to determine how answer options may be shuffled, if shuffling is permitted. It is also used for quality control.
* PERTURB - The default is "true"/"yes". This indicates that a question's answer options may be shuffled.
* BRANCH - The default is empty; if branching is specified, then it must be a 2-tuple of block identifiers.
Note that literals are in caps, but capitalization does not matter.

Headers may contain other columns. If the column name is not specified, then a unique identifier is generated for it. Columns must be order-insensitive.

All rows are separated by a valid newline character (e.g. "\n", "\r\n", etc.). Cells in an entry are separated by at most a 2-byte character. Entry rows are order-sensitive.

Most cells (column types) can be expressed as a regex.

````
    BLOCK ::= [0-9](.[0-9])*
    RESOURCE ::= <url> | ""
    EXCLUSIVE ::= "true" | "false" | "yes" | "no" | ""
    ORDERED ::= "true" | "false" | "yes" | "no" | ""
    PERTURB ::= "true" | "false" | "yes" | "no" | ""
    BRANCH ::= "true" | "false" | "yes" | "no" | ""
````

Question and Options have more complex structure.

Questions may contain any characters. However, questions that contain commas must be quoted. Single quotes are not permitted, since SurveyMan cannot disambiguate them from apostrophes. Drafting surveys from within a spreadsheet program should cause no trouble, though the available spreadsheet programs have not yet been exhaustively tested.

Options may be specified in a variety of ways. The current recommended way of specifying options is illustrated in [test3.csv](../tree/master/data/linguistics/test3.csv). If options are ordered, then the default extreme value should be listed along with the other column values in a row. Each subsequent row should only have the  subsequent options listed. If any other values are listed, the csv is malformed. An example of a well formed question with options would be 

| Question | Options | Other Column 
|---|---|---
| What is your favorite color? | Blue | Some piece of information
| | Red | 
| | Green | 
| What is your favorite food? | Pizza | Maybe a label
| | Chianti with a side of fava beans |
| | Pickled herring |
