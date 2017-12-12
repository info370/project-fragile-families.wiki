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

[Project Presentation](images/feature selection.png "Project Presentation PDF")
