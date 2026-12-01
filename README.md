# Data_Augmentation_Liquid_TNT_Viscosity
ML codes for Shear Viscosity Prediction applied to Pure Liquid TNT on experimental and augmented datasets using two different ML approaches - Direct ML and Delta ML. 


Codes developed in python for training and testing of individual ML models and Meta-Regression for prediction of Shear Viscosity for Pure Liquid TNT, using the Experimental and Augmented Datasets (PCHIP, Gaussian Noise, PCHIP
+ Gaussian Noise, and MD-Assited). The code with extension (direct_ml) is used for training and testing of the 9 ML models and the meta-regressors considering the Direct ML Approach, with the Logarithm of the Shear Viscosity as the target variable, and one number of added augmented data (N=3-10) by execution; whereas the code with extension (delta_ml) can be used with the same objective for the Delta ML Approach, with the Residual Logarithmic Viscosity as the target variable. Find also attached the file relative to the the experimental data for Pure Liquid TNT used for dataset construction and generation.
