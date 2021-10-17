# Step 1: Data Collection
Download the dataset from the website
The image descriptions data set can be obtained from the website https://www.figure-eight.com/data-for-everyone/. Based on the Creative Commons Attribution 4.0 International License this data is free to be shared and transformed as long as the author is credited and changes were indicated if made.

This dataset was conducted by the crowdflower on March 30, 2011. They obtained this dataset by asking individuals to partake in a survey. In the survey, the researchers provided these individuals with a group of images and asked if a given word matches the explains the image well.

In this step, I have obtained the raw data which was downloaded from the website and opened with excel. Due to the vagueness and simplicity of the data set, I was completely confused about how to move further. Fortunately, I was able to find a glossary of terms that are commonly used in figure eight. The descriptions used in this table are from my interpretation and extraction from the website

# Step 2: Data Exploration & Feature Selection
## 2.1 Reviewing Variables
### 1. Version 1 – Raw Data
I had selected Jupyter notebook with python coding as my main way to showcase my code, visuals, and results. Before uploading the dataset into Jupyter notebook I attempted to check one of the image links. Upon discovery, I noticed that the link was broken and decide to proceed as Jupyter notebook may be able to pull the images.

### 2.	Version 2 – UTF-8 csv format
When I was attempting to run the CSV document on Jupyter notebook I received an error message UnicodeDecodeError which I believe has some to do with the file format so I converted the file from a CSV to a UTF-8 CSV file through the save as function on excel
