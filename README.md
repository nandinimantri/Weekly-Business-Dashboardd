# Weekly-Business-Dashboardd
This project was intermediate task 1 of my internship in NEXLEVR. It required us to make a dashboard that is automated to update every week.

Tools used: Google sheet, Make.com, Excel

Step 1: Imported Hotel_data in Google sheet and created a table. Included a "sync_status" column and entered "synced" for every entry.

Step 2: Imported data in excel file under "Raw Data" sheet and also added calculated columns to make dashboard creation easier.

Step 3: Used make.com to create a scenario which adds new data entered in google sheet (with blank entries under "Sync_status" since this new data is not synced) to the excel sheet "Raw Data" and updates the sync_status for these entries in google sheet.

Step 4: Calculated 6 KPIs and 5 pivot tables under the "Analysis" sheet.

Step 5: Created a dashboard using charts and tables and used formatting to make it look presentable.

Step 6: Scheduled the running time to weeks and activated the scenario.
