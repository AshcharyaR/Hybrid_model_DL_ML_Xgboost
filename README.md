Excited to share my latest project: a hybrid deep learning + machine learning pipeline combining ResNet50 with XGBoost on the "Animal Image Dataset (90 Different Animals)" from Kaggle (5,400 images across 90 classes)!

In this setup, ResNet50 is used as a pretrained CNN to extract deep features, which are then standardized and passed directly to an optimized XGBoost classifier. With tuned hyperparameters (500 estimators, depth 7, regularization and feature subsampling), the model achieved around 87.1% validation accuracy with a weighted F1 score of ~0.87 across all 90 animal classes.

This project reinforced how combining transfer learning from deep CNNs with gradient boosting can yield strong and interpretable results on complex multi-class image problems, while also providing feature importance insights that pure deep learning models often lack.

Check out the full code here:
GitHub: https://github.com/AshcharyaR/Hybrid_model_DL_ML_Xgboost
Dataset: https://www.kaggle.com/datasets/iamsouravbanerjee/animal-image-dataset-90-different-animals
