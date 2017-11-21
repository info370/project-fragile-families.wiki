Link to Google Doc with better formatting: https://docs.google.com/a/uw.edu/document/d/1ZyIDr4WAawAHSgOv4puZfiu8eK4Eut7ciwooOyqwpWg/edit?usp=sharing


The documentation for the dataset: https://fragilefamilies.princeton.edu/sites/fragilefamilies/files/ff_public_guide_0to5.pdf
https://fragilefamilies.princeton.edu/documentation 
Step 1: Identify uncertainties from 2 questions
Pick two questions where at least 1 of them is from the 3 questions you identified in Milestone 1. For each question, identify 5 uncertainties your team has or assumption that you are making. By "key" uncertainty or assumption, we mean that this unknown can have a drastic effect on your analysis moving forward.

How do parenting characteristics differ between single father, single mother, and married couples? How does each category compare in affecting child mental health?
Uncertainties/Assumptions:
1. Our question is based on the assumption that parenting characteristics are the only factors that affect child well being. There could there be other factors contributing to the child well being.
2. Another assumption is that differences in child mental health can be differentiated by a single variable, cognitive ability and physical health may influence as well.
3. Characteristics that change over the course of the study will be easy to reflect
4. We are uncertain on how the samples of families are selected
5. Most importantly, we are assuming that parenting/children characteristics will be simple to group and bin together.


How do socioeconomic characteristics of the entire population compare to associated cognitive and emotional development?
Uncertainties/Assumptions:
1.  We will be able to congregate entries by location/subpopulation/socioeconomic characteristics, especially through time.
2.  We will be able to identify changes in cognitive and emotional development of children at each milestone.
3. The survey responses from children are accurate enough to depict these developments.
4. Changes in socioeconomic characteristics will be easy to reflect and won’t impact the results.
5. Our question is based on the assumption that socioeconomic status is the only factors that affects cognitive and emotional development. There could there be other factors contributing to cognitive and emotional development.







Step 2: Develop a pilot study to clarify key uncertainty from each question you wish to clarify
For that assumption, identify a small scale experiment you can do to gain some insights as to your key uncertainty or assumption. You only have a few days to perform 2 pilot studies, so be ensure your pilot study is reasonably scoped but also useful to your group!
Pilot study 1:
Question one and two ask what factors could impact child well being.  Question five asks whether well being could be measured.  For this pilot study, we would want to identify defining characteristics (4-5) for children that we believe may impact well being (Parent make-up, church attendance, number of siblings, etc).  We would measure children's health (physical health, mental health, cognitive ability) at each stage in the study and so a timeline comparing different parenting behaviors and child upbringings.
Characteristic: 
Number of siblings as a factor
younger/older sibling
Church attendance as a factor
married/divorced parents
Whether the family received an governmental aid (food stamps)
How many nights a week father spends with mother
How long does it take for the parent to get to the child’s home(divorced parents)
How well the child performs in school
How well the child performs on WAIS-R (tests for cognitive ability)
Measures in child mental health, cognitive health, and physical health




Pilot Study 2:

For Pilot Study 2, we will identify whether we can detect changes in socioeconomic status of individuals through time.  This will help us know how to aggregate data from multiple survey rounds, so that we can map child health to different socioeconomic characteristics, through time.
Once we know how to detect desired socioeconomic changes (a different variable tag for each dataset) we can begin showing changes through time.
Step 1. Identify desired characteristics
Step 2. Identify location of desired characteristics inside each dataset (unique column names for each)
Step 3. Track a single family and measure changes in characteristics

Characteristics:
Income level (income in the last year)
Baseline
M1j3 mother household incomes
F1k3 father income
Year 1
M2l1a mother income
F2l1a father income
Year 3
M3l1a   mother income
F3l1a     father income
Year 5
M4l1a   mother income
F4l1a    father income
Year 9
m5j1a  mother income
f5j1a  father income
Neighborhood?
Employment?
Baseline
F1j6 how many hours/week did you/do you work at current/most recent job
Year 1
M2k9 how many hours a week are you working at current job?
Year 3
M3k7 why aren’t you looking for a regular job?
F3k5 are you currently looking for a regular job?
Year 5
M4k5 are you currently looking for a regular job?
F4k5 are you currently looking for a regular job?
Year 9
M5i5 are you currently looking for a job?
F5i5 are you currently looking for a job?
Child Mental health
Year 9
N5f2b child survey (Take prescribed medication for physical or mental health)
P5h1 description of child’s general health
Child Cognitive health
Missing (we must create a computed column from the survey ‘tests’)
Child Physical health
Year 1
M2b2 how is the child’s health?
F2b2 how is the child’s health?
Year 3
M3b2 how is the child’s health?
F3b2 how is the child’s health?
Year 5
M4b2 how is the child’s health?
F4b2 how is the child’s health?
Year 9
N5f2b child survey (Take prescribed medication for physical or mental health)
P5h1b child survey (Child diagnosed with asthma by doctor or health professional)
P5h9 child survey (Number of times child saw doctor/nurse due to illness, accident, injury)
p5h10 child survey (H10. Number of times child taken to emergency room in last 12 months)
P5h11 child survey (Child has stayed overnight in hospital in last 12 months)

Step 4: Identify your findings
In the first pilot study, we are able to identify 9 defining characteristics that may influence a child’s mental health. We have determined how to access this data in the dataset and are basing the child mental health from the child surveys conducted at age 5 and 9.  

In the second pilot study, we are able to identify the location of many characteristics for male and female parents, across each dataset.  We have retrieved data describing child physical and mental health.  We are ready to take this data and create a timeline for individual families, to test our assumptions.

In the second pilot study, we wanted to be able to identify cognitive ability of children as a simple metric to read.  However, the only data answering this question comes from the kindergarten teacher code book, in the form of a variety of task type questions, (i.e. could the child recognize differences in emotion, could the child solve a variety of math problems).  The next step here would be to determine which of these questions most fully answer cognitive ability and perform a computed metric based on those responses.
Many of the questions we wanted to answer about socioeconomic characteristics differed in wording from survey to survey, except for income status.  If we are going to explore other characteristics, we will need to dig deeper to create a thorough guideline for binning based on auxiliary characteristics.
