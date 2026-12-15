# Laptop Price Prediction

A machine-learning app that estimates a laptop's price from its specifications: brand, type, RAM, CPU, GPU, storage, screen and more. It helps buyers and sellers check whether a price is fair.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)

## How it works

- Features are cleaned and engineered (for example, screen resolution and size become pixels per inch), and categorical fields are encoded.
- Several regression models are compared in `laptop-price-predictor.ipynb`; the best pipeline is saved as `pipe.pkl`.
- A Streamlit app (`app.py`) loads the pipeline and predicts a price from the specifications you choose.

![App screenshot 1](https://github.com/user-attachments/assets/eb5ede77-1494-4397-9d25-cb96ff0fcfc0)

![App screenshot 2](https://github.com/user-attachments/assets/9e65cdc2-3363-4b60-bb98-f48f4b9edbd4)

![App screenshot 3](https://github.com/user-attachments/assets/e9fff031-1b5f-4604-9196-6dea8653e185)

## Usage

```bash
git clone https://github.com/palakjain04/Laptop-Price-Prediction-Using-ML-and-Data-Science.git
cd Laptop-Price-Prediction-Using-ML-and-Data-Science
pip install -r requirements.txt
streamlit run app.py
```

Pick the laptop's specifications in the form and click **Predict Price** to see the estimate.

## Acknowledgments

Thanks to CampusX and Nitin Sir, and to the open-source libraries this project uses.

---

Made by [Palak Jain](https://github.com/palakjain04) · [LinkedIn](https://www.linkedin.com/in/palak-jain-06a75a218)
