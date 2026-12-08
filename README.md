# Human-in-the-loop Fairness: Integrating Stakeholder Feedback to Incorporate Fairness Perspectives in Responsible AI - USER STUDY 2

This repository contains the supplementary material for the paper:

Taka E, Nakao Y, Sonoda R, Yokota T, Luo L, Stumpf S. *Human-in-the-loop Fairness: Integrating Stakeholder Feedback to Incorporate Fairness Perspectives in Responsible AI*. ACM Trans. Interact. Intell. Syst. (2026)

The repository containes:

- **The code of the AI model (XGboost)** used to collect feedback from real users with the aim of identifying and addressing fairness issues in AI-assisted loan application decisions. The code includes the preprocessing pipeline for the *Home Credit Default Risk* dataset (https://www.kaggle.com/competitions/home-credit-default-risk/data), model training procedures, and the preparation of the data shown to participants during the feedback collection process.
  
- **The analysis code**, including the methods used to integrate participants' feedback into the machine learning workflow and evaluate the resulting impact on model fairness and predictive performance.

- **The datasets collected from participants**, together with the scripts used for data processing, analysis, and visualisation.
  
The following sections provide an overview of the contents of this repository.

## data/
This folder contains 4 sub-folders:

### HomeCreditDataset/
Before running any code, you must create this folder and download the following files from https://www.kaggle.com/competitions/home-credit-default-risk/data.

- **application_train.csv**: training set that includes the TARGET variable
- **application_test.csv**: test set that does not include the TARGET variable

### collected_data/ 
This folder contains the data collected during the user study, together with scripts for cleaning and preprocessing the data.
- **prolific_export_demographics.csv**: this file contains the participants' demographics export from Prolific
- **LOGS**: there are 4 .csv files for each participant each, which are named using that participant's unique anonymised Prolific ID.
    - **_prequestionnaire.csv**: It contains participant's responses to pre-task questionnaire.
    - **_postquestionnaire.csv**: It contains participant's responses to post-task questionnaire.
    - **_training.csv**: It contains the results of integrating participants' feedback into the model and retraining it.
    - **interactions/<ProlificID>.csv**: It contains all the interactions of the participants with the user interface. More specifically the firing of the following callback functions is recorded in the .csv files:
        - APPLICATIONROW\_CLICKED\_Applications\_List:  Select an application
        - OKBUTTON\_CLICKED\_DECIDE\_MODAL\_Applications\_List: Give rating and weight (if desired)
        - apply\_refine\_search: Filter for an attribute
        - REVERTBUTTON\_CLICKED: Revert effects of last provided feedback instance
        - SORTING\_CLICKED\_Applications\_List\_Predicted Decision: Sort the Applications List for predicted decision 
        - SORTING\_CLICKED\_Fairness\_Metrics\_Attribute: Sort the Fairness Metrics Table for attribute
        - SORTING\_CLICKED\_Applications\_List\_Fairness: Sort the Applications List for fairness
        - SELECT\_ATTRIBUTES\_Fairness\_Metrics: Select an attribute to show in Fairness Metrics Table

### processed_data/
This folder contains processed data files and scripts used for data cleaning and preprocessing. Some of the .csv files were obtained from the repository associated with User Study 1 and can be found at https://github.com/evdoxiataka/HITL_AIfairness_study1/README.md.
- **checkingCollectedData.ipynb**: Code for cleaning and checking users' feedback.
- **feedback.ipynb**: Code for extracting participant feedback from log files, cleaning and preprocessing the data, and generating descriptive statistics on participants' interactions with the user interface.
- **demographics.ipynb**: Code for generating summary statistics on participants' demographic characteristics using demographic information collected through Prolific.
- **QuestionnaireInfoInCSV.ipynb**: Code for creating a single .csv file containing all participants' questionnaire responses.

### results/
This folder contains all files generated during the analysis of the collected data. The contents are organised into subfolders according to the feedback integration and model retraining approach used.

## code/
This folder contains 3 sub-folders: 

### dataset_model/
This folder contains the code used for machine learning model development. The notebooks should be executed in the order listed below.

1. **AI_Model_Training.ipynb**: This notebook contains the code used to train the AI model on the preprocessed dataset and generate predictions for the test set, consisting of the 100 loan applications presented to participants through the user interface.
5. **EvaluationTestSetInfo.ipynb**: This notebook code for calculating base rates and other summary statistics for the test dataset used to evaluate the models.

### analysis/
This folder contains the code used for the analysis. The notebooks should be executed in the order listed below.

1. **FeedbackIntegration_Training.ipynb**: This notebook contains the code used to integrate participants' feedback into the machine learning workflow, retrain the AI model, and evaluate fairness and predictive performance before and after feedback integration.  
2. **FeedbackIntegration_Analysis.ipynb**: This notebook contains the code used to analyse the results of integrating participants' feedback into the machine learning model.

### utils/
This folder contains Python utility modules used throughout the project for model training, data processing, and analysis.
