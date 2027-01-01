# Brain Field International: School Performance Dashboard

An interactive Power BI report that brings a school's enrolment, fees, salaries, staffing and results into one place, and turns them into practical recommendations for management.

## Downloads and Links

- [PDF version](school_project.pdf)
- [Video walkthrough (MP4)](School_Dashboard_Walkthrough.mp4)
- [Power BI Service report](https://app.powerbi.com/MobileRedirect.html?Context=share-report&reportPage=1e9e3f3ad062aa82cf2b&action=OpenReport&groupObjectId=cb82ae70-dbcb-476f-ae0e-5de4a8acd9f8&reportObjectId=eca18147-c96f-4679-bdf0-3156fd11a2f9&ctid=82cf5dfe-828d-45cf-8554-1a69aa472bd7&bookmarkGuid=2f1aa25b-1c58-46bd-8848-dee3ccbae523&pbi_source=mobile_ios) (requires a Power BI sign-in with access to the report)
- Power BI file (.pbix): available upon request at [solomonamunde@gmail.com](mailto:solomonamunde@gmail.com)

## Key Insights

- Salaries (₦161M) exceed fees collected (₦153M), leaving an ₦8M shortfall.
- ₦17M, or 10% of the ₦171M billed, is unpaid.
- Collecting all outstanding fees would turn the ₦8M loss into a ₦10M surplus.
- Junior class arms average 21 active students, against about 31 in senior arms.
- In Business Studies, 31% of girls' grades are D or F, against 12% for boys.

## Report Pages

| Page | What it shows |
|---|---|
| Home | Navigation to every section |
| Students | Admissions by year and gender, and students per class arm |
| Classes Overview | Active and transferred students, and fees by class |
| Fees Deficit | Billed, paid and owed amounts, with the monthly trend |
| Salaries | Salary per teacher, net profit and projected profit |
| Teachers | Workload, experience and pay, filtered by subject and class |
| Students Performance | Grades by gender, filtered by class and subject |
| Recommendations | Five actions based on the findings |

## Dashboard Pages

### Home

![Home](screenshots/01-home.png)

### Students

![Students](screenshots/02-students.png)

### Classes Overview

![Classes Overview](screenshots/03-classes-overview.png)

### Fees Deficit

![Fees Deficit](screenshots/04-fees-deficit.png)

### Salaries

![Salaries](screenshots/05-salaries.png)

### Teachers

![Teachers](screenshots/06-teachers.png)

### Students Performance (Business Studies selected)

![Students Performance (Business Studies selected)](screenshots/07-students-performance.png)

### Recommendations

![Recommendations](screenshots/08-recommendations.png)

## Interactivity

Screenshots from the video walkthrough.

### Selecting one class updates admissions and fees

![Selecting one class updates admissions and fees](screenshots/filter-students-by-class.png)

### Selecting JSS2 highlights its students and expected fees

![Selecting JSS2 highlights its students and expected fees](screenshots/filter-classes-jss2.png)

### Selecting one teacher updates the salary and profit cards

![Selecting one teacher updates the salary and profit cards](screenshots/filter-salaries-by-teacher.png)

### Filtering teachers by class

![Filtering teachers by class](screenshots/filter-teachers-by-class.png)

### Filtering grades by class and subject

![Filtering grades by class and subject](screenshots/filter-performance-by-subject.png)

## Skills and Process

**ETL (Power Query)**
- Loaded student, results, transfer, fees, attendance and teacher data
- Used Append to combine separate term tables into one
- Used Merge to join related tables
- Split a combined teacher table into Teachers and Classes for Teachers
- Created supporting tables to simplify querying and calculation

**Data Modelling**
- Built a 9-table model with 8 relationships, centred on Students and Teachers
- Used one-to-many and one-to-one relationships on Student ID and Teacher ID
- Grouped classes into junior and senior levels to compare fees

**DAX**
- Created measures for projected profit and net profit after salaries
- Also created other DAX measures to support the analysis

**Visualisation and Reporting**
- Designed an 8-page interactive report with slicers, cross-filtering and page navigation
- Used KPI cards, bar charts, a line chart, treemap, pie chart, gauge and data bars

## How to View

Open `school_project.pdf` for a static version, or watch the video walkthrough to see the report in use. The Power BI file (.pbix) is available upon request.

## Author

Solomon Gift Amunde

Email: [solomonamunde@gmail.com](mailto:solomonamunde@gmail.com)
