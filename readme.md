
**Contributor**
- Nayan Adani @nayanadani
- Al-hussini Mohammed @Prometheussssss
  
[Github- team-project](https://github.com/EPFL-BIO-210/BIO-210-22-team-10)

---
# Project: Introduction to Machine Learning
---
## Project description
Liquid chromatography is a method to detect drugs in human tissues and biofluids, for example, the cocaine concentration in urine. In a liquid chromatography experiment, each drug can be identified by its so-called retention time (RT). The retention time depends critically on the chemical properties of the drug and the exact configuration of the chromatography within a particular laboratory. For a new drug, the retention time can be measured experimentally by obtaining a clean sample of the new drug and directly measuring its retention time on the chromatography setup in a given laboratory. Alternatively, since the RT depends on the chemical structure, one could measure the retention time on one machine, determine the molecular structure of the new drug and predict the retention time on other machines based on the chemical features of the new drug. This is what we will do in this project. We have the molecular structure of many drugs in the SMILES format together with the retention times measured in different laboratories, on different chromatography platforms. We can either use the SMILES notation directly or domain-specific features, like circular fingerprints or CDDD embeddings, to fit machine learning models that predict the retention times.

## Results
This project was part of a private Kaggle competition during the Machine Learning for SV course at EPFL, and our prediction rank 2nd on 41 groups of 2 peoples competing. We obtained maximum grades and a it gives me the opportunity to obtain a TA job in ML the next year.

## Requirements

For the project you will need to include the numpy, matplotlib, pandas, pytorch, rdkit, optuna, warnings, seaborn, copy, sklearn.

**Python** = 3.9.13

**Matplotlib**

>Python has strong support for plotting with
$matplotlib.pyplot$ is a state-based interface to matplotlib.

<code> pip install matplotlib </code>

**Numpy**

>The fundamental package for scientific computing with Python

<code> pip install numpy </code>

**Pandas**

>BSD-licensed library providing high-performance, easy-to-use data structures and data analysis tools for the Python programming language.

<code>% pip install pandas</code>


**torch**

>It's useful for the neural network. 

<code>% pip install torch </code>

**rdkit**

>It's useful to obtain new features using SMILES. 

<code>% pip install rdkit </code>

**optuna**

>It's useful to tune hyperparameters. 

<code>% pip install optuna </code>

**warnings**

>It's useful to delete unwanted message. 

<code>% pip install pytest-warnings </code>

**seaborn**

>It's useful for plotting the data. 

<code>% pip install seaborn </code>

**copy**

<code>% pip install copy </code>

**sklearn**

<code>% pip install sklearn </code>

**Bayesian-Optimization**

<code>% pip install Bayesian-Optimization </code>


---
# ORGANIZATION
---
Our code is organized in 6 parts : 
> 1. loading, exploration and visualisation of the data,
> 2. preprocessing, cleaning and feature engineering,
> 3. training and tuning a linear method, e.g. with regularisation
> 4. training and tuning of at least one non-linear method,
> 5. creation of the submission

---
# RUN
---
To run the code you only have to run all cells in the order up to down. At the end our model submission will be created in a csv file ( the last cell create the submission, it work on VS code but we cannot anticipate how it work on your server).
Our code is reproducible, we use seed = 42






