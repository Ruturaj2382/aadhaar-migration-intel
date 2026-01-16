Aadhaar Migration Intelligence Platform (AMIP)

Early warning analytics for population pressure using Aadhaar address update data.

Live demo:
https://aadhaar-migration-intel.streamlit.app/

Team ID: UIDAI_9567  
Hackathon Track: Unlocking Societal Trends in Aadhaar

--------------------------------------------------

Overview

Population planning in India relies heavily on decadal Census data and periodic surveys.
These sources are reliable but slow to reflect short-term migration and urban population churn.

This project explores whether aggregated Aadhaar address update activity can be used as a
high-frequency administrative signal to indicate population pressure at the district level.

The platform introduces a simple metric called Address Update Velocity (AUV) and demonstrates
its usefulness through a real-world validation case.

--------------------------------------------------

What this project does

1. Defines Address Update Velocity (AUV) as:
   Address Updates in a district divided by total Aadhaar enrolment.

2. Uses AUV as a proxy indicator for short-term population movement and churn.

3. Validates the approach using the Gurugram water stress event of March 2024, where elevated
   AUV patterns were visible around 14 months before infrastructure stress was publicly reported.

4. Provides a simple interactive dashboard intended for exploratory and monitoring use by
   administrators, not for exact population estimation.

--------------------------------------------------

Dashboard

The Streamlit dashboard demonstrates two key views:

- A time series view for Gurugram showing how AUV rose well before the 2024 water crisis.
- A representative operational map highlighting high and low velocity districts for
  administrative scanning.

The dashboard is a proof of concept and focuses on interpretability rather than completeness.

--------------------------------------------------

Actionability

The project maps AUV signals to realistic administrative responses:

- High AUV indicates rapid in-migration and potential pressure on food, water, and schooling.
- Moderate AUV suggests sustained urban expansion requiring capacity audits.
- Very low AUV may indicate stable or out-migration districts where outreach may be needed.

--------------------------------------------------

Technology Used

- Python for data processing and analysis
- Pandas and NumPy for aggregation
- Plotly for time-series visualisation
- PyDeck for geospatial visualisation
- Streamlit for the interactive dashboard

--------------------------------------------------

Repository Structure

app.py
Main Streamlit dashboard application

requirements.txt
Python dependencies for deployment

--------------------------------------------------

Notes and limitations

All values are derived from aggregated administrative data.
Address Update Velocity is a proxy indicator and does not measure migration directly.
Results should be interpreted alongside conventional demographic data sources.

This project is a proof of concept developed for the UIDAI Data Hackathon and is not a
production system.
