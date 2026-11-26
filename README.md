# Customer-Analytics-Preparing-Data-for-Modeling
Applied knowledge of data types and categorical data to prepare a big dataset for modeling

## Memory-Efficient Customer Data for Modeling: Optimized pandas Dtypes & Ordered Categories | Python, pandas

Re-engineered a training provider's customer dataset to use far less memory, so a future model predicting whether students are job hunting can run faster on the full data. Memory fell from 2.0+ MB to about 70 KB on the filtered subset.

# CONTEXT
A data science training company wanted a proof of concept for storing a large customer file efficiently. Large object-type columns slow down modelling, so each column needed the most suitable data type.

# MY ROLE
I handled the exploration, type conversion, category ordering and filtering.

# WHAT I DID
• Profiled all 14 columns with value counts and .info() to classify each as ID, numeric, binary, nominal or ordinal
• Converted integers to int32 and the development index to float16
• Stored two-level columns (relevant experience, job change) as booleans
• Stored nominal columns (city, gender, major discipline, company type) as category
• Defined explicit orders for ordinal columns (enrolled university, education level, experience, company size, last new job) and stored them as ordered categoricals instead of mapping them to numbers
• Filtered to students with 10 or more years of experience at companies with 1,000 or more employees, using the ordered categories to compare levels
• Compared memory usage before and after

# RESULTS
• Dataset: 19,158 rows by 14 columns; filtered subset: 2,201 rows
• Memory usage: 2.0+ MB for the raw data, 69.5 KB for the transformed subset
• Ordinal columns keep their meaning and sort correctly

# TECH STACK
Python, pandas (CategoricalDtype, astype, memory_usage)
