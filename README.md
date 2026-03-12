# SQL for Data Analysis

This repository contains SQL queries designed to solve real-world
data analysis problems using a movie rental database.

The project focuses on analyzing rental activity, exploring
relationships between tables, and performing data updates using
relational SQL queries.

# Repository Structure

active_customer_payments.sql  
most_rented_films.sql  
average_film_length_by_category.sql  
film_discount_before_2006.sql  
customer_payment_summary_by_activity.sql


# Tables Used in the Database

## Film Table

The film table contains the main information about each movie in the
database. It includes attributes such as the movie title, film length,
and rental rate.

Each film has a unique identifier called film_id, which allows the film
to be linked with other tables in the database.

This table acts as a central table because many other tables reference
it.


## Inventory Table

The inventory table stores information about the physical copies of
films that the store owns.

A single movie can have multiple copies available for rent. Each copy is
stored as a separate record in the inventory table.

The inventory table references the film table using film_id, creating a
one-to-many relationship between films and inventory records.


## Rental Table

The rental table records every rental transaction made by customers.

Each record represents a single event where a specific copy of a movie
was rented.

The rental table references the inventory table using inventory_id,
allowing the database to track how many times each copy of a film has
been rented.


## Actor Table

The actor table contains information about actors who appear in films.
It stores details such as the actor's first name and last name along
with a unique identifier called actor_id.

Actors are not connected directly to films in this table. Instead, a
separate table manages this relationship.


## Film_Actor Table

The film_actor table connects films and actors together.

This table exists because the relationship between films and actors is
many-to-many:

-   One film can feature many actors
-   One actor can appear in multiple films

The film_actor table stores pairs of film IDs and actor IDs to represent
these relationships.


## Category Table

The category table stores information about film genres such as Action,
Comedy, or Drama.

Associating films with categories makes it easier to analyze movie data
by genre and understand patterns in film characteristics.


## Example Analysis Tasks

The SQL queries in this repository address several practical analytical tasks, including:

- Identifying the most frequently rented films
- Calculating statistics such as average film length by category
- Analyzing payment activity from active customers
- Filtering and grouping data to extract meaningful insights
- Updating rental rates for films based on specific actor conditions
- Exploring relationships between actors and films

These queries demonstrate how SQL can be used to explore data, answer business questions, and modify records within a relational database.

## Skills Demonstrated

This project demonstrates several important SQL concepts used in
real-world data work:

-   Working with relational database structures
-   Joining multiple tables to retrieve related information
-   Aggregating data to produce summaries and insights
-   Filtering data using conditions
-   Updating records in a database
