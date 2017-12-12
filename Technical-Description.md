# Introduction
Between 1998 and 2000, Princeton University’s Center for Research and Child Wellbeing committed to a fifteen year longitudinal study following five thousand families in the United States.  This study was called the Fragile Families and Child Wellbeing Study (Fragile Families), and during this time researchers conducted in person and phone interviews with parents of newborn children at specific milestones.  The Fragile Families study was an attempt to understand how lifestyle, behaviors, and habits impact the wellbeing of children and those raising them.  

The purpose of the Fragile Families study was to reveal patterns in disadvantaged families and attempt to answer the question of what can society do to provide less fortunate parents and children with equal opportunity and care.  The study was conducted by survey at birth, and again at years one, three, five, nine, and fifteen after birth.  Teachers and caretakers were also surveyed when available.  The types of questions and data collected ranged from geographic, socioeconomic, health, and personal viewpoints or habits.  The data collected by this study was made publically available mid-2017, with the year fifteen dataset to be released in early 2018.

# Context
Parents of newborn children, especially those having their first child, turn to a variety of sources for advice on how to raise their children properly.  One typical question asked by parents is what kinds of activities can they commit to that give their child a better opportunity to be successful in school.  In this project, an attempt to use data pertaining to parental involvement in the child’s life would be transformed to predict how well a child performs in fourth grade schooling subjects.  The hypothesis guiding this study is as follows:  Parental activities have a direct correlation to a child’s success in school.  Through this study a list of suggested and unrecommended activities, along with frequencies of doing each activity, will be provided to parents of newborn children.  This information would become publicly available via posters in an attempt to inform parents about what they can do to increase their child’s chances of doing better in math, science, and reading.

# Ethics & Assumptions
Before beginning this we must address ethical concerns and assumptions going into the study.  First, this study will not be able to suggest causation between family behaviors and child academic success, but rather will only be able to give suggestions that show a possible correlation.  Second, we are assuming that whatever suggestions we provide will not be limited to certain groups of people, and that the ability to commit to an suggestion will not be impeded by personal situations.

# Methods
To answer this question we needed to take the following steps:  access and subset the data for related questions, clean the data for specific modelling techniques, discover potential predictive variables, and use those variables to predict performance in math, science, and reading.  

## _Accessing Data_
Accessing the data began with contacting Princeton professors about using the Fragile Families dataset.  The Princeton professors assisted with sharing data access and provided resources for reviewing and interacting with the dataset.  Of these resources, the codebook documentation provided us with a thorough breakdown explaining how to interpret the massive dataset, containing almost 75 million observations.

Steps to read desired data included sifting through each codebook for relevant questions, recording the question ID, defining possible answer codes, and finally subsetting the data.  This step occurred in two waves as an iterative process in answering the initial question.  Through each iteration, over six hundred questions were analyzed.  These questions pertained to the types and frequencies of specific parental activities.  These questions were used as predictor variables to predict the outcome variables math, science, and reading performance.  School performance was derived from teacher surveys answering how well a child performed in school compared to their classmates, on a scale of far below average, below average, average, above average, and  far above average.  This were then converted to a numeric scale one to five.

## _Cleaning & Analysis Pt. 1_
Cleaning the data came in two waves.  Each wave began with selecting desirable variables, filtering/omitting missing data, and fitting a model to describe relations between features.

In the first wave, the top fifty-six most likely variables for influencing child performance in school were subset.  Due to the design of the survey, questions asked to interviewees were dynamically ordered or skipped.  Various responses were left empty, or certain questions were not asked in the interview, resulting in a negative number in place of the response. In order to quantify various questions, these negative numbers were changed to missing values (NA), allowing these values to be omitted from calculations.

 Cross validation and k-NN were then used individually to select the top 10 features.  Both methods agreed in selecting six potential variables:

* Days/week: play inside with toys such as blocks or legos with child? (year5)
* Days/week: assist child with eating? (year3)
* Days/week: watch TV or video together? (year 5)
* Days/week: mom sing songs or nursery rhymes to child? (year3)
* Days/week: does father put child to bed? (year1)
* Days/week: does father take child to visit relatives? (year1)

[[https://github.com/info370/project-fragile-families/blob/master/images/featureselection.png|alt=featureselection]]

However, after modeling these features, we were unable to find correlation between specific activity frequencies and child performance in school. 

In a second attempt, a decision was made to do cross validation feature selection over every parental involvement related question, including six hundred features.  This output a single variable which was unable reveal a correlation.

* Days/week: play inside with toys such as blocks or legos with child? (year5)

## _Cleaning & Analysis Pt. 2_

In the second wave a different approach was needed provide our audience with an answer.  One pattern that was recognized was that all of the top features used in feature selection followed the same format:  days per week.  With this insight the context of the decision to inform parents shifted:  How does the amount of parental involvement in the child’s life impact their success in school?  The new hypothesis was as follows:  The more involved a parent is in the child’s life, the higher score they will receive in school.  In this example, score is the combined numerical value of each fourth grade school subject.

The strategy for answering this question was to take each potential feature and determine whether a parent committed to this activity more than most other respondents.  If a parent committed to an activity they received a tally in a computed column for their family.  To answer whether they committed more than other parents, an average mean was calculated for each feature and parents who surpassed the average mean received an activity tally.

Cleaning the data began with sifting through each parental codebook for questions that followed the days per week format.  This process provided 126 possible features.  Data pertaining to fourth grade academic performance and family status (married or divorced) were also subset with activity features.  Data cleaning techniques involved filtering fourth grade academic performance data for missing values, altering negative values for specific activity involvement to NA values, and omitting NA values from the dataset for calculating and deriving total parental activity involvement.  Finally, ordinal data describing performance in school were converted to numeric values, between values one to five.

Analysis of the new computed column went through three iterations:  boxplots, violin plot, and simple linear regression.  Boxplots comparing individual subject performance and total schooling performance, derived from adding math, science, and reading scores, revealed two patterns:  1) there in a normal distribution for combined subject school performance centered at ‘doing average in school’, and 2) each score for child performance in school had a normal distribution centered around one hundred twenty-six activities.  This suggests that the number of activities has no bearing on how well a child performs in school.  The next iteration, violin plot, revealed that the distribution for each score had a relatively normal skew, and failed to reveal new information.

[[https://github.com/info370/project-fragile-families/blob/master/images/boxplot.png|alt=boxplot]]

[[https://github.com/info370/project-fragile-families/blob/master/images/violinplot.png|alt=violinplot]]

The third iteration involved applying a simple linear regression model of 2214 observations to the model, which showed minuscule correlation of approximately r = 0.03.  This confirms that the number of activities doesn’t impact grade performance.  However, when color coding families based on marital status, a new pattern emerged.  Children of married families consistently performed better than children of divorced or unmarried families.

[[https://github.com/info370/project-fragile-families/blob/master/images/Year5ReadingUpdate.PNG|alt=yearfivereading]]

[[https://github.com/info370/project-fragile-families/blob/master/images/Yea9TotalUpdate.PNG|alt=yearninetotal]]

### _Additional Methods_
To further expand on the finding of children of married families performing consistently better than unmarried families, a Chi-square test was conducted to test the relevance.  521 Married families had above average children, and 166 married families had below average children.  For unmarried families, 410 parents had above average children, and 270 had below average children.  The test revealed a p-value = 1.016e-09 and X-squared = 37.294, confirming that children of married families perform better in school.  The large X-squared and low p-value reject the null hypothesis of no correlation between married status and performance in school.

## Limitations
This study was met with a few significant limitations that drastically altered the quality of our analysis.  First, due to the design of the study, most observations were missing, and filtering for these missing values reduced our sample size from nearly five thousand to as low as six hundred.  Second, the large volume of data provided forced us to select potentially impactful features instead of considering all features, which may contribute to selection bias.  Third, access to year fifteen data has not been released, limiting the scope of the study.

## Next Steps
The next step for this study is to inform parents that if their goal is to help their child perform better in school, a focus on building and strengthening relationships with a significant other is a better strategy than focusing on what activities to do with the child.  

To expand on this study, the next steps would be to track the change in activities through each year to see how change in behavior impacts a child’s performance.  Another expansion on this study would be to find the top activities, opposed to the number of activities, within each child total score bin.

## Conclusion
The final conclusion of this study is that the number and frequency of activities that you do with your child will not lead to a direct influence on improving school performance, but rather that the health of your relationship with a significant other is a more beneficial for the child.