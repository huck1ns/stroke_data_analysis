# Stroke Prediction Data Analysis and Modeling

This project creates a model to predict the likelihood of a stroke based on and individual's personal traits. The model is trained on [this dataset](https://www.kaggle.com/datasets/fedesoriano/stroke-prediction-dataset/discussion/709983) from Kaggle.

[Visualizations](visualizations/) show the probability of different characteristics across both the stroke and non-stroke classes, identifying a correlation between smoking, heart conditions, and high BMI. The folder also contains confusion matrices for each tested model.  

20% of data was not trained on, and used as a test for model accuracy. Model prediction performance shows between 0.14 and 0.16 precision with between 0.70 and 0.72 recall for stroke cases, with sacrifices made to recall of non-stroke cases, meaning the model is more likely to falsely predict a stroke than to falsely predict no stroke. The highest performing model was the Histogram-based Gradient boosting, with 0.16 precision and 0.72 recall.

More information on methods and results in [report](report/).
