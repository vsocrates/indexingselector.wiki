# Welcome to the indexingselector wiki!

Here, we will teach you how to use all of the various scripts and files in the repo. First, an overview.

## Overview

This repo was developed to train and test models to determine selectively indexed articles for integration into MEDLINE. We use data from past articles that have been determined to be in MEDLINE or not. These data files are **not** included in the repo. Below is a list of the directories, and their main functions. 

* _Data_Wrangling_ - various data manipulation scripts
* _Initial_Data_Exploration _- initial explorations, some visualizations and tables, and SVM and other classifiers
* _NN_work _- the bulk of the code, all the NNs
  * _v1.0_ - NNs primarily developed in TF (TensorFlow)
  * _v2.0_ - NNs developed in Keras (with TF backend)

Now we'll go in-depth into the important files that you need to continue training, testing, and refining models.

## Data Wrangling: In Depth
