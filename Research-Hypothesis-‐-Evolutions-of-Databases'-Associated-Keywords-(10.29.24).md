# Project 3. Evolutions of Databases' Associated Keywords

## Research Aim: 
Leverage keywords associated with each database publication to understand the trends in database contents and topics over time.

## Research questions: 

1. What are the 5 most common keywords associated with old databases (published more than 20 years ago), databases published 20 to 10 years ago, and recent databases (published in the last 10 years)?

**Hypothesis**: Keywords associated with databases will change over time to favor modern language habits.

**Methods**: Number and frequency of keywords used in all databases in the dataset and the dates they were published.

**Potential visualizations**: Histogram or table

2. When were the first databases using "DNA", "COVID" and "Protein" published and what is the evolution over time of this keyword?

**Hypothesis**: The most recent keywords include “COVID” “Protein” and “DNA” which only grow more popular through time. 

**Methods**: Number and frequency of databases that use keywords including “COVID” “Protein” and “DNA” and the dates they were published.

**Potential visualizations**: Histogram, bar chart

3. What is the proportion of available vs unavailable databases using "Human", "Mice" and "Bacteria" as key-word?

**Hypothesis**: Databases that use keywords like “Mice” or “Human” are more likely to be unavailable compared to databases that use keywords like “Bacteria”

**Methods**: Number and frequency of databases that use keywords including “Human” “Mice” and “Bacteria” and whether or not they are available.

**Potential visualizations**: Bar graph, histogram, table

## Dataset Description:

111989 entries (1 entry per database and keywords), each database can have several entries according to the number of keywords associated with that database. Additionally, in tab 2, the complete list of keywords included is available. Excluding the Databases never online.


## Variables included:
- db_id: Unique identifier for the database in JL_DB dataset
- first_publication: Date of the first article publication of the database
- available: TRUE if the database is available online in 2024, FALSE if not
- Keywords: Keyword associated to the database
