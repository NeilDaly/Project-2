# Excel Dashboard: Budget Vs. Actuals

** Please Note, this Project has not been Uploaded due to containing sensitive personal financial information like Salary and medical expenses. All Values have been obfuscated for protection.

![Full Dashboard](/Images/Full%20Dashboard.png)

## Introduction
After Creating the first dashboard that was based on tracking Income Vs. Expenditure, now it was time to create something that compared the Budget Vs. Actuals. This was to find out, what money was actually being spent when planning a budget for the year. The purpose of this was to see how much was being spent and where the money was going, along with seeing if I was able to live within my means and stick to the figures set out at the start so I can achieve my Saving dream.

This is again to help with saving up and affording bigger purchases, such as a house and to make sure I was sticking to the plan and being able to hit my financial goals in the timeframe I designated and found by looking at my spending and creating the correct constraints.

### Excel skills Utilized
This one was a bit more in depth and complicated compared to the previous one and needed a few more Excel skills to complete this analysis:

- **Created a List/Table with Sub-Catagories for Data Validation**
- **Created a Table for the Budget with estimated Values and associated Sub Categories**
- **Created a Table with Bank Statement Information to be analyzed**
- **Power Query**
- **Pivot Tables and Charts**
- **Slicers**
- **KPI's**
- **Conditional Formatting**
- **Calculated Columns in Pivot Table**
- **Formulas**

## Dashboard Build

### Step 1: Setting up Categories
Same as last time, the Sub-Categories, Categories and Category Type had to be outlined. Because this was done with the previous Project, I just brought that list in and used it here. The only difference here was I cleaned it up a bit and added Emoji's to the Categories to make it more Visually appealing. And again, I then defined the Sub-Category Column with a name so that it could be referenced with Data Validation and be used as a Dropdown List when filling out the Bank Transactions.

![Categories](/Images/Categories.png)

### Step 2: Setting up the Budget
Here I Created another Table and included the Year, Sub-Category and the twelve months of the year as headers. I added in the Sub-Categories, via Dropdown as a Data Validation. I then added in the Values manually as this is the Budget sheet, I entered in a rough Estimate of what I wanted/was allowed to spend. I added the Income as positive values and the Expenses as negative values. This was to make it easier later and avoid having to use formulas to do this. 

![Budget](/Images/Budget.png)

### Step 3: Setting up the Transactions Information

Again, like last time I now added in the Bank Transactions. Because I had already completed this in the other Project, I just copied and pasted it over to this one. Headers in there were **Account**, **Date**, **Description**, **Debit**, **Credit** and **Sub-Category**.

I employed the use of Slicers on this page to help with Filtering and to see very quickly where my money was going and what it was being spent on. I added two, one for Account and the other for Sub-Category

![Transactions & Slicers](/Images/Transactions%20+%20Slicers.png)

### Step 3: Power Query

Next up was combining the three tables into one dataset. This was done because we needed to easily summarize them. The quickest and easiest way to do this was Power Query. I loaded the Category Table in as a Connection only as this Data was already Scrubbed. 

For the Budget Table, because all of the Values are split among many Columns for months is not easy for Excel to Summarize, this needed to be cleaned. I ended up **Unpivoting** all of the month columns to make this easier. I then merged the month and year together, separated by a dash and then finally formatted them as a Date. Now that everything has been Completed. I loaded this in as a Connection Only.

For the Transactions Table, the Debit and Credit columns had NULL Values which makes calculations fail. These had to be replaced with zeroes. I then Created a new column by Subtracting the Debit from the Credit. This made the Credit Values positive and the Debit values negative. Debit and Credit columns were then Deleted. 

Now all scrubbing has taken place, I **Appended** the Budget and Transactions Tables together. A new Data table was created that makes it easy to compare the Transactions against the Budget. Next Step was **Merging** the Category Table to the Data Table. A Left Outer Join was used on the Sub-Category Column. Category and Category Type were then expanded. Afterwards, a Date and Year Column were added and then this was Loaded in as a Connection.

### Step 4: Pivot Tables and Charts

The Report was created with the use of Pivot Tables and Charts. The Data table was selected since this had all of the Data combined into one. For this portion, all Tables were Created with associated Charts. tables stayed on one sheet while Charts were moved to the Report Sheet.

The first Table/Chart created was a Sum of Expenses by Category. A Slicer Filtered the Table by Expenses. The Chart was then Formatted correctly by changing colours, adding a title and legend. This was then moved to the Report sheet.

![Expenses By Category](/Images/Expenses%20By%20Category.png)

The second Table/Chart created was to display, Actual Vs. Budget Expenses over time. This was also connected to the Slicer. The Chart was then Formatted correctly by changing colours, adding a title and legend. This was then moved to the Report sheet.

![Expenses](/Images/Expenses.png)

The third Table/Chart created was to display, Actual Vs. Budget Income over time. The connection to the first Slicer was removed, and then it was given it's own Slicer to be Filtered for Income. The Chart was then Formatted correctly by changing colours, adding a title and legend. This was then moved to the Report sheet.

![Income](/Images/Income.png)

The last Chart created was to display, the proportion of Income by Source. This was connected to the Income Slicer. The Chart was then Formatted correctly by changing colours, adding Data Labels. This was then moved to the Report sheet.

![Donut](/Images/Donut.png)

The last addition to the Report was a Pivot Table. This displayed the personal profit and loss statement. This enables me to see which area of my Income and Expenses need attention. 
A Pivot Table was Created from the Data Query Created earlier in this Project. The Rows in here are Category Type and Category, the Values being Sums of Actual and Budget. Subtotals at the bottom of the Group was turned on. 

A Calculated Field was added, this was for Variance which showed the Actual minus Budget. A Calculated Item was also added, the Category Type Field was selected for this. This was named, Income Surplus/(Deficit) with the Formula being, Income + Expense. The Table was then Formatted with Blank Rows, correct colour theme along with removing the Buttons. Numbers were also formatted correctly. To make the Profit/Loss quicker to interpret, Conditional Formatting Icons were added to the Variance column. 

![Profit & Loss](/Images/Profit%20and%20Loss.png)

The last little addition was a Timeline Slicer so different time periods could be selected. With the Pivot Table selected, a Timeline Slicer was added. I then added all the other Charts to the Slicer so it could be used in conjunction with them and Filter everything together.

![Timeline Slicer](/Images/Timeline%20Slicer.png)

### Step 4: Final Touches

The last part of this was adding the final touches and making it look good. Including some formatting, a header to the Dashboard and some images.

![Header](/Images/Header.png)

Along with adding a Header, KPI's were also put in to display the key metrics. For this one I added more as I wanted to know what took the majority of the spending. Income Surplus, Above Budget and the more costly Expenses such as Living, Takeaways etc. were added. These had images attached to give it a nice visualization on what the value represented.

*Image of KPI's*
![KPI's](/Images/KPI's.png)

## Insights Gained
After Creating this Report and looking into it, I can see where exactly my money is being spent and what was spent compared to the budget that was set out at the beginning of the year. This gave me great insight into how much I was making on a yearly basis as well as how much I spend on takeaways and what my entertainment spending is compared to the outline set. For the most part, I was able to stay within budget, live within my means and also had extra money saved as I was above Budget.

## Conclusion
This Dashboard was created with the sole purpose of tracking spending and to see if I was able to live within my means and save for those bigger purchases. Utilizing the data from my bank statements, this Dashboard allows me to make an informed decision about my future spending, to decide on where I should cut down on and where I need to allocate more money to. This will help me save more money in the future and achieve my financial goals. Along with knowing the cost of living and being able to allocate enough for this at the start of the year.