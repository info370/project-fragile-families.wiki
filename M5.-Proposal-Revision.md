Google Doc:
https://docs.google.com/a/uw.edu/document/d/1KMNU9D5xuFw9ZpevSZLBjqnqnxnCrKYcfjDnkOL3r1M/edit?usp=sharing

## Section 1: Project Description

Many parents that lead disadvantaged families around the country struggle with their children performing poorly in school1.  Early childhood education is an important factor towards building fundamental skills that develop early in life and lead to wider range of opportunities in the future.  Academic performance is a simple method for measuring the amount and type of useful skills developed by young persons.  In our study, we will predict the impact of various parental activities on child academic performance, and use our findings to inform disadvantaged families about what they can do to help their children succeed in school.

How do families with different parental environment affect a child’s performance in school (language & literacy, science & social studies, and mathematics)?  We will be analyzing families with children from birth to nine years old, across three categories: single father, single mother, and married couples.  We will then draw distinctions between these groups, and make suggestions to families of newborn children about what activities they can do to help their children succeed in school.

We will look at the Fragile Families Dataset as our primary source of data.  The Fragile Families Dataset is a 15-year longitudinal study following nearly 5,000 disadvantaged families. The purpose of the dataset was to reveal patterns and trends existing with single parents, that have a significant impact on child well-being through adolescence. This data was collected by surveying at key milestones, including birth, year one, three, five, nine, and fifteen. Children were interviewed at age nine, teachers were interviewed at ages five, nine, and fifteen, and parents were interviewed at every milestone. Data from the fifteen year study will not be released until 2018 so it will be omitted from the dataset and our analysis.

Questions in the survey covered a broad range of topics, but our study will focus on these features: income levels, school performance, parental activities, and relationships within the family.  School performance is measured on a scale from above to below average (5 levels) for mathematics, sciences, and language.  Parental activities are placed on a binary scale (do/don’t) and include activities such as: do the parents eat with the child, do the parents own books, do the parents tell/read stories, do the parents spank the child, etc.  Relationship within the family helps distinguish between single mothers, single fathers, and couples.

Another dataset relating our research topic is the The Early Childhood Longitudinal Study (ECLS) program, which includes three longitudinal studies (from birth to kindergarten, kindergarten to 8th grade, and kindergarten to 5th grade) that examine child development, school readiness, and early school experiences. Each study focused on family characteristics, such as income and ethnicity, and administered standardized tests to children.

We preferred to stick with the Fragile Families dataset because the data collection was much more consistent than the ECLS study.  Data from the ECLS study combined three studies, that were conducted slightly different from other studies (i.e. timespan).  There was also poor documentation for this dataset.  Two reasons for preferring the Fragile Families dataset is because the sample set is much larger, and the documentation is very thorough.  The Fragile Families dataset also focuses on disadvantaged families across the same 15 years, and includes rich data.

The analysis of comparing parental activities on child performance in school, based on the Fragile Families dataset and paired with visualizations, will become available information in the public domain. The final deliverables for this project will be digital and physical posters that we can put up, and brochures that we can hand out in hospitals, preschools, and churches.  We will provide digital copies to social organizations that work closely with disadvantaged families.

Questions we will answer towards to goal:
* What relationships exist between parental activities and child academic performance?
* What relationships hold/vary after using families with multiple children as a controlled variable?
* Using two child or more households to control for parental activities effects (somewhat, particularly good if twins), what relationships seem to still hold / what variation still exists in performance.
* What classifies as good or bad performance in school? 
* How do we measure the impact of certain activities compared to others? 

An example decision that could be informed is:  “Playing ‘peek-a-boo’ with your child between the ages zero to three may be helpful for them to do better in math.”

Some research have been done on similar topics. “The role of parental involvement affect in children's academic performance”, a journal on parental involvement in children’s academic performance studied a sample of 200 boy students in Tehran, Iran.  The study analyzed the involvement of parental figures in the child’s academic life, such as checking child's programming, talking with child at home about classroom, lessons and friend topics, or engaging in educational activities outside of school, etc.. This study shows bias, because it only samples parents of boys and focuses on a single geographic location2.  This research revealed how parental involvement in child’s academia improves as the parent becomes more involved.  However, this study was unable to identify specific activities that have the biggest positive impact child academic performance.This study will help provide background to the problem we are focusing on.

A publication by Elizabeth Karberg and Natasha Cabrera in the Journal of Family Studies found that parents with romantic partnership transitions has a harmful effect on the child’s behavior. This study will aid our research in determining the impact different relationships put on the behavior of children, but does not give us any information of the child’s school performance. This study will help provide a potential prior value for a Bayesian model.

Another publication by Kristin Turney and Sara McLanahan, titled The Academic Consequences of Early Childhood Problem Behaviors, reveals how early childhood problem behaviors (i.e. externalizing problems, attention problems) negatively impact school performance4. Relating these behaviors to school performance will help us make sense of our analysis and justify our results, but this study does not analyze activities the parent partakes in and how those might affect the child’s school performance .This study will help provide a potential prior value for a Bayesian model.

We will use this prior research to help make sense of our analysis, however our approach is novel in the way we are attempting to draw ties between parental activities and performance.  Prior publications and academic papers or articles have a difficult time reaching disadvantaged families.  We will be novel in our approach to reaching our target user, by using posters in hospitals, preschools schools, and churches, as well as spreading brochures to parents of newborn children.  These resources will also be available digitally online.  

## Section 2: Technical Description
The format of our final product will be a digital and physical poster and brochure showcasing a report of our findings. We will use data visualizations to display our reports, hopefully revealing patterns or trends describing the impact certain parental activities have on a child’s performance in school. 

We have read over the codebook and documentations and have identified the variables in the dataset that we will be analyzing.  We will split these into three categories:  family traits, parent activities, and child performance.

Features in dataset:
### Family Characteristics
* Are the parents married at birth?
yes/no
* Will the baby live with the mother?
yes/no
* Will the baby live with the father?
yes/no
* Are the parents married?
yes/no?
* Living together?
** Parent relationship
steady, on/off, friend, hardly, never

### Parental Activities
* Do you visit friends?
yes/no
* Do you go out for entertainment together (movie, sports, etc)?
yes/no
* Do you eat out at restaurants?
yes/no
* Do you help each other solve problems?
yes/no
* Do you slap/hurt significant other?
yes/no
* Do you express affection/love to significant other?
yes/no
* Do you smoke/drink/do drugs?
yes/no
* Do you sign songs or nursery rhymes with child?
yes/no
* Do you read stories to child?
yes/no
* Do you tell stories to child?
yes/no
* Do you play inside with toys with child?
yes/no
* Do you tell the child you appreciate them?
yes/no
* Do you play outside with the child?
yes/no
* Do you take child to outings/special events?
yes/no
* Do you watch tv with child?
yes/no
* Do you spank the child?
Yes/no
* Do you eat breakfast/lunch/dinner with child?
Days/Week

### Child Performance
* Performance in language and literacy
** Ordinal
** Far Above Avg, Above Avg, Avg, Below Avg, Far Below Avg
* Performance in science and social studies
** Ordinal
** Far Above Avg, Above Avg, Avg, Below Avg, Far Below Avg
* Performance in mathematical skills
** Ordinal
** Far Above Avg, Above Avg, Avg, Below Avg, Far Below Avg

For this project, we need to learn data wrangling, data cleaning and data visualization. We need to learn skills to clean up the responses that are skipped or left out in the survey, and figure out a smart way to deal with the incomplete data without compromising the credibility of our findings for certain pattern. And finally, we need to come up with easy and creative ways to uncover the underlying pattern of the data, as well as to communicate our findings with the stakeholder -- parents of newborn children.

We will conduct additional exploratory analysis on the selected features using scatterplots to reveal unseen trends.  We will apply statistical models on these trends to model particularly interesting activities.  Features that exhibit intriguing behavior will be pursued further in a predictive analysis.

We will try identifying predictive trends by fitting various types of models to our data.  We will pursue using a Bayesian model with past research to influence our prior (i.e. determine how much each parental activity weighs in the prior)1. We will also look for predictive trends by finding models that express relationships between different parental activities and academic performance outcomes. (We will follow up with Greg on strategies for pursuing this.)

The major challenge for our project is that we do not know how the questionnaires and surveys used to collect data are designed. So we could be biased when deciding what survey questions to include and how much does each question weigh in the conducting the analysis. We are planning to talk to the designers of the survey and questionnaire to better understand their structure and solve this challenge. 

## Section 3: Logistics
### Deadlines
|Deadline|Task|Responsible Member|
| ------------- | ------------- |------------- |
|Milestone 1: Develop Project Scope|
|11/14|Develop Project Proposal|Everyone|
|Milestone 2: Collect Datasets|
|10/25|Reach out to Princeton Professors for data access|Jared|
|11/1|Identify desired variables|Everyone|
|11/6|Identify alternative datasets|Yuxing|
|11/9|Identify past research|Grant|
|Milestone 3: Prepare Datasets|
|11/15|Compile all datasets together|Jared|
|11/20|Create sub-dataset using only desired variables|Grant|
|Milestone 4:  Model and Analyze Data|
|11/25|Consult Greg about Bayesian models|Everyone|
|11/27|Fit data to a model|Everyone|
|11/27|Iterate over model design and choice|Everyone|
|Milestone 5: Develop Artifacts|
|12/1|Design poster and brochure, digital copy|Yuxing|
|12/1|Develop a report on rmarkdown html document|Grant|
|12/3|Present artifact to a parent and gather feedback|Jared|
|12/3|Synthesize final results|Everyone|
|Milestone 6: Deliver Artifacts|
|12/4|Deliver presentation on findings|Everyone|
|12/8|Deliver artifacts|Everyone|

### Roles
|Member|Role |Responsibilities|
| ------------- | ------------- | ------------- |
|Jared Praino|Data Scientist; Public Outreach Director|Accessing data, model data; interpreting data analysis; collect artifact feedback|
|Yuxing Wu|Data Scientist; Creative Director|Find related research, model data; interpret data analysis; design artifacts|
|Grant Evans|Data Scientist; Pattern Analyst|Cleaning and filter data; model data; Identify and finding trends or patterns|

### Risks
|Risks|Mitigation Strategy|
| ------------- | ------------- |
|Missing data - denoted by negative numbers in the table.|We will exclude entries where data is missing (yields n > 3,000).|
|Many questions in a single survey are repeated, but answered but a different cohort, despite being the exact same question.|We will reach out to Princeton for clarification, or we will exclude the smaller cohort.|
|Finding survey questions that relate to our research question and properly support our decision context.|Meticulously go through our codebooks to find relevant features. This will take time but is not impossible. Being proactive to save time for analysis.|

References:
1. Isaacs, Julia B. “Starting School at a Disadvantage: The School Readiness of Poor Children .” Center of Children and Families at Brookings, Mar. 2012, pp. 1–22., www.brookings.edu/wp-content/uploads/2016/06/0319_school_disadvantage_isaacs.pdf

2. Khajehpour, Milad, and Sayid Dabbagh Ghazvini. “The Role of Parental Involvement Affect in Children's Academic Performance.” Procedia, Elsevier, 10 June 2011, www.sciencedirect.com/science/article/pii/S1877042811004423.

3. Karberg, Elizabeth, and Natasha Cabrera. “Family Change and Co-Parenting in Resident Couples and Children's Behavioral Problems.” Taylor & Francis, Informa UK Limited, 30 Aug. 2017, www.tandfonline.com/doi/abs/10.1080/13229400.2017.1367714.

4. Turney, Kristin, and Sara McLanahan. “The Academic Consequences of Early Childhood Problem Behaviors ☆.” Social Science Research, vol. 54, Nov. 2015, pp. 131–145., www.sciencedirect.com/science/article/pii/S0049089X15001349.

