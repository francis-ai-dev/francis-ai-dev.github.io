---
title: "Building and deploying my first Streamlit app"
permalink: /car-price-predictor/
---

# Building and deploying my first Streamlit app

My first Streamlit project was a used car price predictor. I built it as part of my AI Engineering course using the course starter code and a supplied scikit-learn model. The live app lets you enter vehicle details and get an estimated price. The current form offers selected Toyota and Honda models.

[Try the live app](https://car-price-predictor-tce9zsgquhkbcznpo3z2oj.streamlit.app/) · [View the GitHub repository](https://github.com/francis-ai-dev/car-price-predictor)

## How the app works

Streamlit turns the Python script into a form you can use in a browser. When you submit the form, the app passes the vehicle details to a saved scikit-learn pipeline. The pipeline prepares the inputs and returns an estimated price. The app uses `joblib` to load the saved pipeline from `model/model.joblib`, so it can make predictions as soon as the model loads.

<figure>
  <img src="/car-prediction-image.jpg" alt="The Streamlit car price predictor showing vehicle details and an estimated price" style="max-width: 100%; height: auto;">
  <figcaption>A completed prediction in the live Streamlit app.</figcaption>
</figure>

I also worked through the course’s Jupyter notebook to understand what happens before a model is ready to use. I loaded the car listings with pandas, followed the data-cleaning steps and split the data for training and testing. One error showed me how much the column types matter. The pipeline tried to calculate a median for a column containing car makes. I corrected the column selection so that `make` and `model` went through categorical preprocessing.

## Getting it to work in the cloud

The app initially failed to load the saved model because my Python environment had a different version of scikit-learn from the one used to save it. The warning in the log identified version `1.4.2`. A further error appeared when NumPy tried to restore part of the model. I got the app working locally with Python 3.12, scikit-learn `1.4.2` and NumPy `2.2.6`, then recorded the package versions in `requirements.txt`.

The first Streamlit Community Cloud deployment took much longer than I expected. The build log showed it was using Python 3.14 and trying to build NumPy from source. I redeployed with Python 3.12 selected in the deployment settings. Once the form appeared, I submitted a prediction through the live app to check that the model loaded and returned a price.

## What I’ll take into the next project

I’ll record the Python version and package versions as soon as I have a working setup. I’ll also test a prediction on the deployed URL before sharing it. That final test checks the whole path from the form in the browser to the model running on the server.

The part I’ll remember most is seeing the app return a price from its public URL. I could send someone a link and they could try the project for themselves.
