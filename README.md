# Coders of Bangalore --- Data Analysis Using Pure Python

A beginner-friendly, raw-data analysis project that explores the
**Coders of Bangalore** dataset using Python's built-in capabilities.
The notebook loads and parses profile records from a text file, converts
abbreviated numeric values such as `K`, `M`, and `B` into numbers, and
identifies the users with the highest number of posts, the most
followers, the most following and the total number of catetory of pages.

## Project questions

This notebook investigates three questions:

1.  Who has the maximum number of posts?
2.  Who has the maximum number of followers?
3.  Who follows the maximum number of people?
4.  How mant categories are there?

## What the notebook demonstrates

-   Reading a text file with Python.
-   Splitting raw text into individual records.
-   Parsing records into dictionaries.
-   Handling optional profile fields such as category and bio.
-   Converting abbreviated numeric values (`K`, `M`, and `B`) into
    numeric values.
-   Iterating through records and comparing values to find maximums.
-   Displaying structured data as formatted JSON using Python's `json`
    module.

## Project structure

``` text
Coders-of-Bangalore/
├── coders_of_bangalore.ipynb
├── initialdata.txt
└── README.md
├── finaldata.txt
```

The notebook expects `initialdata.txt` and `finaldata.txt` to be in the same directory as
the notebook.

## Requirements

-   Python 3
-   Jupyter Notebook or JupyterLab

The analysis uses Python's standard library and does not require
external data-analysis libraries such as Pandas or NumPy.

## Run the project

1.  Clone or download this repository.

2.  Make sure `initialdata.txt` and `finaldata.txt` are in the project directory.

3.  Open the notebook:

    ``` bash
    jupyter notebook coders_of_bangalore.ipynb
    ```

4.  Run the notebook cells in order.

## Data format

The parser expects profile records separated by blank lines. Within each
record, the fields are read in this order:

1.  Username
2.  Number of posts
3.  Number of followers
4.  Number of following
5.  Name
6.  Category (optional)
7.  Bio (optional; remaining lines are joined)

Numeric values may use abbreviated suffixes such as `K`, `M`, or `B`.

## Learning goal

The goal of this project is to practice solving data-analysis questions
with core Python concepts---without relying on specialized data-analysis
libraries.

------------------------------------------------------------------------

*This repository is a learning project focused on understanding raw-data
processing and basic analysis with pure Python.*
