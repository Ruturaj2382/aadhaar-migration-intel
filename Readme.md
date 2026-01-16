Aadhaar Migration Intelligence Platform (AMIP)

Early warning analytics for population pressure using Address Update Velocity (AUV).

This repository contains a prototype dashboard developed as part of the UIDAI Data Hackathon
submission. The objective is to demonstrate how aggregated Aadhaar address update data can
be used as a high frequency proxy for detecting population pressure at the district level.

The project focuses on operational relevance for administrators rather than prediction or
estimation of exact population counts.

----------------------------------------------------------------

What this project shows

1. A practical analytical metric called Address Update Velocity (AUV)
2. A real world validation using the Gurugram water stress event in 2024
3. How administrative data can surface population pressure earlier than census based methods
4. A simple interactive dashboard intended for exploratory and monitoring use

This is a proof of concept and not a production system.

----------------------------------------------------------------

Validation case used

Gurugram Water Stress Event (March 2024)

Analysis of Aadhaar address update patterns shows a sustained rise in AUV starting around
January 2023. Public reports of water stress in Gurugram emerged in March 2024.

This indicates that address update activity reflected population pressure approximately
14 months before the issue became visible through service disruptions and media reports.

The dashboard visualizes this lead time to demonstrate administrative usefulness.

----------------------------------------------------------------

How to run the dashboard locally

Requirements
- Python 3.9 or later
- streamlit
- pandas
- plotly
- pydeck

Install dependencies
pip install streamlit pandas plotly pydeck

Run the application
streamlit run app.py

The dashboard will open in a browser at
http://localhost:8501

----------------------------------------------------------------

Notes on data and interpretation

- All values are derived from aggregated administrative data
- Districts shown on the map are representative and filtered for large enrolment bases
- Address Update Velocity is a proxy indicator and not a direct measure of migration
- Results should be interpreted alongside census data and other official statistics

----------------------------------------------------------------

Disclaimer

This project is intended to demonstrate analytical feasibility and policy relevance.
It does not replace official demographic methods and does not claim exact population figures.
