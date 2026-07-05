# Final Project — Data Science in Cyber

## Project Description
This repository contains the final project for the Data Science in Cyber course. The project critically evaluates the survey article "Adversarial Machine Learning: A 20-Year Survey of Attacks, Defenses, and Standards". It includes a comprehensive PDF report analyzing the article's claims, methodology, and relevance to cybersecurity. Additionally, it provides an executable Python notebook that demonstrates feature engineering, model training, evaluation, and a simulated adversarial evasion attack on a synthetic Intrusion Detection System (IDS) dataset.

## Links
- **Selected Article:** [Adversarial Machine Learning: A 20-Year Survey of Attacks, Defenses, and Standards](https://ieeexplore.ieee.org/) *(Note: This is a 2025 survey paper provided via PDF)*
- **Original GitHub Repository:** N/A (The selected source is a survey paper without an accompanying repository. The code in this repository is original work created for this project.)

## Execution Instructions
1. Ensure you have Python 3.8+ installed.
2. Install the required dependencies:
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn xgboost jupyter
   ```
3. Open the Jupyter Notebook:
   ```bash
   jupyter notebook Data_Science_Cyber_Project.ipynb
   ```
4. Run all cells sequentially. The notebook will automatically generate the synthetic dataset, perform EDA, engineer features, train the models, and simulate the adversarial attack.

## Dataset Source
Due to the nature of the selected survey article, a **synthetic cybersecurity dataset** was programmatically generated within the notebook. The dataset simulates network traffic features (duration, byte counts, error rates) for an Intrusion Detection System (IDS) to demonstrate the required data science and adversarial concepts.
