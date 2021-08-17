Welcome to the citz-dst-capstone-2021 wiki!

# Content

- [X] Introduction
    - [X] [Business Problem](https://github.com/bcgov/citz-dst-capstone-2021/wiki)
- [X] People
	- **Project Sponsor:** BC Government OCIO - Digital Investment Office
	- **Roles:**
        + **Product Owner:** Shashank Shekhar
        + **Project Stakeholders:** Ministry Submitters, Finance Analysts, Executives/Decision Makers, Site Admin/Tool Admin
        + **Front Dev Team:** Samara Flueck & Sunghwan Park
        + **Back Dev Team:** Sunghwan Park
        + **Dev Ops:** Poornima Sivanand & Sunghwan Park
        ![Organization Chart](https://github.com/bcgov/citz-dst-capstone-2021/blob/main/app/docs/diagrams/organization-chart.jpg?raw=true)
- [X] [Requirements](https://github.com/bcgov/citz-dst-capstone-2021/blob/main/app/docs/projectPortfolio/reportsSubmitted/Team%20RDSI%20-%20Products%20Requirement%20Document.pdf)
- [X] Design & Architecture
    - [X] [Interviews](https://github.com/bcgov/citz-dst-capstone-2021/wiki/User-Research#interview-notes)
    - [X] [Personas](https://github.com/bcgov/citz-dst-capstone-2021/wiki/User-Research#personas)
    - [x] [Journeys](https://github.com/bcgov/citz-dst-capstone-2021/wiki/User-Journeys#finance-analyst-reviews-single-report)
    - [X] [Wireframes](https://github.com/bcgov/citz-dst-capstone-2021/wiki/Wireframes)
    - [X] [Security](https://github.com/bcgov/citz-dst-capstone-2021/blob/main/app/docs/diagrams/actions-vs-roles-diagram.jpg?raw=true)
    - [X] [Data Model](https://dbdiagram.io/d/60d132d20c1ff875fcd5d83b)
    - [X] [Architectural Decision Log](https://github.com/bcgov/citz-dst-capstone-2021/wiki/Architectural-Decision-Log)
- [X] [User Processes](https://github.com/bcgov/citz-dst-capstone-2021/wiki/User-Processes)
- [X] Solution Architecture
    - [X] [Diagram](https://github.com/bcgov/citz-dst-capstone-2021/blob/main/app/docs/diagrams/solution-architecture.jpg?raw=true)
    - [X] [Front-end Dependencies](https://github.com/bcgov/citz-dst-capstone-2021/blob/main/app/client/package-lock.json)
    - [X] [API Server Dependencies](https://github.com/bcgov/citz-dst-capstone-2021/blob/main/app/server/package-lock.json)
    - [X] [APIs](https://rdsi-server.adccd1-prod.apps.silver.devops.gov.bc.ca/api-docs/)
    - [X] [Installation](https://github.com/bcgov/citz-dst-capstone-2021/wiki/How-to-install-RDSI)
    - [X] [Deployment](https://github.com/bcgov/citz-dst-capstone-2021/wiki/Deployment-Process)
    - [X] [MongoDB Backup and Restore](https://github.com/bcgov/citz-dst-capstone-2021/wiki/RDSI-Database-on-MongoDB)
    - [X] [Style Guides](https://github.com/bcgov/citz-dst-capstone-2021/blob/main/app/docs/style-guides.md)
    - [ ] TODO: Code Review Checklist
- [X] [Project Portfolio](https://github.com/bcgov/citz-dst-capstone-2021/tree/main/app/docs/projectPortfolio)
    - [X] [Project Charter](https://github.com/bcgov/citz-dst-capstone-2021/blob/main/app/docs/projectPortfolio/reportsSubmitted/Team%20RDSI%20-%20Project%20Charter.pdf)
    - [X] [Status Report](https://github.com/bcgov/citz-dst-capstone-2021/blob/main/app/docs/projectPortfolio/reportsSubmitted/Team%20RDSI%20-%20Written%20Progress%20Report.pdf)
    - [X] [Products Requirement Document](https://github.com/bcgov/citz-dst-capstone-2021/blob/main/app/docs/projectPortfolio/reportsSubmitted/Team%20RDSI%20-%20Products%20Requirement%20Document.pdf)
    - [X] [Final Report](https://github.com/bcgov/citz-dst-capstone-2021/blob/main/app/docs/projectPortfolio/reportsSubmitted/Team%20RDSI%20-%20Final%20Report.pdf)
    - [X] [Final Presentation Slides](https://github.com/bcgov/citz-dst-capstone-2021/blob/main/app/docs/projectPortfolio/presentationDecks/Team%20RDSI%20-%20Final%20Presentation.pdf)
    - [X] [Weekly Status Reports](https://github.com/bcgov/citz-dst-capstone-2021/tree/main/app/docs/projectPortfolio/weeklyReports)
    - [X] [Meeting Notes](https://github.com/bcgov/citz-dst-capstone-2021/tree/main/app/docs/projectPortfolio/meetingNotes)
- [X] [Recommendations/Lessons Learned](https://github.com/bcgov/citz-dst-capstone-2021/wiki/Limitations-and-Recommendations)

# The Business Problem

## Summary

The Digital Investment Office reports to the Office of the Chief Information Officer and manages funding for capital investments products that aim to improve digital services for British Columbians. Ministries that are awarded funding must submit quarterly reports detailing their project’s performance. The current manual process involves filling out spreadsheets and submitting those reports via email. This process is time consuming and results in data that is difficult to quantify and analyze due to its subjective nature.

The current reporting process supports the waterfall method best and does not adapt well to agile projects. Many agile teams find the traditional reporting methods are not ideal for getting an accurate snapshot of how a project is performing.

There is an absence of data captured in the current quarterly reporting process that objectively measures how a project is performing against its expected outcomes. Health of a project is currently measured based on the Ministry Submitter’s interpretation using color statuses. Furthermore, percent complete for a project or milestones is entered based on the Submitter’s interpretation; there is no formula to calculate progress in the existing process.

There is a lack of clear business rules surrounding the current reports and each user interprets fields differently. Many users do not understand why all sections of a report are included and have a narrow focus on their area of understanding. This results in miscommunication and inconsistencies in how reports are filled out. This can also add to the time it takes to submit a report due to a lot of back-and-forth between PMs and Portfolio Managers to finalize details of a report.


## Pain Points:

- Capturing reporting data in excel sheet results in data that is difficult to analyze.
- Time consuming to track if estimated completion dates are changed between reports.
- Lack of objective and measurable data captured in reports that reflect how a project is performing against its expected outcomes.
- Progress for a project is manually determined by the Submitter. Due to this, percent complete of a project has little meaning outside of how far the Submitter feels they are in a project.
- Agile teams find current reporting method does not accurately capture the performance of an Agile project.

