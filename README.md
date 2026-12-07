# 🏨 Hotel Reservation Analysis & Dashboard | Power BI

![Power BI](https://img.shields.io/badge/Power%20BI-Business%20Intelligence-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Power Query](https://img.shields.io/badge/Power%20Query-Data%20Transformation-5E5E5E?style=for-the-badge)
![DAX](https://img.shields.io/badge/DAX-Data%20Analysis-0078D4?style=for-the-badge)
![Data Analytics](https://img.shields.io/badge/Data%20Analytics-Data%20Driven%20Insights-1572B6?style=for-the-badge)
![Dashboard](https://img.shields.io/badge/Interactive-Dashboard-success?style=for-the-badge)

**Key Skills:** Microsoft Power BI | Power Query | DAX | Data Cleaning | Data Transformation | Data Modeling | KPI Development | Data Visualization | Hotel Reservation Analytics | Business Intelligence | Dashboard Design | Business Insights

---

## 📌 Project Overview

This repository contains my **Hotel Reservation Analysis and Power BI Dashboard Project**, completed as part of the **Innomatics Research Labs Coaching Program**.

The project focuses on analyzing hotel reservation data and presenting meaningful information through interactive Power BI dashboards.

The goal is to transform reservation-related data into visual reports that help understand hotel booking performance, guest behavior, stay patterns, booking value, and staff-related performance.

The repository includes:
- Power BI dashboard files (`.pbix`).
- Hotel reservation datasets.
- Project documentation.
- Dashboard presentation material.
- Dashboard walkthrough and explanation videos.
- Supporting dashboard screenshots.

## 🎯 Project Objectives

- Analyze hotel reservation and booking information.
- Understand guest and stay performance.
- Evaluate booking value and average length of stay.
- Explore hotel staff and booking performance.
- Develop meaningful KPIs for business monitoring.
- Create interactive Power BI dashboards.
- Present analytical findings through visual storytelling.
- Practice end-to-end Business Intelligence development.

## 📊 Dashboard Overview

The project repository includes dashboard walkthrough materials covering the following analytical areas.

### 1. Hotel Executive Dashboard

<text color="secondary" size="xs">Focus: Overall hotel performance and management-level insights</text>

This dashboard area presents an executive view of hotel reservation performance.

**Analytical focus:**
- Overall reservation performance.
- Booking value.
- Guest and stay performance.
- Important business KPIs.
- Performance trends and comparisons.

**Business purpose:** Help management understand hotel performance through summarized metrics and visual reports.

### 2. Guest and Stay Performance Dashboard

<text color="secondary" size="xs">Focus: Guest behavior and stay-related analysis</text>

This dashboard area focuses on understanding guest reservations and stay patterns.

**Analytical focus:**
- Guest reservation patterns.
- Average length of stay.
- Stay-related performance.
- Booking trends.
- Guest-related comparisons.

**Business purpose:** Understand reservation behavior and stay patterns to support better hotel service and planning decisions.

### 3. Hotel Staff and Booking Performance Dashboard

<text color="secondary" size="xs">Focus: Staff-related and booking performance</text>

This dashboard area focuses on hotel staff and reservation-related performance.

**Analytical focus:**
- Staff performance.
- Booking-related activity.
- Reservation comparisons.
- Performance indicators.
- Operational reporting.

**Business purpose:** Provide visibility into booking operations and staff-related performance.

*Note: These dashboard areas are based on the dashboard documentation and video filenames available in the repository. Exact visual-level KPIs and chart configurations should be read from the PBIX files.*

## 📈 Important Metrics

The repository includes supporting dashboard screenshots for metrics such as **Average Length of Stay** and **Booking Value**.

Some useful hotel reservation metrics and their general interpretations are:

| Metric | Description |
|---|---|
| Total Reservations | Total number of recorded bookings |
| Booking Value | Monetary value associated with reservations |
| Average Length of Stay | Average duration of guest stays |
| Guest Performance | Analysis of guest-related booking activity |
| Staff Performance | Analysis of staff-related operational activity |
| Booking Trends | Changes in reservations over time |

### Example KPI Calculations

The following are common analytical definitions for hotel reservation dashboards. Actual DAX formulas depend on the column names and data model used in the PBIX file.

**1. Total Reservations**

```dax
Total Reservations =
COUNTROWS('Hotel Reservations')
```

**2. Total Booking Value**

```dax
Total Booking Value =
SUM('Hotel Reservations'[Booking Value])
```

**3. Average Length of Stay**

```dax
Average Length of Stay =
AVERAGE('Hotel Reservations'[Length of Stay])
```

**4. Average Booking Value**

```dax
Average Booking Value =
AVERAGE('Hotel Reservations'[Booking Value])
```

## 🛠️ Tools & Technologies

| Tool / Technology | Purpose |
|---|---|
| Microsoft Power BI Desktop | Dashboard development and data visualization |
| Power Query | Data cleaning and transformation |
| DAX | Creating measures and analytical calculations |
| Power BI Data Model | Organizing data and relationships |
| Microsoft Excel / CSV | Working with structured datasets where applicable |
| GitHub | Project documentation and file sharing |

## 🧠 Technical Concepts Explained

### 1. Data Cleaning

Data cleaning is the process of identifying and correcting problems in raw datasets before analysis.

**Common techniques:**
- Removing duplicate records.
- Handling missing values.
- Correcting data types.
- Standardizing column names.
- Removing unnecessary columns.
- Checking inconsistent values.

**Example Power Query M syntax:**

```powerquery
Table.RemoveRowsWithErrors(Source)
```

This example removes rows containing errors from a Power Query table.

### 2. Power Query – Data Transformation

Power Query is used to import, clean, and transform data before loading it into Power BI.

**Common operations:**
- Change data types.
- Rename columns.
- Remove columns.
- Filter rows.
- Replace values.
- Split columns.
- Merge queries.
- Append queries.
- Group data.

**Example M syntax:**

```powerquery
Table.TransformColumnTypes(
    Source,
    {{"Booking Date", type date}}
)
```

### 3. Data Modeling

Data modeling organizes tables and defines relationships between them.

**Important concepts:**
- Primary keys.
- Foreign keys.
- One-to-many relationships.
- Many-to-one relationships.
- Fact tables.
- Dimension tables.
- Star schema.

A well-organized data model helps create accurate calculations and efficient reports.

### 4. DAX – Data Analysis Expressions

DAX is the formula language used in Power BI for creating calculated columns, measures, and analytical expressions.

**Common DAX functions:**

| Function | Purpose |
|---|---|
| `SUM()` | Calculates the total |
| `AVERAGE()` | Calculates the average |
| `COUNT()` | Counts numeric values |
| `COUNTROWS()` | Counts table rows |
| `DISTINCTCOUNT()` | Counts unique values |
| `CALCULATE()` | Evaluates an expression under modified filter context |
| `FILTER()` | Returns filtered rows |
| `DIVIDE()` | Performs division safely |
| `IF()` | Applies conditional logic |
| `RELATED()` | Retrieves related table values |

**Example:**

```dax
Total Bookings =
COUNTROWS('Hotel Reservations')
```

### 5. KPI Development

Key Performance Indicators (KPIs) are measurable values used to evaluate business performance.

Hotel reservation analytics can use KPIs to monitor booking activity, booking value, guest stays, and operational performance.

**Benefits:**
- Track business performance.
- Compare performance across periods.
- Identify trends.
- Support management decisions.
- Communicate important results quickly.

### 6. Data Visualization

Data visualization converts analytical results into charts and visual representations.

**Common Power BI visuals:**

| Visual | Purpose |
|---|---|
| Card | Display a single KPI |
| Bar Chart | Compare categories |
| Column Chart | Compare values across groups |
| Line Chart | Analyze trends over time |
| Pie / Donut Chart | Show proportions |
| Table | Display detailed records |
| Matrix | Compare information across multiple dimensions |
| Slicer | Filter dashboard data interactively |

### 7. Interactive Dashboard Design

Interactive dashboards allow users to explore information through filters and visual interactions.

**Common features:**
- Slicers.
- Page navigation.
- Cross-filtering.
- Drill-down.
- Drill-through.
- Tooltips.
- Conditional formatting.

These features help users explore data from different perspectives.

## 🔄 Project Workflow

```text
       Hotel Reservation Dataset
                  |
                  v
          Data Import
                  |
                  v
       Data Cleaning & Preparation
             (Power Query)
                  |
                  v
            Data Modeling
                  |
                  v
          DAX Calculations
                  |
                  v
          KPI Development
                  |
                  v
       Dashboard Development
                  |
                  v
        Visual Analysis
                  |
                  v
        Business Insights
```

## 📂 Repository Structure

The following structure reflects the files and folders visible in the repository.

```text
Innomatics_Research_Labs_Coaching_PowerBI_Projectfiles/
│
├── Datasets/
│
├── Copy - project - Copy - 8 November 2026.mp4
├── Datasets-20260920T095718Z-1-001.zip
│
├── Guest and Stay Performance Dashboard Overview.mp4
├── Hotel Executive Dashboards and Key Insights.mp4
├── Hotel Reservations Analysis with Power BI.mp4
├── Hotel Staff and Booking Performance Dashboard.mp4
│
├── Hotel Project.docx
├── Hotel_Reservation_PowerBI_Project_Documentation.docx
├── PowerBI PROJECT PRESENTATION for LinkedIN.docx
│
├── average length of stay.jpg.jpeg
├── booking value.jpg.jpeg
│
├── clideo-editor-26f777bad2dc4842acf3fdd6c36485fd_uSZRojkY.mp4
├── copy-project-copy-8-november-2026_JvQvXyCN.mp4
│
├── power bi project.pbix
├── project - Copy.pbix
│
└── README.md
```

### 📁 Important Files

| File / Folder | Description |
|---|---|
| `Datasets/` | Folder containing project datasets |
| `Datasets-20260920T095718Z-1-001.zip` | Compressed dataset archive |
| `power bi project.pbix` | Power BI project file |
| `project - Copy.pbix` | Additional Power BI project file |
| `Hotel_Reservation_PowerBI_Project_Documentation.docx` | Detailed project documentation |
| `Hotel Project.docx` | Supporting hotel project document |
| `PowerBI PROJECT PRESENTATION for LinkedIN.docx` | Project presentation material |
| `Guest and Stay Performance Dashboard Overview.mp4` | Guest and stay dashboard walkthrough |
| `Hotel Executive Dashboards and Key Insights.mp4` | Executive dashboard and insights walkthrough |
| `Hotel Reservations Analysis with Power BI.mp4` | Hotel reservation project walkthrough |
| `Hotel Staff and Booking Performance Dashboard.mp4` | Staff and booking dashboard walkthrough |
| `average length of stay.jpg.jpeg` | Supporting KPI screenshot |
| `booking value.jpg.jpeg` | Supporting KPI screenshot |

## ⚙️ How to Open the Project

### Step 1: Clone the Repository

```bash
git clone https://github.com/Bhuvaneshwari244/Innomatics_Research_Labs_Coaching_PowerBI_Projectfiles.git
```

### Step 2: Navigate to the Repository

```bash
cd Innomatics_Research_Labs_Coaching_PowerBI_Projectfiles
```

### Step 3: Open the Dataset

- Navigate to the `Datasets` folder.
- Extract the ZIP archive if you need the compressed dataset files.
- Review the available source data.

### Step 4: Open Power BI Desktop

- Install Microsoft Power BI Desktop.
- Open `power bi project.pbix`.
- Review the report pages, visuals, filters, and data model.
- Refresh the data if the source file paths need to be updated.

### Step 5: Explore the Dashboard

Use the available slicers, filters, and visual interactions to explore the hotel reservation analysis.

## 📚 Learning Outcomes

This project helped strengthen my practical understanding of:

- Power BI Desktop.
- Data cleaning and transformation.
- Power Query.
- DAX calculations and measures.
- Data modeling and relationships.
- KPI development.
- Interactive dashboard design.
- Business data visualization.
- Hotel reservation analysis.
- Analytical storytelling.
- Presenting business insights.

## 🌟 Conclusion

The Hotel Reservation Analysis project provided practical experience in transforming structured data into meaningful business intelligence dashboards.

By exploring guest and stay performance, booking value, hotel executive insights, and staff-related performance, I gained a better understanding of how Power BI can support operational monitoring and data-driven decision-making.

This project strengthened my skills in Power Query, DAX, data modeling, KPI development, and dashboard design.

## 👩‍💻 Author

**Bhuvaneshwari Rebba**

Data Analytics | Business Intelligence | Power BI | SQL | Python

- **GitHub:** [Bhuvaneshwari244](https://github.com/Bhuvaneshwari244)
- **Project Repository:** [Innomatics Research Labs – Power BI Project Files](https://github.com/Bhuvaneshwari244/Innomatics_Research_Labs_Coaching_PowerBI_Projectfiles)

---

⭐ If you find this project useful, feel free to explore the Power BI files, documentation, and dashboard walkthrough videos.

**Thank you to Innomatics Research Labs for providing the opportunity to learn and apply Business Intelligence concepts through practical projects!**
