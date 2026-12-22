# Medical Appointment No-Show Analysis

I looked through 110,521 medical appointments to figure out why people miss their visits. Mostly, I wanted to see how much booking lead time matters and whether text reminders actually help.

## What I did
- **Cleaned it up:** Dropped a few weird rows (negative ages and dates where the visit was scheduled *after* the appointment) and fixed typos in a couple of column names (`Hipertension`, `Handcap`).
- **Added a few columns:** Created `LeadTime` (how many days ahead the visit was booked), `IsSameDay`, and a simple 0/1 `NoShowFlag` to make calculating averages easier.
- **Dug into the numbers:** Grouped the data by booking timing and SMS reminders to compare no-show rates.

## What I found
- **Overall:** About 20% of the 110,521 appointments ended up as no-shows.
- **Booking ahead makes the biggest difference:** Same-day appointments were rarely missed (**4.65%**), while appointments booked in advance had a **28.52%** no-show rate.
- **Text reminders help a little:** At first, it looked like getting a text actually made people *more* likely to miss (**27.57%** vs. **16.70%**). But none of the same-day visits got texts, which threw off the average. When you only look at advance bookings, texts dropped no-shows from **29.44%** to **27.57%**.

## Takeaway
Since same-day patients almost always show up, clinics would get the most value out of focusing reminder efforts on appointments booked ahead of time.

## Files
- `analysis.ipynb` – The notebook with the cleaning steps, tables, bar chart, and notes.
- `medical-appointments-noshow.csv` – The dataset.

## Tools
Python, Pandas, and Matplotlib.
