# Section 1: Project Description

The Fragile Families Dataset is a 15-year longitudinal study following nearly 5,000 families.  The purpose of the Fragile Families study was to reveal patterns and trends existing with single parents, that have a significant impact on child well-being through adolescence.  The study was conducted by surveying at key milestones, including birth, year one, three, five, nine, and fifteen.  Children and teachers were interviewed at ages five, nine, and fifteen.  Parents were interviewed at every milestone.  Questions in the survey covered a broad range of topics, including general living conditions, demographics, general well-being, school performance, attitudes, and relationships in the family experiences.  Data from the fifteen year study will be omitted from this project (it will be released in early 2018).

Our decision context lies within influencing or persuading parents’ behaviors in order to improve their child’s school performance. The goal of our analysis is to give parents information on how they can help their children improve academically. 

Our analysis is aimed at helping parents identify whether their behaviors are positively or negatively impacting their child’s academic performance. Many parents around the country struggle with their children performing poorly in school and turn to the internet to try and find proven or recommended techniques to remedy the situation. We will advise parents on how to change their behavior to help improve their child’s learning. Parents will find our information useful because it is in their best interest to give their child a quality education and set them up for success later in life.

The analysis of comparing parenting behavior on child performance in school, based on the Fragile Families dataset and paired with visualizations, will become available information in the public domain. The final deliverable for this project is to give parents another resource they can refer to when trying to answer questions about how they can change their daily life to help improve their child’s performance in school. The questions we will need to answer to reach our final analysis are: 


* What parental behaviors correlate to the child’s school performance? 
* What classifies as good or bad performance in school? 
* What classifies a behavior as good or bad? 
* How do we measure the impact of certain behaviors compared to others? 

The answers to these questions will drive the study, and lead to the deliverable that we expect to become public information.


# Section 2: Technical Description

The format of our final product would be an HTML page showcasing a report of our findings. We will use data visualizations to display our reports, hopefully revealing patterns or trends describing the impact certain parenting behaviors have on a child’s performance in school. 

Some data collection and management challenges we may face are filtering the relevant survey data from the huge dataset, and mapping the participants’ responses that are labeled by codes to the unique answers. What are the columns in the dataset that we can select to generate a subset of the data for our study? We will need to read over the codebook and documentations, then identify/summarize which factors can be assigned to parenting behavior and child performance in school.

For this project, we need to learn data wrangling, data cleaning and data visualization. We need to learn skills to clean up the responses that are skipped or left out in the survey, and figure out a smart way to deal with the incomplete data without compromising the credibility of our findings for certain pattern. And finally, we need to come up with easy and creative ways to uncover the underlying pattern of the data, as well as to communicate our findings with the stakeholder -- parents.

We will be using scatterplots to display the data.  If we find interesting patterns in the data, we will continue to pursue applying a statistical model to the data. For each potential variable that affects our dependent variable (school performance) we will have 4 models to fit (married couples, single mom, single dad, all). 

The major challenge for our project is that we do not know how the questionnaires and surveys used to collect data are designed. So we could be biased when deciding what survey questions to include and how much does each question weigh in the conducting the analysis. We are planning to talk to the designers of the survey and questionnaire to better understand their structure and solve this challenge. 
	

# Section 3: Logistics

Steps

* Read through each codebook and find interesting questions related to the research question
* * Record the question ID and question in an excel sheet
* * Record the response key in an excel sheet
* Define what variables we want to compare in the dataset.
* * Use R to wrangle the data and display characteristics we are interested in
* * Generate a subset of the dataset
* Create visualizations of the data
* * Apply statistical models to the data
* Iterate on visualizations
* * Refine relationships between data being analyzed
* * Make pretty looking graphs

Each team member will be responsible for going through a set of Codebooks to find relevant questions to our decision context. Once these columns are found, we will work together to create a sub dataset that is easier to digest. For the majority of the time, we will be doing this project together, meeting multiple times per week in person to deliberate and pair program visualizations and writing analyses. If time comes to split work that will be done on our own, those decisions will be made together in person or online when necessary. We expect our process to be highly iterative and to run into challenges frequently, and will assist each other when needed and promote other members to play to their strengths.

Risks

* There is a lot of missing data (denoted by -6 or -9 in the table)
* * Answering some questions may be difficult if we filter out too many respondents for missing data
* Many questions seem to be interrelated - similar sounding questions that depend upon which questions were answered first.
* * We may have to find certain survey questions and bin them together to increase our respondents count after filtering.
* Finding survey questions that relate to our research question and properly support our decision context can be difficult.
* * We will have to search through each codebook and identify questions, using key words. This will require some creativity finding those keywords and finding those questions, and also discussion between group members of the relevance of a survey question.

