 # Uber_dashboard
This repository contains an end-to-end Power BI project analyzing Uber trip data. The goal was to identify patterns in ride purposes, peak demand times, and travel efficiency across different geographical hubs.

**Uber Urban Mobility Analysis**\
I’m excited to share my latest project—a deep dive into Uber ride data! Using Power BI, I transformed a raw dataset of trip records into an interactive dashboard that reveals hidden trends in urban mobility, peak demand, and trip efficiency.


**Data Schema & DesignThe**\
      project follows a Flat Schema (Denormalized) approach, optimized for high-performance filtering and rapid visualization.
      
**Key Transformation Steps:**\
    Temporal Normalization: Converted raw start_date and end_date into standardized Date formats to allow for time-intelligence calculations.\
**Time Binning:**\
Created a custom day_time column (Morning, Afternoon, Evening, Night) to categorize rides by time of day.
**Derived Metrics:**\
Using Power Query, the following columns were engineered:\
                  **Duration**: [End Time] - [Start Time] (Total trip minutes).\
                  **Speed**: Calculated as $Speed = \frac{Miles}{(Duration/60)}$ to identify traffic patterns. 
                  
**DAX Measures (Business Logic)**\
I implemented several DAX measures to provide dynamic insights that aren't possible with raw data alone:\
**Total Bookings:** COUNTROWS('UberDataset')\
**Average Trip Distance:** AVERAGE('UberDataset'[MILES])\
**Workday vs. Weekend Analysis:** Logic to segment rides based on the day column to identify professional vs. leisure travel spikes.

**├── Data/\
│   ├── UberDatasetCleaned.csv       # The processed dataset used in the report\
├── Dashboard/\
│   ├── Uber_Trip_Analysis.pbix      # The main Power BI project file\
├── Documentation/\
│   ├── Data_Dictionary.md           # Description of all columns and measures\
├── Assets/\
│   ├── Dashboard_Screenshot.png     # High-res image for the README\
└── README.md                        # Project overview and technical details**\


**Key Features**\
**Dynamic Dashboard:** Interactive filters for Category (Business/Personal) and Purpose.\
**Pattern Recognition:** Heatmaps showing peak booking hours (e.g., Friday Evening surges).\
**Performance Metrics:** Analysis of average trip speed and distance per category.\
**Automated Cleaning:** A repeatable Power Query pipeline that handles null values and corrects data types automatically.

**How to Use**
1. Clone the repository.
2. Open the .pbix file in Power BI Desktop.
3. If the data source path breaks, point the "Source" step in Power Query to the UberDatasetCleaned.csv file in the /Data folder.
