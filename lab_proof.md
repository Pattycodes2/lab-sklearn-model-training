LEARNINGS

All libraries can be installed in just one command, f.ex: %pip install scikit-learn pandas numpy matplotlib

Loading data: the data shows Malignant (1): 357 Benign (0): 212, but in the student portal, the numbers are switched (357 benign and 212 malignant)
Data exploration: basic statistics calculated, no missing value, statistical summary ok. Visualization shows a clear diference: benign samples are smaller than malignant ones in the 4 key features.
Data split: 80/20 between training and testing samples. Both set have a similar proportion of samples. Aprox. 37% benign vs. aprox 63%
Training the KNN model: KNN classifier trained successfully! in this case k=5 neighbors, meaning nearest training samples (based on feature similarity)
Making predictions: Training predictions: 455 Test predictions: 114

