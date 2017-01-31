Biertool is the new interface for the variant prioritization tool.

This section explains how to use  main tasks for Biertool.
 - On the right top of home page, there are two buttons _Login_ and _Sign up_, and a help option that contains: _documentation_ and _tutorial_.

![biertool_login](images/biertool_login.png)

- After logging in, other options can be visualized on the top of main page.

![biertool_home](images/biertool_home.png)

 - To create a new account in Biertool, you only have to click **sign in**. It will appear a new window where you can select **new account** and fill in some fields.
It is free. Once your account is created you can log in into a private session. All the files you upload will be saved there and will appear in the next session.
 - We'll see the different functionalities of the tool.


### Loading Files
From _Study Browser_ you can:
- Create a Project
- Create a Study: You can choose the study type: Family, Case/Control, Paired... Each study type will has different priorization options (filters) in Variant Browser. Only in Family study type it's posible manage and connect families.
- Upload Files: The input is a **VCF file**: **individual VCF** file for only one sample or **multisample VCF** file for several samples (families or group of cases /controls). 

![biertool_upload](images/biertool_upload.png)

You must click in Upload button and a new window will open. You can choose a VCF file and wait to finish the validation. If there is no errors in your file,then you can click in Upload and the VCF will load and begin automatic indexing. If there are one or more errors can not load the file, you must correct the errors shown in errors tab. If there is more than hundred errors, validation is stopped automatically. There is also a stop button and a revalidate button.

![biertool_indexing](images/biertool_indexing.png)

### Select Samples or Connect and select a family
   - After uploading VCF file, you have two options:
* You can select one or more samples, in _Samples_ tab, from one or more VCF in READY status to see them in _Variant Browser_.

![biertool_select_samples](images/biertool_select_samples.png)

* You can select a family, in _Family_ tab, to see it in _Variant Browser_. If you double click in the family, you can view the family tree preview. 

![biertool_select_family](images/biertool_select_family.png)

   - For **Create a Family** you must select one or more _Samples_ from one or more VCF in READY status and click in _Connect Family_:

![biertool_connect_family](images/biertool_connect_family.png)

* You can manage the family and preview conections in a _Family Tree_. When the family is conected, you can save it and then the family is saved in _Families_ tab. 

![biertool_manage_family](images/biertool_manage_family.png)


### Variant Browser
   - After select samples or a family, you can see them in _Variant Browser_. 
On the left top of the page you can find three buttons: 
_Filters History_: Save the last twenty filters used.
_Clear_: Clean filter form.
_Search_: Apply the filters that are now in the form.

Under the buttons, on the left, you can see the _filter form_ that contains all the Biertool filters. They will be explained in the next section of this tutorial.

On the right, there are all the variants found by your filters. If you select a row in this table, you can view the _Variant Data_ below, that will be explained in following sections.

![biertool_variant_browser](images/biertool_variant_browser.png)

   - This is a general first view of detected variants. Next step for each user is defining his own strategy of filtering according to his interests.


### Filtering options
There are several filters to define the best strategy of variant selection. It is possible to choose one or more of several filtering options at the same time: 

 - **Inheritance**: (Only it is shown in _Family_ studies) This intuitive filter that allows reproducing any familiar pedigree with any inheritance model. Also case-control or sporadic de novo mutational diseases can be analysed in this framework. Biertool also manages efficiently _missing values_ (by default Biertool shows variants with 0 missing values for genotypes, but you can modify this parameter). We only have to select the possible genotypes for each sample. 

If you are working with a conected family, you can choose the type of inheritance (dominant, recessive, linked to X or linked to Y) and the genotypes are selected automatically, although you can change this options if you think that it is wrong.

![biertool_inheritance](images/filters/biertool_inheritance.png)

 - **Somatic**: (Only it is shown in _Paried_ studies) You can choose Somatic or Germinal samples and search intersection.

![biertool_somatic](images/filters/biertool_somatic.png)

 - **Position**:

![biertool_position](images/filters/biertool_position.png)

+ Region: Several possibilities to define a region:
       - _Only one chromosomal region_: 1:1-10000000  
       - _Several regions_ (separated by comma):  1:1-10000000, 2:1-10000000  
       - _Some chromosomes_(separated by comma): 4,5,8 
+ Gene: Only variants for a group of genes. Example: BRCA2,PPL (separated by comma). Also you can manage genes in _Gene Panel Browser_.

![biertool_gene](images/filters/biertool_gene.png)

+ SNPId: Example: rs9988179,rs140361978 (separated by comma)

 - **Type**: SNV, INDEL, CNV, MNV, SV

![biertool_type](images//filters/biertool_type.png)

 - **Population frequencies**: This filter is based on known population frequencies, including several subpopulations:
+ 1000 Genomes Phase 3: [1000 Genomes](http://www.1000genomes.org/)
+ ESP 6500: [Exome Variant Server](http://evs.gs.washington.edu/EVS/) 
+ ExAC: [Exome Aggregation Consortium] (http://exac.broadinstitute.org/)

![biertool_population](images/filters/biertool_population.png)

 - **Protein substitution scores**:
+ [SIFT](http://sift.jcvi.org/)
+ [PolyPhen](http://genetics.bwh.harvard.edu/pph/index.html)
+ [CADD](http://cadd.gs.washington.edu/)

![biertool_scores](images/filters/biertool_scores.png)

 - **Conservation**: Set pathogenicity thresholds.
+ PhastCons is a program for identifying evolutionarily conserved elements in a multiple alignment, given a phylogenetic tree.
+ PhyloP scores measure evolutionary conservation at individual alignment sites

![biertool_conservation](images/filters/biertool_conservation.png)

 - **Consequence types**: Effect. Selecting one or multiple [consequence type](http://www.ensembl.org/info/genome/variation/predicted_data.html). It is possible uncheck or selecting several effects at the same time. The terms are sorted by the [IMPACT] (http://www.ensembl.org/Help/Glossary?id=535) rating of the severity of the variant consequence (high, moderate, low or modifier).

![biertool_CT](images/filters/biertool_CT.png)

 - **Gene ontology**: [GO] (http://geneontology.org/)

![biertool_GO](images/filters/biertool_GO.png)

 - **Human Phenotype Ontology**: [HPO] (http://human-phenotype-ontology.github.io/)

![biertool_HPO](images/filters/biertool_HPO.png)

 - **Diagnostic by disease**:

![biertool_disease](images/filters/biertool_disease.png)

 - **Tissue**: 
   - http://www.proteinatlas.org/
   - https://www.ebi.ac.uk/gxa/home

![biertool_tissues](images/filters/biertool_tissues.png)


### Variant Data

Under the table of variants you can find more information about a selected variant.

- First tab _Overview_ shows a graph about protein substitution scores and conservation scores.

![biertool_overview](images/data/biertool_overview.png)

- Second tab _Genomic context_ shows the Genome Viewer. 

![biertool_gv](images/data/biertool_gv.png)

- Third tab _Pop.Frequencies_ shows all frequencies asociated to the selected variant, in table format and in graph format. 

![biertool_popFreq](images/data/biertool_popFreq.png)

- Fourth tab shows the _Phenotype_ information for each variant:

![biertool_phenotype](images/data/biertool_phenotype.png)

- Fifth tab shows the _Effect_ information for each variant:

![biertool_effect](images/data/biertool_effect.png)

- Sixth tab shows the _HPO_ information for each variant:

![biertool_hpoinf](images/data/biertool_hpoinf.png)


### Contact
To report an error or suggestion, please contact us at: babelomics@cipf.es
