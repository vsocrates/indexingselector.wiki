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



