# Personas
- [Ministry Submitter](#ministry-submitter)
- [DIO Finance Analyst](#finance-analyst)
- [DIO Data Analyst](#data-analyst)
- [Executive/Decision Maker](#executive)
- [Site Admin](#site-admin)

## Ministry Submitter

## Finance Analyst

## Data Analyst

## Executive

## Site Admin

# Interview Notes

## Finance Analyst Interview Notes:
### 2021-04-28: Quarterly Reports
* Quarterly basis status reports; glimpse into each of the projects and used to track health of funding. These reports are used to see if they are on track or if there are any issues preventing them from fully utilizing their funding.
* It can also highlight why there is a variation between what they say they will spend and what authority they give to spend.
* It is used as a financial document more than a technical document. Project tracking fields are to provide context about the project and its financial health.
* This report also gives a sense of where they are in their business case objectives and milestones progress.
* Each report is summarized by ministry and is provided to directors to have those discussions with various ministry clients.
* Example provided in this meeting is a typical quarterly report (there are some bad ones)
* Comments are important. They give further insight into a project to explain why a milestone is delayed or if any statuses are yellow/red.
* Financial Section:
  * The current fiscal year section (Line 24 in the example report) deals with everything with the project financials within the current fiscal year. This shows how much they’ve spent this year.
  * JV (journal Voucher) is an invoice for said work done and gov gives funds in return. 1.5 million is what was agreed, 924k receipt, but we still expect the full 1.5 million will be spent within the current fiscal year.
  * Bottom section (overall project information section) shows the funding for the entire life of the project, such as: how much they’ve spent to date, how much they plan to spend this year, and how much in remaining fiscal years.
  * Variance to budget in bottom section is estimated total cost vs total budget allowed.
  * Not over time axis (how long the entire project is), is this important to know?
* When summarizing reports by ministry, one project’s budget cannot offset another project’s budget, even if they are within the same ministry.
* Spend trends? Is this something we want to investigate?
* Probably not a way to address money matters and future decision making.
* Color coding issue (manually filled with comments) result in mismatch codes to status.
  * Comments should be carried forward from previous reports
* Key milestone status. If they don’t achieve it in due course of time they change the planned finish date.
  * Need to see if a project team has gone rogue
* DIO receives approx. 94 reports each quarter
* Percentage complete is critical, but people are too subjective.
* Submission of the document itself is currently via email and Finance Analyst has to chase offices for particular projects. How can we fix this? There are too many emails and phone calls.
* 3 weeks before due, emails are sent out to ministry partners to get said reports submitted. They all have a copy of the template. Other ministry stakeholders seem to have their own calendar that they use as well.
* There are situations where dates of completion change.
  * How do we check that they are not changing dates on their own
* Needs and deliverables are specific to each project, so it’s unfair to compare a project to other projects. Projects are instead compared to themselves in previous quarters.
* Same mindset to financing as the point above.
* Data that isn’t captured that we would like to?
  * We don’t capture how many years total a project is, how many are left, and how many are completed.
    * There is currently a narrow focus on current fiscal year
  * How much more data does the board want from an individual project level than a holistic level?
  * These forms put into use back in 2017 (added a few more columns, but no columns taken away)
* Appetite to see fancy charts? Yes, execs like charts and information that is quick and easy to interpret.
* Transparency model for digital spending like in Australia and New Zealand, project management, funding, tracking.
* Decision makers prefer charts over numbers.
* Primary audience for summaries? Directors, they use these as talking points.
  * Only if a project goes bad that it is used beyond talking points
  * under/over spending is brought to the attention of superiors 3-4 times a year.
* Why have other systems not been adopted?
  * Lack of capacity to explore and learn other options
  * Reliance on reports has increased
  * 2015-2016 copperleaf onboard: in due course of time the financial aspect would be utilized from copperleaf, decision makers did not know that BC Gov is the only IT client. Designed from a non-agile model.
  * C55 was used as a repository for project tracking, but people rarely update and maintain.

### 2021-05-12: Further Quarterly Report Questions
* Why are there two versions of reports only for the Q3 like Q3a and Q3b?
  * Timing depending on which board needs information. Q3a deals with the financials and goes to the treasury board. This is the holder of gov’t funds. Q3b is the “actual” report close with updated project information to go along with the updated financial information.
* Are we expecting a rich text editor for the comment section?
  * All we need to worry about right now is that the data type is text. Going forward we can investigate this part, but it is important that data can be easily extracted into a CSV from the database.
* Is it allowed to add a new milestone or objective? Some reports have a few new milestones.
  * Yes, milestones change and are added as a project progresses. What’s important is that these changes are trackable.
* For a one-year project, should 'current fy full year forecasted spend' be equal to 'estimated total cost'? The Pill Press project has two different 'variance to budget' values on the Q3a report.
  * It was originally planned as a 1 year project, but it was delayed and went past that. Need to make sure the solution supports projects that get delayed and take unexpected paths (within reason).
* It appears that statuses such as "not started" and "complete" need to be defined. There are inconsistencies between completion % and statuses in these reports, is this assumption correct?
  * Yes, this assumption is correct.
* Is it reasonable to apply some rules to determine the overall status based on scope, budget, other, and schedule status?
  * Yes, this is something that is being looked into on Shashank’s side with regards to KPIs. These will help make projects easier to measure and is something they are implementing with new projects.

### 2021-05-20: Quarterly Report Summary Process
#### Quarterly Report Summary
1. Our understanding is the summarization process goes like this:
   a. Quarterly report for project is received.
   b. Report is reviewed as an individual document for any areas of concern such as overall status, milestone statuses, and variance to budget.
   c. Report is then compared to previous reports from project to screen for data inconsistencies or un-tracked changes (such as milestone dates).
   d. Report information is entered into summary status report.
   e. Information from summary status report is aggregated into a per ministry breakdown of funding allocation, approved changes, forecast, etc.
   f. This overview is confirmed to be correct by Finance Analyst and Shashank
2. The Q4 report summary does not have data filled out towards the bottom of the spreadsheet. Is this due to it currently being in progress?
  * Yes
3. When a ministry’s spend is under budget the summary sheet highlights it as red while over spend is left black. Does this indicate that a project under budget is a higher concern than an over budget project?
  * Yes and No. This is primarily a formatting choice to be able to easily pick out if a project is under budget vs over budget. There is nothing that can be done about under spending in Q4
4. While it is our understanding that one project in a ministry cannot offset the budget of another project. However, there is a summary of spending for each ministry which shows how a ministry’s budget and spending overall. When summarizing ministry funding, is there a benefit to showing how many projects are over/under budget?
  * Yes. This can be used to pinpoint a discussion with executive directors.
5. When a project’s spend is over/under budget, are there specific variance thresholds that signify varying levels of concern?
  * Yes, and this variance is usually measured in dollars not %. Generally if a project is over/under by 50k is when there is cause for concern. Small projects may use the % variance to flag a project if it has a small budget.
6. How long does the summarization process take per project roughly?
  * 30-40 min (15-20 for current Finance Analyst due to experience) per project if there is nothing to follow up on. It can vary due to amount of detail in a report
7. Our assumption is one of the more time consuming portions of summarizing a report is distilling the comments in a report. Is this correct?
  * Yes, this is due to the free form nature of these fields. No set in stone structure but the type of information to include in report comments is usually hashed out during the project approval phase. This is an area where we can investigate methods of improvement
8. Currently, milestones and dates are manually cross referenced between reports to ensure they haven’t been changed. Are there any other fields that you have to check for consistency between reports as well?
  * Generally it is milestone dates and color grading statuses that are cross referenced regularly. Other fields may be investigated, but that is on a case-per-case basis. If a project status goes from green to red, that indicates a major concern or issue needs to be addressed.
9. What fields do you focus on in a project’s quarterly report to identify if it needs to be flagged for follow up?
  * Start with the overall project status, then look at business case objectives and milestones. Other fields to focus on are decided on a per project basis.
10. What is your role when a project’s report requires follow up?
  * Finance Analyst is the one primarily responsible for all follow up emails, phone calls, and general investigation.
11. To clarify our understanding of roles, each project’s ministry has a finance team/lead that is responsible for tracking finance data and entering that into quarterly reports. Is this generally accurate?
  * Yes
12. On “sheet 1” of the report summaries, is the variance % before or after approved changes are applied?
  * After changes are applied.

#### Review the current reporting process
1. Who is a drafter who actually creates a report initially?
* Ideally the project manager. The finance team/lead can fill out the financial section of the report, but the rest is usually the project manager.
2. The project manager could be a drafter?
* That is correct, the project manager is the ideal drafter.
3. Can the drafter change over the project period?
* Drafters can change as well as project managers, but this is an uncommon event.
4. Does the drafter fill some fields of financials or does the financial lead fill all fields? If the drafter does some, which fields?
* Financial lead will fill out the financial section in many cases while the drafter (usually the PM) fills out the rest of the report.
5. Is there a need to edit a submitted report?
* Yes, if the financials are inconsistent. After investigation as to why the financials don’t line up, a new report can be submitted with adjusted values in the finance section.
6. Is there a dependency between the project manager’s review and financial lead’s data input?
* No, each project usually has a designated single point of contact.
7. Is it reasonable to disallow deleting the milestone in the previous reports?
* Yes. Instead of deletion if a milestone no longer exists it should have some sort of status or flag like “no longer needed”
8. Is it reasonable to assume that objectives are fixed except status and comments?
* Primary objectives shouldn’t change, but sometimes they are expanded on or new objectives can be added.
10. Is it ok to disallow editing the completed milestones?
* Yes (this was answered with some hesitancy, so we may want to confirm this answer)
11. After a report has been submitted, who is supposed to view it?
* DIO Finance Analyst; they are the first and last point of contact for a submitted report.

### 2021-06-29

#### Odd one-off questions:
* Ability to comment in a free form field for financial data would be beneficial for Submitter - Finance Analyst communication.
* Could display summary sheet using expanding list/accordion component like with project list view.

#### Individual Quarterly Reports:
* Current fiscal year actuals are just a sum of sitting in ministry and JV'd to OCIO

#### Summary Report:
* Q1, Q2, and Q3 ministry summaries look similar and fields can likely be standardized.
* Q4 ministry summaries can differ from the previous ones due to what the execs would want to see and it being the report that closes the fiscal year out.
* Top table on the ministry summary sheet is a pivot table that pulls all of the values from the Quarterly Summary sheet to summarize it by ministry.
* Duplicate charts on the Q3b summary example are just because one director wanted it ordered one way and another wanted it to be alphabetical.
  * Finance Analyst says that everyone has mostly agreed on alphabetical ordering. Since we are using a database further options for ordering data and summaries are available to pursue as features in the future.
  * There is no current standard for how to summarize data for ministries and what information to include. Most of what is included is based on what Finance Analyst thinks the directors might need; we have some freedom here to create our ministry summary views.
* CR tracker is used for variance; if there is enough of a variance the project is entered into the tracker. This is a true/false column.
* Fields to prioritize in summary sheet (the one that shows each project, not the ministry summary) are anything to do with budget & spend. The QR notes can be a couple of actions away.
