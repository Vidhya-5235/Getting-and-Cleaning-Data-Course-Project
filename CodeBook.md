# Code Book

## Source Data
The dataset is derived from the **Human Activity Recognition Using Smartphones Data Set** (UCI Machine Learning Repository), collected from Samsung Galaxy S II accelerometers and gyroscopes across 30 subjects performing 6 activities.

## Transformations Performed by `run_analysis.R`
1. **Downloads and unzips** the UCI HAR Dataset if not already in the working directory.
2. **Reads** feature names (`features.txt`), activity labels (`activity_labels.txt`), and both training (`X_train.txt`, `y_train.txt`, `subject_train.txt`) and test (`X_test.txt`, `y_test.txt`, `subject_test.txt`) files.
3. **Merges** the training and test sets into one combined dataset (`Merged_Data`) using `rbind()` and `cbind()`.
4. **Extracts** only the measurements on the mean (`mean`) and standard deviation (`std`) for each measurement (`TidyData`).
5. **Replaces** numeric activity codes with descriptive activity names (`WALKING`, `WALKING_UPSTAIRS`, `WALKING_DOWNSTAIRS`, `SITTING`, `STANDING`, `LAYING`).
6. **Renames** variable abbreviations into descriptive names (`Time`, `Frequency`, `Accelerometer`, `Gyroscope`, `Magnitude`, `Body`, `Mean`, `STD`).
7. **Creates** `FinalData` (`tidy_data.txt`) by grouping `TidyData` by `subject` and `activity` and computing the mean of each variable (`180` rows × `88` columns).

## Key Variables in `tidy_data.txt`
* `subject`: Integer ID (`1` to `30`) identifying the volunteer participant.
* `activity`: Factor/character label of the activity performed (`WALKING`, `WALKING_UPSTAIRS`, `WALKING_DOWNSTAIRS`, `SITTING`, `STANDING`, `LAYING`).
* **86 Averaged Feature Columns**: Normalized floating-point values (bounded within `[-1, 1]`) representing the average `Mean` and `STD` across `Time` and `Frequency` domains for `Body` and `Gravity` `Accelerometer` and `Gyroscope` signals along `X`, `Y`, and `Z` axes.
