# Steel-Industry-Energy-Consumption
## I.Dataset selection
### Project Domains:
Steel Industry Energy Consumption
### Dataset Description 
The project provide information about energy consumption of the steel industry.It produces several types of coils, steel plates, and iron plates. Primarily used for regression tasks to predict industrial energy consumption. 
Variables Included:
- Energy & Power: Industry energy consumption (Usage_kWh), lagging/leading current reactive power (kVarh), and lagging/leading current power factors (%).
- Emissions & Time: CO2 emissions (ppm), number of seconds from midnight (NSM), day of the week, and week status (weekday vs. weekend).
- Target / Load Classes: Categorized into Light Load, Medium Load, and Maximum Load.

### Dataset Source
UCI Machine Learning Repository: UCI Repository
### Project Tools
- ##### Microsoft Excel – Data cleaning,preprocessing, transformation, and Excel features are used.
- ##### Power BI –  Visualizations, insights, DAX calculations, interactive and design of the report/dashboard.
## II.Data Preprocessing Using Microsoft Excel
Data preprocessing in Excel involves cleaning, transforming, and structuring raw spreadsheet data before analysis or modeling.preprocessing it in Excel focuses mainly on Check for Duplicates and Missing Values,Fix the date Column & Split Time Perspectives,Clean Up Column Headers & Labels,Remove Underscores in Load_Type,Verify Power Factor Units.
### 1.Duplicate Removal
- Data,Remove duplicates,Zero missing values or Duplicates
### 2. Fix the "Date" Column & Split Time Perspectives
- Convert Text to Real Excel Dates : select the date column, go to Data,Text to Columns,Next,select Date: DMY, and click Finish.
- Created seperate column named " Hour of day".
### 3.Clean Up Column Headers & Labels 
- The raw CSV uses awkward punctuation and inconsistent underscores.
- Rename Headers:Lagging_Current_ReactivePower_kVarh → Lagging_Reactive_Power_kVarh,Leading_Current_Reactive_Power_kVarh → Leading_Reactive_Power_kVarh ,CO2(tCO2) → CO2 emissions,Lagging Current Power Factor → Lagging Power Factor,Leading Current Power Factor → Leading Power Factor.
- Remove Underscores in Load_Type: Select the Load_Type column (Light_Load, 
Medium_Load, Maximum_Load), Find and replace _ with a space (Light 
Load, Medium Load, Maximum Load).
- Verify Power Factor Units: Lagging_Current_Power_Factor and Leading_Current_Power_Factor are stored as whole numbers out of 100, divide the column by 100 first before applying percentage formatting.
- Formula :- 
           1. `Lagging Power Factor=H2/100`
           2. `Leading Power Factor=I2/100`
### 4. Classifications
Table 1
  
###### ![kWh Classification](images/kWh%20classification.png)

 - Classification on the Basis of "Usage of kWh".
      * Insert a column named Conumption intensity	
      * Formula:-	
        `=IFS(C2<15,"low",C2<50,"Medium",C2>=50,"High")`	

Table 2

###### ![NSM Classification](images/NSM%20classification.png)

- Classification on the Basis of "NSM Range".	
    * Insert a column named "Time of Day".	
    * Formula :-	
      `=IFS(J2<21600,"Night",J2<43200,"Morning",J2<64800,"Afternoon",J2>=64800,"Evening")`
### 5. Data Filtering and Sorting
- Useful Sorting Options:
  * Chronological Order: Click the date arrow → Sort Oldest to Newest to ensure time-series rows are in sequence.
  * Peak Energy Usage: Click Usage_kWh → Sort Largest to Smallest to quickly inspect the highest consumption spikes.
- Useful filtering Options:
    * By Load Type: Click Load_Type and uncheck everything except Maximum Load (or Light Load / Medium Load) to isolate specific operational phases.
    * Weekdays vs. Weekends: Click WeekStatus and filter for Weekday (1) or Weekend (0), or use Day_of_week to isolate specific days.
    * High Emissions / Consumption: Click Usage_kWh or CO2(tCO2) → Number Filters → Greater Than... to focus on threshold breaches.
### 6. Conclusion 
The Steel Industry Energy Consumption dataset (35040 records and 11 variables) was cleaned and prepared in Microsoft Excel for analysis. After checking for missing values, duplicate entries, and inconsistent formatting, the dataset was verified to be complete and reliable with zero missing data.After preprocessing, the dataset is now complete with 35040 records and 14 variables.The cleaned dataset is now well-structured and ready for summarization, trend analysis, and visualisation.

# III.Data Visualization using Power BI 
#### 1.Column Creation
- Home,Get Data,Excel work book,Browse "Steel Industry Energy Consumption Data".
- Home,Transform data,Power Query Open
- Created  new conditional columns to assign a numeric sort order based on "Day of Week" Named "Day by Number"(Monday = 1, Tuesday = 2, ..., Sunday = 7), ensuring that charts display days in proper chronological order rather than alphabetically.
- Created new conditional columns to assign numeric sort order based on "Consumption Intensity" Named "Indensity Number"(Low=1,Medium=2,High=3),ensuring that charts display load type in proper chronological order rather than alphabetically.
- Created a new column named "Hour of Day" by separating the combined date and time values into two distinct columns for easier hourly analysis.
##### 2.Dax measures Calculations:
* Home,New Table named "Measure Table",New Measure.
  > Formulas :-
- ` CO2 Per kWh = DIVIDE([Total CO2 Emissions],[Total Usage kWh])`
- ` CO2 Target = CALCULATE([Total CO2 Emissions],PREVIOUSMONTH(Steel_industry_data[Date].[Date]))`
- `High Intensity % = DIVIDE(CALCULATE(COUNTROWS(Steel_industry_data),Steel_industry_data[Conumption intensity]="High"),COUNTROWS(Steel_industry_data),0)`
- `Total CO2 Emissions = SUM(Steel_industry_data[CO2 emissions])`
- `Total Energy kWh = SUM(Steel_industry_data[Usage kWh])`
- `Total Usage kWh = SUM(Steel_industry_data[Usage kWh])`
#### 3.Dashboard Overview 
Three dashboard models are created in Microsoft Power BI based on the steel industry energy consumption dataset. In this dashboard build, custom DAX measures, KPI cards, summary cards, charts, data visualizations and page navigation were created.            
#### Dashboard 1: Executive Energy and Emissions Overview 
Purpose:Give a fast top level summaery of total energy consumption, carbons emission,load share and weelky patterns.
- Summary card creation:
   * Total Energy kWh = 959.64k
   * Maximum of Usage kWh =157.18
- KPI Cards Creation:
   * Name-Total Energy kWh CO2 Target by Hours of day
   * Value -Sum of Total Energy kWh
   * Tread axis-Hours of Day
   * Target -CO2 Target
- Slicer Creation:
   * Name - Monthly Analysis
   * Field - Date,Month
- Chart Creation:
  1. Clusterd Column chart
    * Name - Total Energy Consumption
    * X-axis - Day of week
    * Y-axis - Sum of Usage kWh
  2. Donut chart
    * Legend - Load type
    * Values - Sum of Usage kWh
- Funnel
    * Name - 24-Hour Shift distribution
    * Category - Time of day
    * Values - Sum of NSM
- Gauge
    * Value-Count of Consumption intensity
    * Tooltips-First Consumption intensity
- Navigator Creation
    * Insert,Buttons,Navigator,Page navigator,Arrow
#### Dashboard 2:Shift & Time-of-Day Operational Load
Purpose:Pinpoint peak operating hours,shift-level demand(Night,Morning,Afternoon,Evening),and high intensity intervals.
- Summary card creation:
  1. Card
    * Sum of intensity number - 58k
  2. Card
    * High intensity% - 0.26
- KPI Cards Creation:
  1. Card
    * Name -Total Usage kWh by Week status
    * Value - Sum of Usage kWh
    * Trend axis - Week status
  2. Card
    * Name - Total Usage kWh by Hours Day
    * Value - Sum of Usage kWh
    * Trend axis - Hours of day
- Slicer Creation:
  1. Slicer
    * Name - Consumption Intensity
    * Field - Consumption Intensity
  2. Slicer
    * Name - Time of Day
    * Field - Time of Day
- Chart Creation:
   1. Area Chart
    * Name - Seasonal shift energy demand
    * X-axis - Date,Month,Year
    * Y-axis - Sum of Usage kWh
   2. Line Chart
    * Name - Average energy Usage
    * X-axis - Date,Year,Day
    * Y-axis - Sum of Usage kWh
- Matrix Creation:
    * Name - Shift and Time day
    * Rows - Time of day
    * Columns - Day of week
    * Values - Average of usage kWh
- Navigator Creation
    * Insert,Buttons,Navigator,Page navigator,Arrow
#### Dashboard 3:Power Quality & Emissions Efficiency
Purpose:Examine reactive power balance(Lagging vs.Leading),power factor behaviour,and how Usage kWh scales into CO2 emissions.
 - Summary card creation:
   1. Card
    * Name - Average Leading Reactive Power kVarh
    * Value - Average Leading Reactive Power kVarh
   2. Card
    * Name - Average Lagging Reactive Power kVarh
    * Value - Average Leading Reactive Power kVarh
- Slicer Creation:
    * Name - Load Type
    * Field -load Type
- Chart Creation:
  1. Line and clustered column chart
   * Name - Power Quality
   * X-axis - Hours of Day
   * Column y-axis - Average Leading Reactive Power kVarh, Average Leading Reactive Power kVarh
   * Line y-axis - Average of Lagging Power Factor
  2. Ribbon Chart
   * Name - Load Mix
   * X-axis - Load Type
   * Y-axis - Count of time day
  3. Scatter chart
   * Name - Emission Intensity
   * Values - Hours of Day
   * X axis - Sum of usage kWh
   * Y axis - Sum of CO2 emissions
   * Legend - Load Type
- Treemap:
    * Name - Energy usage day of week
    * Category - Day of week
    * Values- Sum of NSM,Sum of Usage kWh
 - Navigator Creation:
    * Insert,Buttons,Navigator,Page navigator,Arrow
## Dashboard Visuals
![Dashboardoverview](images/Dashboardoverview.png)
![Time](images/Time.png)
![Efficiency](images/Efficiency.png)
# Conclusion
In this project, I took raw 15-minute interval energy consumption data from a steel plant, cleaned it in Excel, and worked new features like Consumption Intensity, Shift classifications from NSM, and chronological Day of Week sorting so the visuals would tell a clear story. Then, I built a three-page Power BI Dashboards covering Overview, Shift Analysis, and Emission Analysis. The main takeaway was that energy demand and emissions peak heavily during weekday morning and afternoon shifts under Maximum Load, while monitoring lagging reactive power and power factor helps identify where the plant can improve electrical efficiency and reduce peak energy costs.

