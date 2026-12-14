# Student Job Board – Application Data Analysis

## Project Overview

This project analyses student job application data collected between **July and September 2026**. The main goal is to understand how students apply for jobs, which sources generate more hires, and what factors influence shortlisting and company response times.

The analysis is based on a synthetic dataset containing approximately 1,200 application records.

## Objectives

The project focuses on answering three business questions:

1. **Hiring Sources:** Which application source generates the most hires per 100 applications? Does this vary across job categories?
2. **Application Completion:** Are applicants who complete all four application steps more likely to get shortlisted?
3. **Company Response Time:** Do applicants applying for paid positions receive faster responses than those applying for unpaid positions?

## Tools & Technologies

- Python
- Pandas – Data cleaning and manipulation
- NumPy – Numerical calculations
- Matplotlib – Data visualization
- Excel – Data analysis and reporting
- Jupyter Notebook – Analysis environment

## Dataset Information

The dataset contains one row per job application and includes:

- Application ID and application date
- Job role category
- Work mode (Remote, Hybrid, On-site)
- Monthly stipend
- Application source
- Number of completed application steps
- Shortlisting, interview and hiring status
- Days taken by the company to send the first reply

## Data Cleaning

Before starting the analysis, I performed basic data cleaning:

- Identified and removed 6 duplicate application records.
- Standardized text values and categories.
- Handled 15 missing source values by marking them as unknown.
- Preserved blank response-time values as no reply yet.
- Checked the dataset for consistency before calculating results.

I avoided filling missing information with assumed values.

## Key Findings

### 1. Hiring Performance by Source

Referral was the strongest source overall, generating **10.74 hires per 100 applications**.

However, the best-performing source varied across job categories. This indicates that one recruitment source may not work equally well for every role.

### 2. Application Completion and Shortlisting

| Application group | Shortlisting rate |
|---|---:|
| Completed all 4 steps | 48.39% |
| Completed 0–3 steps | 9.28% |

Applicants completing all four steps had a substantially higher shortlisting rate.

### 3. Paid vs Unpaid Job Responses

| Metric | Paid roles | Unpaid roles |
|---|---:|---:|
| Average reply time | 3.22 days | 7.63 days |
| No-reply rate | 13.08% | 29.61% |

Paid positions received faster responses, while unpaid positions had a higher percentage of applicants who had not received a reply.

## Data Visualization

The following chart compares shortlisting rates based on application completion.

![Shortlisting Rate by Application Steps](shortlisting_by_steps.png)

## Recommendations

Based on the analysis, I recommend:

- Focusing on referral-based hiring opportunities where they perform well.
- Reviewing the application process to understand why applicants do not complete all four steps.
- Encouraging companies to improve response times, particularly for unpaid positions.
- Monitoring hiring performance separately for each job category.

## Project Structure

```text
Student-Job-Board-Analysis/
│
├── job-board-applications.csv
├── cleaned_applications.csv
├── analysis.ipynb
├── analysis_tables.xlsx
├── shortlisting_by_steps.png
├── manager_note.txt
└── README.md
```

## Limitations

- The dataset is synthetic and does not represent actual recruitment activity.
- Some records contain missing information.
- Certain job categories have relatively few hires, so their hiring rates should be interpreted carefully.
- The analysis identifies relationships, not proof of cause and effect.

## Conclusion

This analysis helped identify differences in hiring performance across application sources, the relationship between application completion and shortlisting, and differences in company response times for paid and unpaid roles.

It demonstrates how data cleaning, exploratory data analysis and visualization can turn raw application records into useful business insights.

---

**AI Assistance Disclosure:** AI tools were used to assist with parts of the Python analysis, data visualization and report drafting. The generated outputs were reviewed against the supplied dataset.
