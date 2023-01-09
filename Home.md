Welcome to the com.castsoftware.uc.ms.applicationblocks.data.blackboxes wiki!
>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.        
The extension is published under GNU LGPL v3 open source license

>Urgent Notice : **Since 8.3.20** (see AIPCORE-1658 = Split blackboxing of SQL injection and C/S links used by the analyzer) this extension is not sufficient for .Net accurrate C/S links.    
Each `Database.write` should be also duplicated with a definition `Database.Link.    

# Table of content
- [Introduction](#introduction)
- [In what situation should you install this extension?](#situation)
- [CAST AIP versions compatibility](#AIPcompatibility)
- [Supported DBMS servers](#SupportedDBMS)
- [Configuration instructions](#Configuration)
- [Operation instructions](#Operation)
   - [Source preparation and analysis configuration instructions](#preparation)
   - [Analysis processing](#Analysis)
   - [Checks to be performed upon analysis](#Checks)
- [What results can you expect?](#expect)
   - [List of quality rules](#rules)
- [Known issues](#KnownIssues)
- [Limitations and potential enhancements](#Limitations)

<a name="introduction"></a>
# Introduction 
This extension provides a blackbox file used for C/S link resolution inside the .NET analyzer.     
This must be used even when the User Input Security Data Flow Analyzer is not enabled, since .NET Analyzer uses by default CASTIL for accurate C/S links resolution (dataflow mode).      

<a name="situation"></a>
# In what situation should you install this extension?
When your .NET application uses MS ApplicationBlocks Data to access the database.  
The Microsoft.ApplicationBlocks.Data library is a part of the Microsoft Data Access Application Block, which is a set of reusable software components that help developers build data access logic for applications.

There have been several releases of the Microsoft Data Access Application Block, each of which includes the Microsoft.ApplicationBlocks.Data library: 
* Data Access Application Block 1.0: This was the first release of the Data Access Application Block, which was `released in 2002`.  
* Data Access Application Block 1.1: This release was released in 2003 and included updates to the library's components.  
* Data Access Application Block 1.2: This release was released in 2004 and included updates to the library's components.  
* Data Access Application Block 2.0: This release was released in 2005 and included updates to the library's components.  
* Data Access Application Block 3.0: This release was released in 2006 and included updates to the library's components.  

How can one notice such a configuration is required ?   

1. When Microsoft ApplicationBlocks Data library assembly is referenced in a .csproj or .vbproj file.   

Sample for of .csproj referencing Microsoft.ApplicationBlocks.Data assembly:  
~~~xml
    <Reference Include="Microsoft.ApplicationBlocks.Data">
      <HintPath>..\dlls\net\Microsoft.ApplicationBlocks.Data.dll</HintPath>
    </Reference>
~~~

2. When a SQL access method from Microsoft ApplicationBlocks Data library is listed as not defined in the .NET analysis log :    

This is a Information type of message like the following:     
   `No implementation found for method "[Microsoft.ApplicationBlocks.Data]Microsoft.ApplicationBlocks.Data.SqlHelper.ExecuteNonQuery(System.String connectionString,System.String spName,params System.Object[] parameterValues)" at C:\CAST\AipNode\data\deploy\my_app\main_sources\....\MyDataAccess.cs (257,13)->(267,21)`

This message means that the .Net Analyzer encoutered a call of that method and it has neither an implementation (.i.e. a .cs source file) nor a definition (standard or custom) for the method ExecuteNonQuery of the class Microsoft.ApplicationBlocks.Data.SqlHelper.   

So the engine responsible to create accurate C/S links does not know it is a Database.link method.   
For each Database.link method defined, this engine tries to resolve the value of the parameter configured in the definition, and once resolved, creates assured C/S link to the tables, views and procedures found in the SQL statement.   

So when you read such Information message in log, you know there is a great chance you have a missing link to the database.  A configuration must be done, which is the purpose of this extension.   

3) Just searching in *.cs source code for `SqlHelper.Execute` pattern for instance:   
Search "SqlHelper.Execute" (192 hits in 30 files of 2028 searched)   
	Line 35:              return `SqlHelper.ExecuteDataset`(sConexao, CommandType.Text, query).Tables[0];    
        Line 778:             return ms.`SqlHelper.ExecuteReader`(Conexao, CommandType.Text, query.ToString());    
        Line 90: 	      int rowsAffected = `SqlHelper.ExecuteNonQuery`(Con.ConnectionString, CommandType.Text, strSQL);    


List of supported libraries and classes (partial support) for the last release :    

| Library name             | namespace or class               | promoted in AIP since V. |promoted in .Net Analyzer since V. |
| -------------------------|:-------------------------------- |:------------------------ |:--------------------------------- |
| MS ApplicationBlocks Data| Microsoft.ApplicationBlocks.Data.SqlHelper | not yet        |not yet                      |



Upside (not yet supported) :      none, as SqlHelper is the only class of this library.   





<a name="AIPcompatibility"></a>
# CAST AIP versions compatibility

This extension is compatible with **all AIP versions from 8.3.15** and above, and will be also in future versions.    
For .Net Analyzer, the definitions are required for accurate C/S links.   

<a name="SupportedDBMS"></a>
# Supported DBMS servers

This extension is compatible with the following DBMS servers (hosting the Analysis Service):

| CAST AIP release       | CSS3 | CSS4 | ProgreSQL on Linux |
| -----------------------|:----:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)  |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)   |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)    | 


<a name="Configuration"></a>
# Configuration instructions

Once registered, this extension is integrated to the normal process of CAST analysis.

<a name="Operation"></a>
# Operation instructions

<a name="preparation"></a>
## Source preparation and analysis configuration instructions
Follow the process described in [Dataflow SME kit](https://extend.castsoftware.com/V2/packages/com.castsoftware.labs.dataflow.sme.kit)

<a name="Analysis"></a>
## Analysis processing

Analysis will be conducted as follow:       
Follow the process described in [Dataflow SME kit](https://extend.castsoftware.com/V2/packages/com.castsoftware.labs.dataflow.sme.kit)    
You should define all methods encountered in the dataflow search, unless they will stop the search.    

<a name="Checks"></a>
## Checks to be performed upon analysis

As for any analysis, the following checks must be performed in order to ensure correct results:       
* Check the logs described below:     
**SecurityAnalyzer.log**     
1) Check that the custom blackbox named **`MS.ApplicationBlocks.Data.1.0.0`** (version will vary) has been loaded correctly as follow:              

At the begining of Security Analyzer log (in first 200 lines), or inside the .Net Analyzer log.   

2022-04-26 18:09:28,198 [1] `INFO  Adding blackbox` C:/CARL/carl_windows_2.0.0.20220103/extensions/com.castsoftware.uc.ms.applicationblocks.data.blackboxes.1.0.0\configuration\blackboxes\MS.ApplicationBlocks.Data.blackbox.xml    
2022-04-26 18:09:28,198 [1] `INFO  Validating MS.ApplicationBlocks.Data.1.0.0`

2) Check that the search **!!!Process flaw 7 of 22: SQL injection & Second order SQL injection** has couple of entrypoints (the number of calls to SQLi target methods (executeSql, .... This is the number of flaw searches.     
**`Tested= 0 entrypoints, Found= 0 flaws`**     would be the sign that either the application does not use MS ApplicationBlocks Data library directly, or that the blackbox did not apply correctly.    
  
Note: the number of searches varies depending on your AIP release. Could be 22, 23, 25,...,31, 32 : "of 22" is for AIP 8.3.15.    


<a name="expect"></a>
# What results can you expect?

Flaw searches for following QRs will be enabled for .NET applications using MS ApplicationBlocks Data library.     

"Avoid SQL injection vulnerabilities"   
"Avoid SQL injection vulnerabilities through API requests"   
"Avoid second order SQL injection"                  (do need a Database.read additional definition to work fully)   
"Avoid second order Regular expression injection"   (do need a Database.read additional definition to work fully)
"Avoid cross-site scripting (persistent)"           (do need a Database.read additional definition to work fully)
and more Second order QRs   


Starting from these newly defined targets, the searches will try to resolve the parameters and eventually find a tainted input.      

<a name="rules"></a>
## List of quality rules

none


<a name="KnownIssues"></a>
# Known issues

- none

<a name="Limitations"></a>
# Limitations and potential enhancements

- methods other than SQL access should be defined as collection, in order to favor DF engine not to stop on undefined methods (DF inside .NET Analyzer does not use on-the-fly algorithm not pass-through mode).    

-  define same SQL targets also for [cast#lib]Database.read, to enable correctly a series of QRs like "Avoid second order SQL injection". (QR new in AIP 8.3.15) 
        


## Release Notes

## Version 1.0.0 Release Notes
* Initial publication
* Defines 10 target methods for SQL injection and accurate C/S links    (out of a total of 67 methods)   

## Version 1.1.0 Release Notes
* TOBE   : add 2 methods, found in another application....    