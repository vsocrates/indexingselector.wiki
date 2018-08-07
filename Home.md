# Welcome to the indexingselector wiki!

Here, we will teach you how to use all of the various scripts and files in the repo. First, an overview.

## Overview

This repo was developed to train and test models to determine selectively indexed articles for integration into MEDLINE. We use data from past articles that have been determined to be in MEDLINE or not. These data files are **not** included in the repo. Below is a list of the directories, and their main functions. 

* _Data_Wrangling_ - various data manipulation scripts
* _Initial_Data_Exploration_ - initial explorations, some visualizations and tables, and SVM and other classifiers
* _NN_work_ - the bulk of the code, all the NNs
  * _v1.0_ - NNs primarily developed in TF (TensorFlow)
  * _v2.0_ - NNs developed in Keras (with TF backend)

Now we'll go in-depth into the important files that you need to continue training, testing, and refining models.

## Data Wrangling: In Depth By File

#### indv_journal_xml_generator.py

This file extracts articles from a larger pubmed output file based on the journal ID specified. 

_Inputs:_ `xml_file` - XML file, `jid_to_match` (journal ID)   
_Outputs:_ file with naming convention `jid_to_match`_`xml_file`.xml that contains all the articles from `xml_file` that have `jid_to_match`.   
_**Caveats:**_ The file that is output does not have proper XML structure. It needs to be adjusted by taking the `<PubmedArticleSet>` tag and placing it at the beginning and end of file. Everything else can remain the same.

#### journal_broad_generator.py

This file extracts separates files by broad categories (medical history, chemistry, physics, and nuclear) when given an input file and another file to retrieve journal IDS by category (not in repo).

_Inputs:_ `xml_file` - XML file, `journal_id_categorized_fname` (journal ID list ordered by above category listing and separated by empty line) , `chem_fname` etc. all named as output files for each category respectively.  
_Outputs:_ 5 files as named above with the articles from the journals specified in `journal_id_categorized_fname`.  
_**Caveats:**_ The file that is output does not have proper XML structure. It needs to be adjusted by taking the `<PubmedArticleSet>` tag and placing it at the beginning and end of file. Everything else can remain the same.

#### w2v_dim_reducer.py

This file just deletes the last _x_ dimensions of a given word2vec model. However, **don't use it** since this is not how w2v works and your model won't work properly.

#### pmi_analysis.py

This file calculates the occurrences of words in the positive, negative, and total dataset. It saves these to a file and then calculates the [PMI Scores](https://en.wikipedia.org/wiki/Pointwise_mutual_information) for each one, and saves both those lists to files too.

_Inputs:_ `xml_file` - XML file, `word_freq_file` if this script has already been run on a dataset before  
_Outputs:_ word frequencies (if not already given) with name `xml_file`_word_freqs.txt, positive example PMI scores with name `xml_file`_pos_pmi.txt, negative example PMI scores with name `xml_file`_neg_pmi.txt   
_**Caveats:**_ None

#### pos_neg_language_model_analyzer.py

This file calculates the cosine similarity between the positive and negative vocabularies in a dataset. 

_Inputs:_ `xml_file` - XML file  
_Outputs:_ None, prints cosine similarity value.   
_**Caveats:**_ None

#### tsne_doc2vec.py

(Currently broken) This file takes an input xml file and trains a doc2vec model on it. It then saves it as a document and converts the d2v model to a tensor to be uploaded and visualized in [https://projector.tensorflow.org/](https://projector.tensorflow.org/). 

_Inputs:_ `xml_file` - XML file  
_Outputs:_ saved doc2vec model with naming convention `xml_file`_doc2vec_50dim.w2v. With same naming convention, two files for metadata and tensors.   
_**Caveats:**_ Broken...



