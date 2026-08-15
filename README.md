# Loan Predictor & Risk Analyzer

An ML-powered web app that predicts loan approval and repayment risk from applicant financial data, built to help lenders make faster, data-driven decisions — like a "financial weather app" for credit risk.

## Overview

This project uses a trained classification model to estimate a loan applicant's approval likelihood and default risk based on financial and demographic inputs. It's deployed as an interactive Streamlit app so predictions can be generated in real time without writing any code.

## Features

- Interactive sliders and dropdowns for applicant inputs: number of dependents, education, employment type, annual income, loan amount, loan duration, and CIBIL score
- Real-time risk/approval prediction on submission
- Trained and serialized ML model loaded via `.pkl` files for fast inference
- Clean, simple UI built with Streamlit — no setup needed beyond running one command

## Tech Stack

- **Language:** Python
- **ML/Data:** Scikit-learn, Pandas, NumPy
- **Visualization:** Matplotlib, Seaborn
- **App/UI:** Streamlit
- **Database:** MySQL
- **Model storage:** Pickle (`.pkl`)

## How It Works

1. User enters applicant details (income, loan amount, CIBIL score, dependents, education, employment status, loan duration) via the Streamlit interface
2. Inputs are preprocessed and passed to the pre-trained model (`model.pkl`)
3. The model outputs a prediction — approval status and/or risk classification
4. Result is displayed instantly in the app
