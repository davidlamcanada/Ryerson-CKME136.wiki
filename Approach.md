<!DOCTYPE html>
<html>
<head>
</head>
<body>
<h1> Step 1: Data Collection </h1>
<p> Download the dataset from the website: </p>
<p> The image descriptions data set can be obtained from <a href=https://www.figure-eight.com/data-for-everyone/> Figure Eight's Website. </a> Based on the Creative Commons Attribution 4.0 International License this data is free to be shared and transformed as long as the author is credited and changes were indicated if made. </p>
<p> Crowdflower collected this dataset on March 30, 2011. They obtained this dataset by asking individuals to partake in a survey. In the survey, the researchers provided these individuals with a group of images and asked if a given word matches the explains the image well.</p>
<p> The dataset those do not appear to be available anymore on the original website. This dataset is also available on <a href=https://data.world/crowdflower/image-descriptions> Data.World's Website. </a> </p>
<p> In this step, I have obtained the raw data which was downloaded from the website and opened with excel. Due to the vagueness and simplicity of the data set, I was completely confused about how to move further. Fortunately, I was able to find a glossary of terms that are commonly used in figure eight. The descriptions used in this table are from my interpretation and extraction from the website. </p>

<h1> Step 2: Data Exploration & Feature Selection </h1>

<h2> 2.1 Reviewing Variables </h2>

<h3> 1. Version 1 – Raw Data </h3>
<p> I had selected Jupyter notebook with python coding as my main way to showcase my code, visuals, and results. Before uploading the dataset into the Jupyter notebook I attempted to check one of the image links. Upon discovery, I noticed that the link was broken and decide to proceed as Jupyter notebook may be able to pull the images. </p>

<h3> 2. Version 2 – UTF-8 csv format </h3>
<p> When I was attempting to run the CSV document on Jupyter notebook I received an error message UnicodeDecodeError which I believe has some to do with the file format so I converted the file from a CSV to a UTF-8 CSV file through the save as function on excel. </p>

<h2> 2.2 Data Cleaning </h2>

<h3> 3. Version 3 – Dropping Variables </h3>
<p> <strong> Golden </strong> - variable can be dropped as this is the answer given by the researchers and not the contributors. </p>
<p> <strong> Unit State </strong> - variable can be dropped as the study has already been finished so no need to figure out if additional judgements are needed. </p>
<p> <strong> Last Judgement </strong> - variable can also be dropped from the data set as the time of last judgement should not affect the accuracy of the decision. </p>
<p> <strong> Choose One Gold </strong> - variable can be dropped because we are not looking for the best pair and word combination, we are trying to mimic whether the contributors will deem the image and phrase matches. </p>

<h3> 4. Version 4 – Renaming the data set variables to make it easier to understand </h3>
<p> <strong> </strong> <strong> </strong> </p>
<p> <strong> </strong> <strong> </strong> </p>
<p> <strong> </strong> <strong> </strong> </p>
<p> <strong> </strong> <strong> </strong> </p>
<p> <strong> </strong> <strong> </strong> </p>
<p> <strong> </strong> <strong> </strong> </p>

<h1> Step 3: Feature Selection </h1>
<p> <strong> Unit Id </strong> - is an important variable because it is used to determine each unique value in a data set. </p>
<p> <strong> Trusted Judgment </strong> – is not as important as the 4 other variables but may be useful in determining the likeness a contributor will deem the image and pair matches. The higher the number of trusted judgements the increase likelihood of contributor confirming the pair. </p>
<p> <strong> Response </strong> – is important variable to keep in the data set because contains yes or no responses made by the contributor. </p>
<p> <strong> Confidence Score </strong> – is not as important as the 4 other variables but may be useful in determining the likeness a contributor will deem the image and pair matches. The closer the score is to 1 the increased likelihood of contributor confirming the pair. </p> 
<p> <strong> Image </strong> – is important variable to keep in the data set because contains the images used to determine response made by a contributor. </p>
<p> <strong> Phrase </strong> – is important variable to keep in the data set because contains the phrases used to determine response made by a contributor. </p>

<h1> Step 4: Build Models </h1>
<p> For this step, I will be using 3 models to run my revised data set. These models are linear regression, decision tree, and Naïve Bayes. I will be running these models by using python in juypter notebook. The coding for these models can be found online I have including the citation under the work cited section of my report. I will evaluate each model’s effectiveness, efficiency, and stability. I will also be finding additional methods in python to improve them further. Further detail will be provided in the Initial result and code part of my project. </p>

<h1> Step 5: Summary and Conclusion </h1>
<p> Once the analysis of these models has been completed, we can do a summary and concluded if our initial hypothesis matches the results. Further detail will be provided in the final project. </p>

</body>
</html>















* From **Unit Id** to **Unit Id** – no changes made
* From **Trusted Judgment** to **Trusted Judgment** – no changes made 
* From **Choose One** to **Response** – indicates the response made by a contributor
* From **Confidence** to **Confidence Score** – added the word score to variable 
* From **Image** to **Image** – no changes made
* From **Tag** renamed to **Phrases** – when viewing the data set, I noticed that some of the tags were not real words some words were gibberish e.g. ‰ÛÏcarrodecombate‰Û










