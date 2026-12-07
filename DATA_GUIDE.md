# Data guide

## Source and purpose
The two data files contain real bookings from two hotels in Portugal. H1 is a resort hotel in the Algarve and H2 is a city hotel in Lisbon. Each row is one booking due to arrive between July 1, 2015 and August 31, 2017, including bookings that were cancelled. The hotels shared the data for research and education. The authors deleted everything that identifies the hotels or the guests.

- Source: Antonio, N., de Almeida, A., & Nunes, L. (2019). Hotel booking demand datasets. *Data in Brief*, 22, 41–49. https://doi.org/10.1016/j.dib.2018.11.126
- License: Creative Commons Attribution 4.0 International (CC BY 4.0)
- File used: hotels.csv from the TidyTuesday project (2020-02-11). It combines the article's two files (H1.csv and H2.csv), adds a `hotel` column, and renames the columns to snake_case.

**What was changed for this course:** The rows were split by arrival date into two files. No rows or values were edited.

| File | Arrivals | Rows |
|---|---|---|
| data/hotel_bookings.csv | July 2015 – April 2017 | 97,192 |
| data/new_bookings.csv | May – August 2017 | 22,198 |

Use hotel_bookings.csv to build and test your workflow. Use new_bookings.csv only in Part F, as bookings your workflow has never seen.

## How the values were captured
The authors extracted the data from the hotels' property management system (PMS). To avoid leaking future information, they took each value from the booking's change log **as of the day before arrival**. Two exceptions matter for this project:

- `reservation_status`, `reservation_status_date`, and `is_canceled` come from the booking record itself and describe the outcome.
- The article warns: "It is also common for hotels not to know the correct nationality of the customer until the moment of check-in." It adds that the distributions of `adults`, `children`, the two stays columns, `meal`, `country`, and `assigned_room_type` are clearly different for cancelled and non-cancelled bookings.

The article also says that in `agent` and `company`, "NULL" means "not applicable," not missing. For example, a NULL agent means the booking did not come through a travel agent. **pandas reads the text NULL as a missing value (NaN)**, so in your DataFrame, a missing `agent` or `company` means "none."

## Fields
Descriptions summarize the article's variable table. Where this guide and the data differ, treat the data and the article as the evidence to check.

**Roles:** *Model input* = used directly by the pipeline. *Feature source* = used only to build an R4 feature. *Target*. *Excluded* = not used by the model (R2).

| Field | Meaning | Role |
|---|---|---|
| hotel | Resort Hotel (H1) or City Hotel (H2) | Model input (category) |
| is_canceled | 1 = booking was cancelled, 0 = not cancelled | **Target** |
| lead_time | Days between entering the booking in the PMS and the arrival date | Model input (numeric) |
| arrival_date_year | Year of arrival | Feature source (`arrival_weekday`) |
| arrival_date_month | Month of arrival, "January" to "December" | Model input (category) and feature source |
| arrival_date_week_number | Week number of arrival | Excluded |
| arrival_date_day_of_month | Day of the month of arrival | Feature source (`arrival_weekday`) |
| stays_in_weekend_nights | Weekend nights (Saturday or Sunday) booked or stayed | Feature source (`total_nights`) |
| stays_in_week_nights | Week nights (Monday to Friday) booked or stayed | Feature source (`total_nights`) |
| adults | Number of adults | Feature source (`total_guests`, R3) |
| children | Number of children | Feature source (`total_guests`, `has_kids`, R3) |
| babies | Number of babies | Feature source (`total_guests`, `has_kids`, R3) |
| meal | Meal package: Undefined/SC = no meal package; BB = bed and breakfast; HB = half board; FB = full board | Model input (category) |
| country | Country of origin, as a three-letter code (the article cites "ISO 3155–3:2013") | Model input (country branch) |
| market_segment | Market segment. "TA" = travel agents, "TO" = tour operators | Model input (category) |
| distribution_channel | Booking distribution channel | Model input (category) |
| is_repeated_guest | 1 = booking name was from a repeated guest | Model input (numeric) |
| previous_cancellations | Previous bookings this customer cancelled | Model input (numeric) |
| previous_bookings_not_canceled | Previous bookings this customer did not cancel | Model input (numeric) |
| reserved_room_type | Code for the room type reserved (codes hide room names) | Model input (category) |
| assigned_room_type | Code for the room type assigned. Can differ from the reserved type because of overbooking or customer request | Excluded |
| booking_changes | Changes made to the booking from entry in the PMS until check-in or cancellation | Model input (numeric) |
| deposit_type | No Deposit; Non Refund (deposit equal to the total stay cost); Refundable (deposit under the total cost) | Model input (category) |
| agent | ID of the travel agency that made the booking | Feature source (`booked_through_agent`) |
| company | ID of the company that made or pays for the booking | Feature source (`company_booking`) |
| days_in_waiting_list | Days on the waiting list before the booking was confirmed | Model input (numeric) |
| customer_type | Contract, Group, Transient, or Transient-Party | Model input (category) |
| adr | Average daily rate: lodging transactions divided by staying nights | Model input (numeric), R3 |
| required_car_parking_spaces | Car parking spaces the customer required | Model input (numeric) |
| total_of_special_requests | Number of special requests (for example, twin bed or high floor) | Model input (numeric) |
| reservation_status | Last status: Canceled, Check-Out, or No-Show | Excluded |
| reservation_status_date | Date the last status was set | Excluded |

**Required columns for new data (R9):** every column above whose role is *Model input* or *Feature source*. That's 27 columns. The target and the *Excluded* columns are not required.

## Limits
The data come from two hotels in one country, collected between 2015 and 2017. The resort and city hotels may not represent other hotels, other countries, or travel after 2017. There is no booking ID, so repeated rows can't be traced to individual bookings. Results describe how these hotels' past bookings turned out. They don't show why guests cancel, or how guests would respond if the hotel acted on a prediction.
