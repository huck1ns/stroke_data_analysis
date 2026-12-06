# Stroke Prediction Data Analysis and Modeling

This project creates a model to predict the likelihood of a stroke based on and individual's personal traits. The model is trained on [this dataset](https://www.kaggle.com/datasets/fedesoriano/stroke-prediction-dataset/discussion/709983) from Kaggle.

The model used will be a Linear SVC model and/or an ensemble classifier. The linear model may not be nuanced enough to handle a rare event like this, and the ensemble classifier may provide better insight. Both will be tested, showcased, and compared by quality. 

20% of data will not be trained on, and used as a test for model accuracy. Model performance will be evaluated on number of positive matches (predict a stroke, stroke happened), rather than overall accuracy, as simply prediciting no every time would score it at ~95% accuracy.

More information on methods and results in [report](report/).
