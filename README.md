Emotion Classification

Preprocessing:

Text Cleaning: Lowercases text and removes numbers, punctuation, and special symbols using Regular Expressions.

Stopword Removal: Filters high-frequency, low-signal words via nltk to isolate core emotional vocabulary.

Data Splitting: Partitions data into an 80% training set and a 20% test set using stratified sampling to preserve class distributions.

Feature Extraction:

Uses TfidfVectorizer (top 5,000 features) to convert raw tokens into a sparse numerical matrix. It weights words based on local frequency and global rarity, prioritizing high-signal keywords.

Model Development:

Multinomial Naive Bayes: A fast, probabilistic baseline classifier relying on word frequencies.

Support Vector Machine (LinearSVC): A geometric classifier that finds an optimal separating hyperplane across high-dimensional feature spaces.
Experimental ResultsBoth models were evaluated on a validation split of 1,188 samples:Classifier Metric1. Multinomial Naive Bayes2. Support Vector Machine (LinearSVC)Overall Accuracy89.81%93.94%Anger (F1-Score)0.900.94Fear (F1-Score)0.900.94Joy (F1-Score)0.900.94Macro Average F10.900.94
Key Engineering Insights
SVM Superiority: Text fields map to high-dimensional spaces. The Linear SVC outperformed Naive Bayes by ~4.1%, demonstrating its exceptional ability to draw sharp decision boundaries where text vocabularies overlap.

Naive Bayes Efficiency: Despite its strict word independence assumption, it executed instantly and locked in a robust 89.81% accuracy, highlighting its viability as a lightweight baseline.

How to Run
Open Google Colab and import the notebook.

Upload nlp_dataset.csv into your current session storage.

Select Runtime -> Run all to execute the pipeline sequentially
