# Initial Data Exploration: In Depth By File

Description of all the files in the `Initial_Data_Exploration` folder.

### Naive_Analysis.ipynb

This file is the first exploration into the dataset and mostly just includes importing it, etc. There is some sklearn one-hot encoding being done, but nothing exciting. Not important to look at.

All inputs, outputs, and caveats will be described in the notebook. 

### journal_count.py

This file counts all the journals.

_Inputs:_ `xml_file` - XML file     
_Outputs:_ None, prints the number of journals   
_**Caveats:**_ None   

### journal_posneg_count.py

This file takes an input file and outputs the journal name, JID, number of positive and negative articles, and the broad category list. 

_Inputs:_ `xml_file` - XML file , `journal_data_fname` - file from Jim that contains most of the information for particular journals already extracted.   
_Outputs:_ `output_fname` - Output file with "short_name", "long_name", "pub_country", "language", "broad_list".    
_**Caveats:**_ Requires file from Jim.   
   
### journal_metadata_parser.py

This file is **incomplete** since we used Jim's version for the `journal_posneg_count.py` script above.  

### journal_list_pull.py

This file pulls "title", "medlineTA", "nlmID", "indexingStatus", "indexingTreatment", "indexingDateYear", "indexingDateMonth", "indexingDateDay" (not used anywhere)

_Inputs:_ `xml_file` - XML file     
_Outputs:_ `journalIDs.csv` output file with the above info   
_**Caveats:**_ None     