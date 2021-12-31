<!DOCTYPE html>
<html>
<head>
<meta charset "UTF-8">
</head>

<body>
<p> Through the process of reviewing works of literature articles, I hope to gain a better understanding of knowing what current algorithms are in place to study images, techniques used to increase the efficiency of image analyzing algorithms, and even processes that can refine the dataset before an algorithm is used. </p>

<h2> <a href=https://github.com/davidlamcanada/Ryerson-CKME136/blob/1e1c3292c025414b203227e3ba0cfeba76f93d3b/Articles/Article-1.pdf> Article 1 - CIDEr: Consensus-Based Image Description Evaluation </a> </h2>
<p/> In this article, the researchers are trying to evaluate a new algorithm that describes images using human descriptions. To measure its effectiveness, they would compare it with existing algorithms that currently exist. This study is divided into three parts. First, they use existing models (BLEU, ROUGE, METEOR) to conduct the test. BLEU is a precision-based metric used to compare the difference between a computer-generated sentence and a human-generated sentence. ROUGE is a recall-based metric used to compare the difference between computer-generated summary and human-generated ones. METEOR is a combination of precision and recall based metrics. Once those models have been used, they compare the results with the new algorithm (CIDEr).  The CIDEr measures the likenesses between a generated sentence compared to one present by humans. To determine which model provided the best results they run the algorithms with the datasets (PASCAL-50S and ABSTRACT-50S). The researchers found that CIDEr provides the highest accuracy. </p>

<h2> <a href=https://github.com/davidlamcanada/Ryerson-CKME136/blob/1e1c3292c025414b203227e3ba0cfeba76f93d3b/Articles/Article-2.pdf> Article 2 - Framing Image Description as a Ranking Task: Data, Models and Evaluation Metrics (Extended Abstract) </a> </h2>
<p/> In this article, the researchers are trying to compare a ranking-based framework vs a normal framework that use BLUE and ROUGE evaluation metrics. To determine the effectiveness of both types they created a new dataset and have both frameworks run against it.  From the conclusion, the researchers note that the ranking-based framework mimics more along with human judgement compared to automatic evaluation metrics BLEU and ROUGE. </p>

<h2> <a href=> </a> </h2>
<p/> </p>

<h2><a href=> </a> </h2>
<p/> </p>

<h2> <a href=> </a> </h2>
<p/> </p>

</body>
</html>

## [Article 3 - Simple Image Description Generator Via A Linear Phrase-Based Model](https://github.com/davidlamcanada/Ryerson-CKME136/blob/1e1c3292c025414b203227e3ba0cfeba76f93d3b/Articles/Article-3.pdf)

In this article, the researchers are trying to create a simplified model to extract relevant descriptions from a given image. They found that the characteristics used to describe a given image are usually noun phrases. The interaction between these characteristics is the prepositional phrase and verb phrases. Thus, they would train a model to predict the possible phrases for a given image. They found that the results are outperforming both automatic and human evaluations. The researchers plan to refine the model further by applying the running model with more open-sourced datasets. 

## [Article 4 - Comparing Automatic Evaluation Measures for Image Description](https://github.com/davidlamcanada/Ryerson-CKME136/blob/1e1c3292c025414b203227e3ba0cfeba76f93d3b/Articles/Article-4.pdf)

In this article, the researchers are comparing the correlation between human judgement and automatic measures such as BLEU, Smoothed BLEU, TER, ROUGE-SU4, and Meteor. They used the spearman technique to calculate the correlation. From the results, they found that BLEU shows the weakest correlation with human judgement and Meteor shows the highest correlation. All the other measures fall in between. The researchers suggested using Meteor, Smoothed BLEU, or ROUGE-SU4 instead of BLEU because it shows a stronger correlation with human judgement.

## [Article 5 - Image Description using Visual Dependency Representations](https://github.com/davidlamcanada/Ryerson-CKME136/blob/971d9067f7b044a8814db5521aa9ea755d7c5b86/Articles/Article-5.pdf) [Currently in progress]