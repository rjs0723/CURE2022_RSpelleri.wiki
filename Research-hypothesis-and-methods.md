# Project 5. Evolution of the number of authors involved in database constructions

## Research Aim : 
Investigate how the number of researchers involved in database design and release evolved through time and if the team size impacts the availability of databases

## Research questions: 

1. How did the number of authors associated to databases evolved over time?

**Hypothesis** : The number of authors associated with the databases should increase overtime as more people collaborate to create and improve new databases. 

**Methods** : Organize the entries by first publication then collect data for the number of authors every 5 years.

**Potential visualizations**: Using a bar graph to display each 5-year segment would work well. 

2. How many databases have a large number of authors (more than 10), a medium number of authors (10 to 5), a low number of authors (less than 5)?

**Hypothesis** : I think that due to the collaborative and heavy work associated with databases and their creation, most databases will fall in the medium and large categories with little to zero falling in the low category.  

**Methods** : Using the data from the number of article authors from each database 

**Potential visualizations**: Using a histogram would work best in this situation.

3. What is the proportion of available/unavailable databases with a high, medium, or a low number of authors

**Hypothesis** : The number of unavailable databases should correspond with a low number of authors with fewer people having hands on the project would.

**Methods** : Using the sorting categories of large, medium, and small numbers of authors that worked on the database I can determine which category has the largest number of unavailable/available databases.

**Potential visualizations**: Using a bar graph to display the disparity between the availability based on the number of authors is the best way 

## Dataset description:

2343  entries (1 entry per database). Excluded the Databases never published online.

## Variables included:
- db_id : Unique identifier for the database in JL_DB dataset
- resource_name : Name of the database
- first_publication : Date of the first article publication of the database
- nb_authors_max: Number of authors in the article(s) for this database. When several publications were describing the same database, the maximum number of authors was selected.
- available_2022 : TRUE if the database is available online in 2022, FALSE if not