# NN_work: In Depth By File  

Description of all the files in the `NN_work` folder.

This section contains the brunt of the work from Summer 2018. We will ignore the `v1.0` folder. While it is important, it really will only need to be used once we get a model working. As mentioned previously, it contains a CNN and BOW implementation in pure TF. Therefore, all the files described below will come from the `v2.0` folder. 

### test_keras.py

This file just tests Keras with some dummy data. **Not useful.**

_Inputs:_ `xml_file` - XML file, `jid_to_match` (journal ID)   
_Outputs:_ file with naming convention `jid_to_match`_`xml_file`.xml that contains all the articles from `xml_file` that have `jid_to_match`.   
_**Caveats:**_ The file that is output does not have proper XML structure. It needs to be adjusted by taking the `<PubmedArticleSet>` tag and placing it at the beginning and end of file. Everything else can remain the same.

## Main Neural Network Files  

### network_runner.py

**Important** This is the main gateway to all the other neural network models we want to run. 

_Inputs:_ There are a ton of inputs. We use `ArgumentParser` to decide various data loading and hyperparameters of the 4 different models that have been developed. **Make sure to look at the help documentation and default settings for all the arguments**. The main arguments that are required are: input data file, run number from SLURM (or number to save summary stats if you are running locally), and the type of model to use   
_Outputs:_ It will write to `stdout` the training, with various verbosity depending on the debug mode etc. Also, will save checkpoints, Tensorboard summaries, and entire models depending settings.   
_**Caveats:**_ None   

### indexCNN.py

This is the CNN inspired by [Kim](https://arxiv.org/pdf/1408.5882.pdf), taking primarily from [here](https://github.com/alexander-rakhlin/CNN-for-Sentence-Classification-in-Keras/blob/master/README.md), but with significant modifications. It only includes the abstract text (without title or any auxiliary information from MEDLINE).    

All inputs and outputs are specified in `network_runner.py`   

### indexCNNAux.py

This is the CNN implemented from [Kim](https://arxiv.org/pdf/1408.5882.pdf), taking primarily from [here](https://github.com/alexander-rakhlin/CNN-for-Sentence-Classification-in-Keras/blob/master/README.md). It includes a number of auxiliary pieces of information, all concatenated at the end before the dense layers. These are: the abstract text, journal title, article title, affiliation title, and keywords. They work to varying degrees. 

All inputs and outputs are specified in `network_runner.py`

### indexLSTM.py

This is a simple LSTM. It takes the word embeddings from the input data file and just passes them through an LSTM into a single Dense layer to classify. It only includes the abstract text (without title or any auxiliary information from MEDLINE).

_This hasn't been thoroughly tested since new parameters have been added due to poor performance._ All inputs and outputs are specified in `network_runner.py`

### indexLSTMAux.py

This is a simple LSTM. It takes the word embeddings from the input data file and just passes them through an LSTM into a single Dense layer to classify. It includes a number of auxiliary pieces of information, all concatenated at the end before the dense layers. These are: the abstract text, journal title, article title, affiliation title, and keywords. They work to varying degrees. 

_This hasn't been thoroughly tested since new parameters have been added due to poor performance._ All inputs and outputs are specified in `network_runner.py`

## Important Utilities for NN classes above

### globals.py

This file has all the globals that are set in `network_runner.py` as well as some extras used internally. No need to edit this unless you add something to the `ArgumentParser`.   

### data_utils.py

This file is quite dense, and should be split out into separate files. They include a number of utilities and the entry point from `network_runner.py` is the `data_load` function which does all of the data extraction, vocabulary building, and dataset generation for consumption through the index* NN files. This file may need some editing if we want to change data formats, etc. 

### vocab.py

This file contains the vocabulary processor that is used to generate the vocabulary, store it, keep track of occurrences and is used in the `Embedding` Layer in the NNs. It is derived heavily from [Preppy](https://github.com/LightTag/BibSample/blob/master/preppy.py) but with significant changes. For instance, we don't support saving the vocabulary or converting backwards. We also included a lot of preprocessing such as stop words, lowercasing, etc. depending on settings in `network_runner.py`.   

### confusion_matrix_classes.py  

These are simply all the extra stateful metrics we want to keep track of in our NN models. They include the confusion matrix values, Precision, Recall, and F1Score.   

### conditional_decorator.py  

This file was primarily used because we wanted to conduct a timing analysis using the `profile` module, but only depending on the `network_runner.py` settings. Thus, we needed a conditional decorator class.  

## Other NN classes

### indexCNNGridSearch.py  

This file was meant to make grid searching of hyperparameters easier for CNNs. _This file does not work and would require significant changes to the data format to work properly._ More details at the top of file.   

### KerasBatchClassifier.py  

Utility file to allow for grid searching, if it ends up being figured out.