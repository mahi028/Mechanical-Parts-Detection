# Mechanical Parts detection

## PROBLEM STATEMENT

Given images of an instance of SolidWorks software’s Graphic Area, we need to count the number of mechanical parts in it. 

## DATA

Any model is as good as the data it’s trained on.\
The data we are given consist of images and corresponding labels and bounding boxes which can be used to train a machine learning model to predict the number of mechanical parts in present in them.

Each image may consist of mechanical parts like bolts, locating pins, nuts and washers.\
Labels consists of individual counts for these parts in each image. \
Bounding Boxes consists spatial location information for these parts.

## MODEL

The model I used is YOLO (You Only Look Once). The intuition is to use the bounding box information to train an object detection model and count the predicted bounding boxes during inference for each image. \
This gives the model a solid understanding of objects and its positions.

**Note:** The dataset was provided by [SolidWorkds AI Hackathon](https://www.kaggle.com/competitions/solidworks-ai-hackathon/overview) organizers for training and testing.\
The python runtime is standerd kaggle runtime. If using on other machines, please install required libraries and change the dataset path, output paths and GPU device info in the notebook.

> For Detailed Analysis on data and model, please see [Presentaion PPTX](presentaion.pptx)\
> For details on data and training pipelines, please see [Notebook](notebook.ipynb)\
> Competetion details and Dataset at [SolidWorkds AI Hackathon](https://www.kaggle.com/competitions/solidworks-ai-hackathon/overview)