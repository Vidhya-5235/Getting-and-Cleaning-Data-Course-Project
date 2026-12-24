# Getting-and-Cleaning-Data-Course-Project

This repository contains the R script, code book, and documentation for the Coursera *Getting and Cleaning Data* course project.

## Repository Files
* **`run_analysis.R`**: Downloads the UCI HAR Dataset, merges the training and test sets, extracts mean and standard deviation measurements, applies descriptive activity and variable names, and outputs `tidy_data.txt`.
* **`CodeBook.md`**: Describes the source data, variables, and step-by-step cleaning transformations.
* **`README.md`**: Explains how the script and files in this repository work together.

## How to Run
1. Ensure the `dplyr` package is installed in R (`install.packages("dplyr")`).
2. Place `run_analysis.R` in your R working directory and run `source("run_analysis.R")`.
3. The script automatically downloads the dataset (if not present) and writes `tidy_data.txt` to your working directory.
