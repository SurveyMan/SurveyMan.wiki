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
    BLOCK ::= [1-9][0-9]*(\.[1-9][0-9]*)*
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

## Block nesting semantics


Blocks are used to structure the survey. Survey and experiment structure impacts the quality of surveys. We consider three motivations for providing blocking structure.

* Experiments are often conducted in ordered stages. Questions designed to be administered post stimuli cannot precede the stimuli. 
* Longer psychological surveys use grouping of questions into stage for quality control. For example, it has been recommended that demographic information be grouped together, which questions pertaining to particular topics be grouped together. These heuristics are used to prevent fatigue amongst participants; poorly designed surveys that require extensive mental effort on the part of the participant can cause degradation in the quality of responses by causing the respondents to become inattentive, lazy, or confused. 
* Surveys can be thought of as a joint probability distribution of a series of random variables. Each question is its own random variable. Each question can also be thought of as a task. If we have a program that contains many human intelligence tasks, we may want to batch them into a single job. This single job corresponds to a survey. The question blocks may correspond to a task type or a set of independent tasks at the same point in a call graph. The survey structure can be used to emulate program structure.

Users have the option of providing no blocking structure. In this case, we consider the survey to consist of a single block. Blocks are the contain used for randomization. Thus, a blockless survey will be a survey whose questions may appear in any order.

Block enumeration begins at 1 and blocks may be nested. For example, Block 4 is a top level block; questions that have Block 4 as their immediate container may be randomized with respect to each other. No questions associated with any blocks preceding Block 4 may appear after any question contained in Block 4, or any of its successors. Thus, blocks provide a partial ordering. 

A block may contain other blocks. Nesting is indicated by the decimal point, e.g. Block 1.3.6. Let $i$ denote the 0-indexed level at which the block is nested and $j$ denote the index of the block at that level. Then all blocks can be represented by an array $A$ of length $n$, where $A[i]=j$. For our example, we have $A[0]=1$, $A[1]=3$, and $A[2]=6$, where $|A|=n=3$. We require that for all $i<n$, there must exist blocks for all values at $A[i]<j$. Thus, for Block 1.3.6 to exist, we must have Block 1.3.5, ... Block 1.3.1, Block 1.3,...Block 1.1, Block 1. Since in the CSV input file we only label questions with the block number of their immediate parent, we do not need to enumerate enclosing blocks. Thus, we could label some block as 1.2 and then label the next one as 1.3.1. We cannot however go from Block 1.2 to Block 1.3.2. Blocks cannot themselves be randomized; blocks themselves are totally ordered. 
