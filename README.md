# Hotel Management Booking Dashboard

An Excel project that turns 119,390 hotel bookings from 2015 to 2017 into one interactive page: which hotel earns more, how often guests cancel, who books, and which months are busiest.

![Dashboard](dashboard.png)

*The dashboard with the City Hotel filter on. The figures match the City Hotel row on the Data Analysis sheet.*

## What is in this repository

| File | What it is |
| --- | --- |
| `dashboard.png` | Screenshot of the dashboard |
| `dashboard-demo.mp4` | 25-second screen recording showing the dashboard and the slicers in use |
| `hotel-booking.xlsx` | The workbook itself, 46 MB |

## Open the workbook

1. Download [`hotel-booking.xlsx`](hotel-booking.xlsx) (46 MB).
2. Open it in Excel 2016 or newer, on Windows or Mac.
3. Click the **Dashboard** tab at the bottom. The buttons on the left (Years, Hotel, Customer Type) filter every chart on the page at once.

Do not press "Refresh All" unless you want to reload the data. The query behind the table points to a CSV file on the author's computer, so refreshing will ask for that file. The data itself is stored inside the workbook, so all the tables, charts and numbers open and work without it.

## The four sheets

**1. `hotel_booking` — the data.** 119,390 rows, one per booking, held in an Excel Table called `hotel_booking` and loaded with Power Query. The table has the 37 original columns plus 10 calculated columns:

| Column | What it works out |
| --- | --- |
| `Arrival_Date` | A real date, built from the year, the month name and the day |
| `Total_Stay_Nights` | Weekend nights + week nights |
| `Guest_Type` | Single, Couple or Family, from the guest counts |
| `Payment_Risk` | High risk when there is no deposit, low risk otherwise |
| `Total_Guests` | Adults + children + babies |
| `Revenue_Per_Booking` | ADR × total nights |
| `Booking_Status` | Cancelled or Not Cancelled |
| `Lead_Time_Category` | Short (under 30 days), Medium (30 to 90), Long (over 90) |
| `Stay_Type` | Short (3 nights or less), Medium (up to 7), Long (over 7) |
| `Revenue_Category` | Low (under 500), Medium (up to 1000), High (over 1000) |

Because the data sits in a real table, the formulas read `hotel_booking[adults]` instead of `J2`, and they fill down by themselves when new rows arrive.

**2. `Data Analysis` — 12 business questions.** Each question has its own PivotTable, a chart beside it, and a one-line answer. The three boxes at the top (Total Bookings, Cancelled Bookings, Total Revenue) are pulled straight from the PivotTable with GETPIVOTDATA, so they move when the data changes.

**3. `Dashboard` — the whole picture on one page.** Three KPI cards (Total Bookings, Total Revenue, Cancellation Rate) and six charts: bookings by distribution channel, bookings by guest type, revenue by market segment, monthly revenue trend, revenue share by hotel, and the top 10 customers. Three slicers (Years, Hotel, Customer Type) drive every chart at the same time.

**4. `Missing Values` — the data check.** A COUNTBLANK check on 15 columns, run before the analysis started. Every count is zero, so no column was left empty.

## What the numbers say

- 119,390 bookings brought in 42,723,497 of revenue. 44,224 of them (37.04%) were cancelled.
- City Hotel cancels more often (41.73%) than Resort Hotel (27.76%), but it also earns more: 25.28M against 17.44M.
- Couples are the biggest group: 81,560 bookings, about 68% of all of them. Singles: 22,581. Families: 15,249.
- Online travel agents bring 23.94M, about 56% of all revenue. The TA/TO channel alone handles 97,870 bookings.
- August is the strongest month at 7.94M, January the weakest at 1.27M.
- The average booking is for 1.97 guests.
- Transient customers spend the most: 34.2M of the 42.7M total.

## How it was built

Power Query to load and type the data, an Excel Table to hold it, structured-reference formulas for the calculated columns, PivotTables for each question, GETPIVOTDATA for the KPI boxes, PivotCharts and slicers for the dashboard, and COUNTBLANK for the missing-values check.

## About the data

The customer names, emails, phone numbers and card numbers in the workbook are generated sample values, and the card numbers are masked, so the file holds no real personal data.
