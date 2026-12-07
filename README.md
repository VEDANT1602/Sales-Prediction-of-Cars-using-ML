# Predicting used-car prices

**Divyesh Rathod, Meet Shah and Vedant Thaker · Arizona State University**

The team report uses 20,063 vehicle records. Its 11 columns include the price target and 10 predictors, among them mileage, year and engine displacement. The team compared regression approaches across a local computer, Google Colab and AWS SageMaker. [Original report and data dictionary, page 2](STP598Project.pdf#page=2)

The team reported R² of 0.93 and mean absolute error of 3.27 for k-nearest neighbors. Random forest with PCA reached R² of 0.98 and mean absolute error of 1.50. Those errors use the report’s target scale. The results pages do not specify a currency unit. [KNN, page 12](STP598Project.pdf#page=12) · [Random forest with PCA, page 17](STP598Project.pdf#page=17)

This repository preserves the report. The training scripts, dataset and run environment would be needed to reproduce the numbers independently.
