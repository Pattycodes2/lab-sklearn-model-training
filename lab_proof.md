### Part 1: Guided Exercise - Breast Cancer Prediction

## LEARNINGS:

All libraries can be installed in just one command, f.ex: %pip install scikit-learn pandas numpy matplotlib
Loading data: the data shows Malignant (1): 357 Benign (0): 212, but in the student portal, the numbers are switched (357 benign and 212 malignant)
Data exploration: basic statistics calculated, no missing value, statistical summary ok. Visualization shows a clear diference: benign samples are smaller than malignant ones in the 4 key features.
Data split: 80/20 between training and testing samples. Both set have a similar proportion of samples. Aprox. 37% benign vs. aprox 63%
Training the KNN model: KNN classifier trained successfully! in this case k=5 neighbors, meaning nearest training samples (based on feature similarity)
Making predictions: Training predictions: 455 Test predictions: 114
Evaluating model performance: 114 total observations (38+4+6+66); Accuracy 91.23% of correct predictions (66+38/114); Precision:94.29%,the model s correct predicting malignant 66 out of 70 predictions; Recall:of all actual malignant cases, the model identified correctly 91.67%, that is 66 out of 72. The classification report shows an error consistant with malignant and benign data numbers switch that we mentioned when loading data.
Experimenting with different K values: 9 and 11 produce the best K values, specially on accuracy.

### Part 2: Unguided Exercise - Customer Churn Prediction

## LEARNINGS:
Load and Explore: 
The Telco file is a CSV, so pd.read_csv gives you a DataFrame straight away. The target in this case, is the column called Churn.
The table has 7,043 customers and 21 columns, 26.5% of customers churned (1,869 Yes and 5,174 No).
Target values are under column 'Churn' and holds the text "Yes" and "No", not 1 and 0. That's why the counts compare against 'Yes' and 'No'. 

Data preprocessing:
Missing values. TotalCharges is converted to numbers, which shows its 11 blanks. They belong to brand-new customers who haven't paid anything yet, so 0 is the honest value to fill in.
Feature selection. CustomerID is removed because it's just a label and says nothing about churn. Every other column stays, since all of them could plausibly affect churn. 
Convert Target to 0/1. "Yes" becomes 1 and "No" becomes 0. I do this before encoding so the next step doesn't treat Churn as one more text column.
Encoding: Columns with only two options become a single 0/1 column. Columns with three or more options, turn to dummy variables
Separate features (X) from target (y) means X is everything the model learns from (7,043 rows × 30 features), and y is the answer it tries to predict.
Screen 1: screenshot showing an error, I didn't understand. Claude suggested I Restart Kernel and Run All. Once I did it fixed it.

Split the Data: 80% of customers (5,634) are used to train the model. The other 20% (1,409) are kept aside to test it on customers it has never seen. This shows whether the model really works or has just memorised the training data.
random_state=42: fixes the random shuffle, so you get the same split every time you run the cell.
stratify=y: keeps the churn rate the same in both sets. This matters here because only about 1 in 4 customers churned.

Make Predictions and Evaluate:
Accuracy is (76.6%) is low. A model that always says "stays" would already be right 73.5% of the time, because that's the % of staying customers in the data set. 
Recall is weak (0.43): of the 374 customers who really left, the model caught only 161 and missed 213. 
Precision is low (0.58): of the 278 customers it flagged as churners, 161 really left and 117 were false alarms.