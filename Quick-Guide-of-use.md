# Classifying HEV sequences with “HEVsubtypingMEGAut.xlsx”. 

... and submitting it to GenBank/EMBL.

This guide helps you to classify HEV sequences, and optionally submit it to GenBank/EMBL. Please, always check the result of each step, and especially each detail of the final submission file – the responsibility for its quality will be always yours. Any suggestion to make this procedure more accurate will be highly welcome. Please, send it to: arielvina@yahoo.es . We assume you have more than a basic knowledge of MEGA and Excel (and Sequin, if you wish to submit the sequences).

You will need to insert your sequences in the HEV alignment, and analyze it with MEGA. In MEGA you will need to select the proper region and the “reference” sequences that will help you classified your sequences. In MEGA5 or MEGA6 you can use group files to group sequences and to select some and unselect others, prior an analysis that use this groups. You can also use group files as a way to quickly group or etiquette sequences in a tree windows. You can create these group files using “HEVsubtypingMEGAut.xlsx”. From this Excel file you can filter the sequences you wish to use in each analysis based on many criteria, such as the genomic region, classification, host, geographical region, etc. This file can help you too propagate the features of the HEV genome into yours sequences to build a submission to GenBank or EMBL.

## Add yours sequences to the alignment.
1.	Select in MEGA5(6) in the HEV alignment a reference sequence you expect to be similar to yours, being longer. Make a Copy of it (duplicate it). We routinely use FJ705359 (wbGER27).
2.	Import your sequences next (below) to the duplicate sequence.
3.	Automatically align with the duplicate reference sequence, selecting the option “Keep Predefined Gaps” (you may need to do pair wise only alignment).
4.	Manually correct the duplicate with the “original”. Carefully insert gaps into your small alignment conserving it but simultaneously correcting the positions in the big alignment. Check the correctness of the aa alignment too. Strongly avoid insertions of columns of gaps into the big alignment. 
5.	Delete the duplicate copy.
6.	Save the alignment with a new name (FASTA format).
7.	Open it in analysis mode.

## Classify your sequences (genotype, subtype)

8.	Select in the sheet “Regions” of “HEVsubtypingMEGAut.xlsx” the name of the genomic region you want to analyze.  If you want to analyze some other region you can “manually” enter into the corresponding cells the position of beginning and end. This usually are the beginning and end of your sequences in the alignment (for which you can use [the macro `SelectThisSeqRegion`](https://github.com/qPCR4vir/HEV/wiki/Select-This-Seq-Region---Macro)), but possible an interior region of yours choice (always without primers sequences). This will apply a filter in the sheet “Seq-class”. Optionally apply any other filter to the sequences.  
9.	Select and copy the entire column headed “Selected” and paste it into a new text file (recommended end of the file name “*.select.group file.grp.txt”)
10.	Call the “Data/Select & Edit Taxa-Groups” dialog of the MEGA5 Data Explorer, unselect “All” sequences, Import Groups from the group file, add yours sequences into the group “Selected” and check this entire group.
11.	Import any another group file of your preference (with subtypes or with etiquettes). Close dialog.
12.	Call the “Data/Select & Edit Genes-Domains” dialog of the MEGA5 Data Explorer. Create and select a new domain with the same beginning and end of the previously selected region 
13.	Check all the sequences of interest are checked, and that no sequences without nucleotide in this region are checked.
14.	Perform the Phylogenetic analysis of your preference and create a tree.
15.	Edit the tree, importing alternatively all your preferred group files and grouping clade of sequences into subtrees, and name it with the genotypes, groups of subtypes, subtypes or other forms of classification.
16.	Export the group file of the resulting edited tree.
Update the “HEVsubtypingMEGAut.xlsx” file
17.	Copy the sequences names from the MEGA align into the MEGA name column of the “Seq-class” sheet. Alternatively you can copy and paste this information from the group file exported from the edited tree.
18.	Fill in as much information as you can in white-headers columns, mainly from A to Q (the head-colored columns will be automatically filled).
19.	Additionally fill in columns CE (organism) to CM (note) with information to be use during sequence submission  

## Prepare subalignment with new sequences to submit to GenBank or EMBL.

20.	In MEGA (from the **Sequence Data Explorer** NOT the **Alignment Explorer**) select FJ705359 and the sequences you want to submit (visualize all letter not only "non consensus").
21.	Export it in NEXUS format (menu Data/Export Data...)
22.	In “HEVsubtypingMEGAut.xlsx” Organize and/or filter the items to made possible to copy the information about the sequences to submit plus FJ705359 from the last columns (“Seq_ID”) to (“name”) of the “Seq-class” sheet
23.	Paste that in a text document. Include at beginning the headers of the copied columns (copy/paste too) and the corresponding information for FJ705359. Save this file to be use to import Source Modifiers for an alignment in Sequin.
24.	Check you have the file Feature accFJ705359.txt. It has the content of the “Feature_accFJ705359” region of the “Feature” sheet of the “HEVsubtypingMEGAut.xlsx”(saved as text file) (http://www.ncbi.nlm.nih.gov/Sequin/table.html#Table)

##Use of Sequin
Check you has downloaded and installed [Sequin. (from NCBI) - Tested: version 13.](http://www.ncbi.nlm.nih.gov/Sequin/download/seq_download.html). Run it.

25.	Select  DB for submission:  GenBank (you can change to EMBL during a future reload of this data)
26.	Start New Submission
27.	Fill in submission information or File->Import the submitter Info from an select a previously exported file (txt file but with ASN.1 content) and edit to adapt to a new submission. Next Form >>
28.	Select Normal submission. Next >>
29.	In **Submission Type** select option **Phylogenetic Study**. Now you can select in **Sequence data format** option **Alignment** for format NEXUS (Using filters, MEGA5 export in NEXUS format, not in FASTA. In **Submission category** Select **Original submission**. Next Form >>
30.	**Import Nucleotide Alignment** from your subalignment file, previously exported from MEGA in NEXUS format. Ignore error about missing organism information. Next Form >>
31.	Select sequencing method (for direct PCR sequencing: usually Sanger dideoxy sequencing and raw sequence reads). Next Page >>
32.	**Import Source Modifiers** your text file. Ignore message about some field duplication
33.	For Annotation you can select “none”, no title and Prefix title with organism name. Next Form >>
34.	Continue to record view
35.	Cancel “Far pointer…”
36.	File -> Open…  and select  file “Feature accFJ705359.txt”.
37.	Select accFJ705359. Edit -> Feature Propagate…   From accFJ705359, All features to yours sequences.
38.	Edit -> Alignment Assistant… Expand the features for all sequences. Check and correct any error during feature propagation in nucleotide and amino acid sequences.
39.	You can change the title of each sequence: Annotate -> Descriptors -> Title to add genomic region or other information and make it unique and uniform. The database staff will probably change it. 
40.	File -> Save as… with a temporary name.
41.	Search -> Validate will help find errors. It can exist a rigorous way of getting rid of all errors, correcting it. After that you can File -> Prepare submission, save a file, and send it to gb-sub@ncbi.nlm.nih.gov with some comment. But I have not a better suggestion than the following:
42.	Edit -> Sequence Deletion Tool. Delete accFJ70535 and all the corresponding proteins.
43.	File -> Prepare submission, ignore errors and save a file, eliminating the alignment. 
44.	Reopen this file. Accurately eliminate all the errors you see after Search -> Validate
45.	File -> Prepare submission, save a file, and send it to gb-sub@ncbi.nlm.nih.gov with some comment.
46.	Alternatively you can reopen this file for submission to EMBL and File -> Export EMBL. This new file can be use during submission to EMBL.  

Description of the columns:

