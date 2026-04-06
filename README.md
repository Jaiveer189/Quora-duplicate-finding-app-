project title :- NLP Quora Question pairs 
Problem statement :- Given a pair of questions, determine whether they are duplicates of each other.
Tech stack:- Python, Scikit-learn, Fuzzywuzzy, Streamlit,NLP, Machine Learning, Data Preprocessing, Feature Engineering, Model Building, Model Evaluation, Hyperparameter Tuning, Deployment.
How to run the code:-
1. Clone the repository to your local machine.
2. Navigate to the project directory.
3. Install the required dependencies using pip install -r requirements.txt.
4. Run the Streamlit app using the command streamlit run streamlit-app/app.py.
5. The app will open in your default web browser, where you can input pairs of questions to check for duplicates.
Project structure:-
- data/: Contains the dataset used for training and testing the model.
- streamlit-app/: Contains the Streamlit application code.
- helper.py: Contains helper functions for feature extraction and preprocessing.
- requirements.txt: Lists the required Python packages for the project.
- only-bow.ipynb: Jupyter notebook for building a Bag of Words model.
- bow-with-preprocessing-and-advanced-features.ipynb: Jupyter notebook for building a Bag of Words model with preprocessing and advanced features.
- README.md: This file, providing an overview of the project and instructions for running the code.

- screenshot.png: A screenshot of the Streamlit app interface.
![alt text][def]

[def]: image.png

model.pkl google drive link :- https://drive.google.com/file/d/1JN6InRLjruPo9J0pCOLk9EptUDsKq9eC/view?usp=sharing

code explanation:-
1. The code is organized into a Streamlit application that allows users to input pairs of questions
2. The helper.py file contains functions for feature extraction, including common word count, total word count, and fuzzy matching features.
3. The model is trained using a Bag of Words approach, and the trained model is saved as model.pkl.
4. The Streamlit app loads the trained model and uses it to predict whether the input questions are duplicates or not, based on the extracted features.
5. The app provides a user-friendly interface for testing pairs of questions and viewing the results.

code cleaning and optimization:- 
1. The code has been cleaned by removing unnecessary imports and ensuring that all required libraries are included in the requirements.txt file. 
2. The helper.py file has been optimized to load the CountVectorizer model using a relative path, ensuring that it works correctly regardless of the current working directory.
3. The only-bow.ipynb notebook has been updated to include a check for the existence of the 'cv' variable before attempting to pickle it, preventing potential errors if the variable is not defined.
4. The bow-with-preprocessing-and-advanced-features.ipynb notebook has been updated to include the installation of the fuzzywuzzy library, which is necessary for the fuzzy matching features used in the model.
5. The README.md file has been updated to provide clear instructions for running the code, an overview of the project structure, and a link to the trained model. Additionally, a screenshot of the Streamlit app interface has been included for better visualization.


