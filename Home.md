# Welcome to the indexingselector wiki!

Here, we will teach you how to use all of the various scripts and files in the repo. First, an overview.

## Installation for Development

Example below assumes you have python 3.5 and pip. May work for other versions of python 3. 

~~~~ 
git clone https://github.com/vsocrates/indexingselector.git
cd indexingselector
pip install -r requirements.txt

python network_runner.py [whole bunch of params, see program_tags.txt] 
~~~~~

## Overview

This repo was developed to train and test models to determine selectively indexed articles for integration into MEDLINE. We use data from past articles that have been determined to be in MEDLINE or not. These data files are **not** included in the repo. Below is a list of the directories, and their main functions. 

* _Initial_Data_Exploration_ - initial explorations, some visualizations and tables, and SVM and other classifiers
* _Data_Wrangling_ - various data manipulation scripts
* _NN_work_ - the bulk of the code, all the NNs
  * _v1.0_ - NNs primarily developed in TF (TensorFlow)
  * _v2.0_ - NNs developed in Keras (with TF backend)

Now we'll go in-depth into the important files that you need to continue training, testing, and refining models. Click below for each of the folders: 

_[Initial_Data_Exploration](https://github.com/vsocrates/indexingselector/wiki/Initial_Data_Exploration:-File-by-File)_  
_[Data_Wrangling](https://github.com/vsocrates/indexingselector/wiki/Data_Wrangling:-File-by-File)_  
_[NN_work](https://github.com/vsocrates/indexingselector/wiki/NN_work:-File-by-File)_  

