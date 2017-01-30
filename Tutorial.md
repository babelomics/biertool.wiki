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

*You can manage the family and preview conections in a _Family Tree_. When the family is conected, you can save it and then the family is saved in _Families_ tab. 

![biertool_manage_family](images/biertool_manage_family.png)


### Variant Browser
    - After select samples or a family, you can see them in _Variant Browser_.

![biertool_variant_browser](images/biertool_variant_browser.png)

    - This is a general first view of detected variants. Next step for each user is defining his own strategy of filtering according to his interests.


### Contact
To report an error or suggestion, please contact us at: babelomics@cipf.es
