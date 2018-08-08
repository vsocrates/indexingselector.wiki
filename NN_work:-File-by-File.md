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

