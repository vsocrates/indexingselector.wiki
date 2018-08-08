# NN_work: In Depth By File  

Description of all the files in the `NN_work` folder.

This section contains the brunt of the work from Summer 2018. We will ignore the `v1.0` folder. While it is important, it really will only need to be used once we get a model working. As mentioned previously, it contains a CNN and BOW implementation in pure TF. Therefore, all the files described below will come from the `v2.0` folder. 

### indv_journal_xml_generator.py

This file extracts articles from a larger pubmed output file based on the journal ID specified. 

_Inputs:_ `xml_file` - XML file, `jid_to_match` (journal ID)   
_Outputs:_ file with naming convention `jid_to_match`_`xml_file`.xml that contains all the articles from `xml_file` that have `jid_to_match`.   
_**Caveats:**_ The file that is output does not have proper XML structure. It needs to be adjusted by taking the `<PubmedArticleSet>` tag and placing it at the beginning and end of file. Everything else can remain the same.

