# Project 3:
Leverage keywords associated with each database publication to understand the trends in database contents and topics over time.


## Research questions:



1. What are the 5 most common keywords associated with old databases (published more than 20 years ago), databases published 10 to 20 years ago, and recent databases (published in the last 10 years)?

**Hypothesis** : 

The five most common keywords for databases published over 20 years ago are: cancer cell, genome, bacteria, genetic selection, mitochondrial DNA.

The five most common keywords for databases published 10-20 years ago are: gene editing, virus diseases, protein synthesis, enzyme, immune system. 

The five most common keywords for databases published in the last ten years are: database, software, coronavirus, pandemic, organ specificity.


**Methods** : identify most frequent keywords compared to least prevalent for each of the three time periods

**Potential Visualizations** : histogram or bar chart


2. When are the first databases using "DNA", "COVID" and "Protein" published, and what is the evolution of these keywords over time?

**Hypothesis** : Databases containing keywords "DNA" and "Protein" were published over twenty years ago and have increased over time, while “COVID” has first been published within 10 years ago and databases containing the keyword have decreased since then 

**Methods** : compare number of databases containing those specific keywords and those that do not and then analyze them across the three time periods

**Potential Visualizations** : line chart or area plot


3. What is the proportion of available vs unavailable databases using "Human", "Mice" and "Bacteria" as a keyword?


**Hypothesis** : Databases containing keywords “human” and “bacteria” are more likely to be currently accessible while those containing “mice” are less likely to be available

**Methods** : identify availability vs unavailability for the three keywords and then quantify to determine proportion

**Potential Visualizations** : bar chart or pie chart


The dataset used for this analysis was collected during the 2022 BAT102 class. The global dataset is available at the Hurwitz Lab at the University of Arizona
The subset used for this analysis contains 111989 entries (1 entry per database). 
The variables included in this analysis are defined below:


db_id : Unique identifier for the database in JL_DB dataset
resource_name : Name of the database
available : TRUE if the database is available online in 2024, FALSE if not
first_publication : Date of the first article publication of the database
keywords : specific descriptors within the article(s) categorizing the associated database

