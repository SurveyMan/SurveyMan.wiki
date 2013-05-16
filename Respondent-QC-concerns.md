### [Identifying Careless Responses in Survey Data] (http://www4.ncsu.edu/~awmeade/Links/Papers/Data_Screening%28SIOP11%29.pdf)

**Content nonresponsivity** is "responding without regard to item content." This type of nonresponsivity is not typically "random" in the statistical sense and may result from respondent fatigue, carelessness, or other lack of engagement. 

Estimated careless response rates:

| [Johnson 2005] (http://www.personal.psu.edu/faculty/j/5/j5j/papers/JRP2005.pdf) | Ehlers et al. | [Curran et al.] (http://www.denisonconsulting.com/newsletter-archive/7.2/article5.html) | [Kurtz, Parish 2001] (http://www.tandfonline.com/doi/pdf/10.1207/S15327752JPA7602_12) 
| --- | --- | --- | --- 
|3.5% | 5.0% | 5.0%, 20%, 50% | 10.6% 

Meade and Craig are studying the hypothesis that respondents only occasionally respond inattentively. Prior work assumed that respondents were either attentive or inattentive. They cite several studies on self-reported partial inattentiveness. The only study they cite on performing research on the web was published in 2000. They have no mechanism for identifying bots and assume throughout that adversaries are people.

Current methods for identifying careless responses:
* social desirability [Paulhus 2002]()
* lie scales [MMPI L scale](http://en.wikipedia.org/wiki/Minnesota_Multiphasic_Personality_Inventory)
* bogus items [Beach 1989]()
* specialized consistency scales [MMPI VRIN, TRIN scales](http://en.wikipedia.org/wiki/Minnesota_Multiphasic_Personality_Inventory)

This work tests the efficacy of instruction sets on preventing careless responses.

The authors cite evidence for respondent fatigue ([Baer et al. 1997](), [D.T. Berry, Baer, & Harris 1991]())

#### Experimental Design
The authors recruited 350 undergraduate students from an introductory psychology course to participate in this study. Surveys were 12 web pages long with 50 items per page. All questions were on a 1-7 [Likert scale] (https://en.wikipedia.org/wiki/Likert_scale). Participants were randomly assigned one of three survey conditions via a Javascript routine. These three conditions tested the role that instruction sets played in carelessness. One bogus question was displayed per page (this is the kind of question we would use to help weed out bots - see [Issue #3](https://github.com/etosch/surveyAutomation/issues/3)). 317 responses were retained for analysis.

The authors in this and several other papers on these matters use [factor analysis](http://en.wikipedia.org/wiki/Factor_analysis) to analyse their work. This is related to PCA, but apparently is different in some way. It still involves having fun with eigenvectors.

The authors use Ehlers et al.'s multivariate outlier analysis ([Issue #13](https://github.com/etosch/surveyAutomation/issues/13)). 

For within-person correlation, they looked at the the Psychometric Antonyms index and used their own version, which they called the Psychometric Synonyms index. This involved finding paired items with correlation above (as opposed to below) a certain threshold. Also mentioned was the "Even-Odd Measure" as cited in [Johnson 2005] (http://www.personal.psu.edu/faculty/j/5/j5j/papers/JRP2005.pdf).

The [Long String index] (http://www.personal.psu.edu/faculty/j/5/j5j/papers/JRP2005.pdf) was an index created to find the maximum number of consecutive items with the same response option chosen. The authors computed a per-webpage long string index as well as a whole-survey long string index. They determined a cutoff value for the average and max long string indices. 

#### Results
* They found weak evidence for the instruction sets having an impact on survey quality.
* 47% of respondents were flagged on one bogus response question. 28% of respondents were flagged on more than one bogus response question. The authors concluded that bogus questions were highly sensitive measure (not sure what this really means).
* Mahalanobis distance was the most liberal index, while LongString was the most conservative (no indication on whether LongString was per page or whole-survey.)
* Other indices computed were : 
   + Sum of one or more bogus questions with the wrong answer
   + Mahalanobis distance with p=0.05
   + Average of LongString
   + Max of LongString
   + Psychometric Antonyms
   + Psychometric Synonyms
   + Even-Odd variables (would have to look up the source for this definition)
* From aggregated indices, the authors conclude that ~2-5% of respondents were inattentive to the point of being useless. However, 15% were flagged by at least one of the indices. They conclude that this means most respondents occassionally respond inattentively.
* Inappropriate answers to bogus questions rose from <5% at the beginning of the survey to 25% at the end of the survey.
* Self-reporting of quality is not useful.

### [Detecting and Deterring Insufficient Effort Responding to Surveys](http://www.jasonhuangatwork.com/papers/Huang_et_al_in_press_JBP-IE_Responding.pdf)