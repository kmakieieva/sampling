# Assignment: Questionnaire Design and Sample Evaluation

## Requirements

The goal of this assignment is to practice developing and evaluating sampling materials.

### Part A - Survey Design:

Select one of the scenarios below and design a survey to meet the need(s) outlined in the prompt.

1.	In two to three sentences, describe the purpose of your survey
2.	Describe your target population, sampling frame, sampling units, and overall sampling strategy.
3.	Write a 5-10 question survey to address your chosen scenario below.

##### Scenarios
1.	You work in the Human Resources Department at a large tech company. Over the past few months, the company has been experiencing a high turnover rate across many of its departments, specifically within the entry- and lower-level positions. The company wishes to understand why this turnover is happening, and what changes need to occur to improve employee satisfaction.
2.	You work for a Canadian national political party during a federal election. Throughout the campaign period, your party has seen relatively high approval ratings, but an opposing party is also polling favorably and may still have a chance to win the election. You are one month away from the election and you want to understand what voters want from your party and its leader in order to maintain your lead and eventually win the election.
3.	You are a student researcher in the sociology department at the University of Toronto. You are working on a research project that concerns the relationship between music taste and age. This involves both comparisons between different people of different ages and comparisons of the same individual at different ages during their lifetime. You wish to understand to what extent age influences music taste, specifically as it relates to perceptions of popular music. Your results will be written into an academic paper that you hope to publish.

### Part B - Survey Evaluation:

For the **Canadian General Social Survey on Giving, Volunteering, and Participating, 2018 (cycle 33)**, conducted by Statistics Canada find any and all available documentation for the data gathered and identify and describe the survey features indicated below.

1. Sample type
2. Sample size
3. Target population
4. Sampling frame
5. Survey mode(s) 
6. Timeline
7. Response rate
8. Weights
9. Data processing
10. Cleaning, imputation, etc
11. Sources of error
12. Limitations, known biases, etc
13. Link to documentation and any additional sources used


# Your Changes

## Part A - Survey Design: 

The number of your chosen topic: `#`

Describe the purpose of your survey:
```
The purpose of this study is to identify the main causes of high turnover among entry-level and junior employees. The findings will help develop strategies to improve working conditions and retention to increase employee satisfaction and reduce voluntary resignations.
```

Describe your target population, sampling frame, sampling units, and observational units:
```
Target Population: All current entry- and lower-level employees of the company, as well as those who voluntarily left these positions within the past 12 months.
Sample Population: A list of all current employees in entry/lower positions (from HR records) combined with contact information for employees who have voluntarily left the company in the past year.
Sampling Units: Individual employees selected from HR data (both current and former employees).
Unit of Observation: Each employee who completed the survey. 
```

Your 5-10 question survey:
```
How satisfied were/are you with your overall experience at the company? (Scale: Very satisfied - Very dissatisfied)
How clear were the expectations and responsibilities of your role?  (Scale: Very clear – Very unclear)
Do you feel you have enough opportunities for professional development and career growth within the company?(Scale: Strongly agree - Strongly disagree)
How would you rate your overall compensation (base pay, benefits, and incentives) compared to your workload? (Scale: Excellent - Poor)
How often do you experience work-related stress that affects your well-being? (Scale: Very often - Never)
```

## Part B - Survey Evaluation:

Identify and describe survey features:

```
Sample type: Cross-sectional probability sample.
Sample size: Approximately 50,000 sampled units, with about 24,000 completed questionnaires.
Target population: All persons aged 15 and older living in the ten Canadian provinces, excluding full-time residents of institutions.
Sampling frame: Combined landline and mobile phone numbers linked to Statistics Canada's housing data cover households in the provinces.
Survey mode(s): Computer-assisted telephone interviewing and electronic questionnaire.
Timeline: Conducted from September 4 to December 28, 2018,
Response rate: Overall response rate of 41.9%.
Weights: Person-level weights (WGHT_PER) and bootstrap weights adjust for probability of selection, non-response, and volunteer sub-sampling.
Data processing: Automated and manual error detection using SSPE utilities with CATI edits, consistency checks, and flow validation.
Cleaning, imputation, etc: In nine steps, imputation was performed using donor and mean values ​​to fill in missing data, and associated tax records supplemented the income variables.
Sources of error: Sampling error (addressed by bootstrap variance estimation) and non-sampling errors including coverage, non-response, response, and processing errors.
Limitations, known biases, etc: Excludes households without telephones, potential non-response bias, and small residual coverage errors.
Link to documentation and any additional sources used: https://www23.statcan.gc.ca/imdb/p2SV.pl?Function=getSurvey&Id=796234
```

## Rubric

-	All required components are present and complete **Complete / Incomplete**
-	Choice of sampling strategy for Part A is justified and related to survey purpose **Complete / Incomplete**
-	Information for Part B is complete and correct **Complete / Incomplete**

## Submission Information

🚨 **Please review our [Assignment Submission Guide](https://github.com/UofT-DSI/onboarding/blob/main/onboarding_documents/submissions.md)** 🚨 for detailed instructions on how to format, branch, and submit your work. Following these guidelines is crucial for your submissions to be evaluated correctly.

### Submission Parameters:
* Submission Due Date: `23:59 - 09 February 2026`
* The branch name for your repo should be: `assignment-2`
* What to submit for this assignment:
    * This markdown file (a2_survey_design_and_evaluation.md) should be populated and should be the only change in your pull request.
* What the pull request link should look like for this assignment: `https://github.com/<your_github_username>/sampling/pull/<pr_id>`
    * Open a private window in your browser. Copy and paste the link to your pull request into the address bar. Make sure you can see your pull request properly. This helps the technical facilitator and learning support staff review your submission easily.

Checklist:
- [ ] Create a branch called `assignment-2`.
- [ ] Ensure that the repository is public.
- [ ] Review [the PR description guidelines](https://github.com/UofT-DSI/onboarding/blob/main/onboarding_documents/submissions.md#guidelines-for-pull-request-descriptions) and adhere to them.
- [ ] Verify that the link is accessible in a private browser window.

If you encounter any difficulties or have questions, please don't hesitate to reach out to our team via the help channel in Slack. Our Technical Facilitators and Learning Support staff are here to help you navigate any challenges.
