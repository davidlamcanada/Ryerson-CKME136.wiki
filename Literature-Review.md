Through the process of reviewing works of literature articles I hope to gain a better understanding of a few things such as knowing what are current algorithms in place to study images, techniques used to increase the efficiency of an image analyzing algorithm, and even processes that can refine the dataset before an algorithm is used.	

## Article 1 - CIDEr: Consensus-Based Image Description Evaluation

In this article, the researchers are trying to evaluate a new algorithm that describes images using human descriptions and compare them with existing algorithms. This study is divided into three parts. First, they use existing models (BLEU, ROUGE, METEOR) to conduct the test. BLEU is a precision-based metric used to compare the difference between a computer-generated sentence and a human-generated sentence. ROUGE is a recall-based metric used to compare the difference between computer-generated summary and human-generated one. METEOR is a combination of precision and recall based metrics. Then they would compare these models with a new model (CIDEr) that was created.  The CIDEr measures the likenesses between a generated sentence compare to one present by humans. Lastly, they would use two datasets (PASCAL-50S and ABSTRACT-50S) to evaluate which model provided the best results. From the conclusion, the researchers note that CIDEr provides the highest accuracy compared to existing models.            

## Article 2 - Framing Image Description as a Ranking Task: Data, Models and Evaluation Metrics (Extended Abstract)

In this article the researchers are trying to evaluate a ranking type framework with a normal framework. To determine the effectiveness of the ranking framework they created a new dataset to perform this task. From the conclusion, the researchers note that ranking type framework mimics more along with human judgement compare to automatic evaluation metrics BLEU and ROUGE.

## Article 3 - Simple Image Description Generator Via A Linear Phrase-Based Model

In this article the researchers are attempting to create a simplified model to extract relevant description from a given image. They found that the characteristics used to describe a given image described are usually noun phrases. The interaction between these characteristics is the prepositional phrase and verb phrases. Thus, they would train a model to predict the possible phrases for a given image. The results closely align with the human agreement score. The results provide promise to the researchers and they plan in the future to apply this model to other datasets.

## Article 4 - Comparing Automatic Evaluation Measures for Image Description

In this article the researchers are comparing the correlation between human judgement and automatic measures such as BLEU, Smoothed BLEU, TER, ROUGE-SU4, and Meteor. To calculate the correlation the spearman technique has been used. From the results they found that BLEU shows the weakest correlation with human judgement and Meteor shows the highest correlation and all the other measures fall in between. The researchers suggested using Meteor, Smoothed BLEU, or ROUGE-SU4 instead of BLEU because they show a stronger correlation with human judgement.
