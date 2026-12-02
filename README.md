# Fire & rescue in England: What incidents are fire services attending, and how are they changing?
### *By Zainab Sarfraz | MSc Data Science*

An interactive Python analysis of fire and rescue incidents in England using official FIRE0102 data. Explores long-term trends, seasonal patterns, and geographical differences across incident types using Pandas, data visualisation, and statistical checks.

___

### 1. Dataset
The dataset I'll be using is the Table FIRE0102, i.e the Fire and rescue incident statistics, which includes incidents attended by fire and rescue services in England, on the basis of incident type and fire & rescue authority

- **Source:** Accredited official statistics collected by  Ministry of Housing, Communities, and Local Government (Link: *https://www.gov.uk/government/statistical-data-sets/fire-statistics-data-tables*)

- **Date of Publishing:** 28 October 2026

- **Coverage:** This dataset covers data on a quarterly basis starting from 2010/11 to Apr-Jun 2026 from England. It includes 44 fire and rescue service authorities, and 11 incident types. There are a total of 30884 rows detailed in the 'Data' worksheet.

### 2. Why I chose this data

I chose FIRE 0102 as it gives a consistent breakdown of fire and non-fire incidents by their category, quarter of the year, and relevant authority. This allowed me to investigate changes in demand of emergency services provided, while also helping me explore how the types of incidents different in different types of areas.

Fire and rescue services work on much more than just putting out fires. They also respond to false alarms and special service categories like traffic collisions and medical assistance. This affects the staffing levels, budgets and training of the fire services. Since this data is also officially accredited and covers more than 15 years of service within England, it can accurately show the actual shift in demand and incident types, beyond what we usually percieve.

### 3. Questions answered by this project

1. *Which incident groups dominate, and how have they changed from 2010/11 to 2025/26*

2. *Do these incident groups follow a pattern through different quarters of the year*

3. *How does the mix of incident groups differ between mtropolitan and non-metropolitan areas, as well as urban vs rural area*

