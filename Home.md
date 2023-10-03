Welcome to the com.castsoftware.labs.mips.report wiki!

>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST Labs Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.        
The extension is published under GNU LGPL v3 open source license

***

# Table of content
- [Introduction](#introduction)
- [In what situation should you install this extension?](#situation)
- [CAST AIP versions compatibility](#aipcompatibility)
- [Supported DBMS servers](#supporteddbms)
- [Configuration instructions](#configuration)
- [Operation instructions](#Operation)
   - [Source preparation and analysis configuration instructions](#preparation)
   - [Analysis processing](#analysis)
   - [Checks to be performed upon analysis](#checks)
- [What results can you expect?](#expect)
   - [List of custom objects](#objects)
   - [List of links between custom objects](#links)
   - [Sample graphical view in Enlighten](#graphical)
   - [List of quality rules](#rules)
- [Known issues](#KnownIssues)
- [Limitations and potential enhancements](#limitations)
- [Release Notes](#rn)

<a name="introduction"></a>
# Introduction 
This is an extension for generating MIPS report for Mainframe(/cobol) applications.

<a name="situation"></a>
# In what situation should you install this extension?
If your application consists of Mainframe(/Cobol) use this extension to generate excel report comprising the MIPS violations. Prerequisite: Install com.castsoftware.mips-redux-index extension.

Use Cases of Extension:
- 
Generate MIPS Violations report.

<a name="aipcompatibility"></a>
# CAST AIP versions compatibility

This extension is compatible with all AIP versions from 8.3.21, and will be also in future versions.
It has been tested with:    
- CAST AIP 8.3.53

<a name="supporteddbms"></a>
# Supported DBMS servers

This extension is compatible with the following DBMS servers (hosting the Analysis Service):

| CAST AIP release       | CSS3 | CSS4 | PG on Linux|
| -----------------------|:----:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)  |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)   |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)    | 



<a name="configuration"></a>
# Configuration instructions

Once registered, this extension is integrated to the normal process of CAST analysis.

<a name="operation"></a>
# Operation instructions

* Download the extension from CAST Extension Downloader
  * The CAST Extension Downloader is provided along with the CAST Installation
* Install with CAST Server Manager
  * Installing an extension with new CAST Schemas
    * Launch CAST Server Manager from windows start menu and connect to the CAST Storage Service or commercial RDBMS that   is hosting your existing CAST schemas.
    * Click Schema Installation or Database Installation on the toolbar
    * Select either Application Analytics platform installation or Additional Analysis platform as per your requirements, then click Next.
    * If you have downloaded any extensions with the CAST Extension Downloader (i.e. you have extensions located in %PROGRAMDATA%\CAST\CAST\Extensions), you will see Select Extension to Install view
    * You now need to choose the Version you would like to install with CAST Server Manager. To do so use the drop down list in the Version column
    * Once extension is selected for installation, click the Next button to continue.
    * The CAST schema installation options will now be displayed.
    * Click to Proceed to start the installation.
    * On completion of the CAST schema installation process, your chosen extensions will also have been installed
* Installing an extension with existing CAST schemas
  * Launch CAST Server Manager from the Windows Start menu and connect to the CAST Storage Service or commercial RDBMS that is hosting your existing CAST schemas.
  * Existing CAST schemas are listed in the CAST Server Manager window - if they have been installed as a "combined" installation (i.e. all at the same time) then they will be grouped together. Schemas that have been installed separately, will be listed separately.
  * You must install the extensions to all the schemas used by your target Application
Simply right click the "combined group" schema and then select Manage Extensions, you will see Select Extension to Install view
  * You now need to choose the Version you would like to install with CAST Server Manager. To do so use the drop down list in the Version column
  * Once extension is selected for installation, click the Next button to continue
  * The CAST schema installation options will now be displayed
  * Click to Proceed to start the installation
  * On completion of the CAST schema installation process, your chosen extensions will also have been installed

With Console, just INCLUDE the extension from the Available tab


<a name="preparation"></a>
## Source preparation and analysis configuration instructions
NA

<a name="analysis"></a>
NA

## Checks to be performed upon analysis

After snapshot, Report will be generated in the LISA folder.

<a name="expect"></a>
# What results can you expect?
After Snapshot run:
![AFTERSNAPSHOT](https://github.com/CAST-Extend/com.castsoftware.labs.mips.report/blob/master/After_Snapshot.png)

A report is created in CAST LISA folder with name "appname_MIPS_VIOLATIONS_%Y%m%d_%H%M%S.xlsx".

![SampleReport](https://github.com/CAST-Extend/com.castsoftware.labs.mips.report/blob/master/MIPS%20Sample%20report.png)

After analysis, "Application_Name_MIPS_VIOLATIONS_%Y%m%d_%H%M%S.xlsx" file will available in execute tab in CMS.
Same is available in Console too.

![SampleReport1](https://github.com/CAST-Extend/com.castsoftware.labs.mips.report/assets/43200244/9ad3a834-da91-4a41-acac-a3ba2a01a3af")

Report consists of following columns:
1. Metric ID
2. MIPS Category
3. MIPS Quality Rule
4. Object ID
5. Violated Object Name
6. Object Full Name
7. Object Type
8. Impacted Transaction Name

## List of links between custom objects
none

<a name="graphical"></a>
## Sample graphical view in Enlighten
none

<a name="rules"></a>
## List of quality rules
none


<a name="knownIssues"></a>
# Known issues

- none

<a name="limitations"></a>
# Limitations and potential enhancements
NA

<a name="rn"></a>
# Release Notes

## Version 1.0.0 Release Notes
* Initial version created by Cast labs Community.

## Version 1.0.2 Release Notes
* Updated MIPS TAG.