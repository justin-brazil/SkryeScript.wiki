# Indexing Scripts

The file indexing process for SkryeScript is used for filtering, searching, and organizing text-based file data.  Parameters such as target directories and target file types can be configured to preference from the "Setup" screen 

# Indexing Process Outline

Builds index of scripts on launch

Scripts indexed using one of three methods:

1)      JustML headers (customized markup syntax)
2)      #TAGS line added to script
3)      Via filename

# Index Method I - JustMML Headers

JustML is a custom markup language used to tag text-based data for grouping and parsing and is the most robust option of the three indexing methods.   Each script is parsed for special [JustML headers](https://github.com/justin-brazil/JustML/blob/master/JustML%20-%20Header%20Definition.txt) that you place at the top of each of your scripts.

Additional information on JustML syntax can be found at: [the JustML project page on Github](https://github.com/justin-brazil/JustML/wiki)

SkryeScript includes bundled templates for writing new scripts and functions - these include JustML headers by default.  Template files are located in the project folder : "Template - New Script.ps1" and "Template - New Function.ps1"

# Index Method II - #TAGS Line

Simply add a `#TAGS line near the top of your scripts in order to create searchable/filterable tags.  

This method works well but is much less robust than JustML headers.

![Tagline Syntax](https://github.com/justin-brazil/SkryeScript/blob/master/Media/SkreyMS%20Tagline%20Syntax.png)

# Index Method III -  By Filename

File name parsing can be used in lieu of header-based data.  This method works for searching and sorting but lacks the flexibility and power of the header-based methods.  

Files are parsed via the following conventions:

![SkryeScript File Parsing Syntax](https://github.com/justin-brazil/SkryeScript/blob/master/Media/SkryeMS%20File%20Parsing%20Syntax.png)


#Tagging Your Data

Dealing with script sprawl and multiple script locations requires that you adopt some form of organization and methodology.  By adopting a framework such as
JustML (and using the built-in templates when writing new scripts and functions) your data will be much more accessible, although it does take a bit of effort upfront.

Try adding JustML headers to a small number of files and see how powerful it is.   You can use these headers on all scripts you create going forward (via the templates), and parse your existing scripts using the filename method, or sit down and update your existing scripts all at once using the JustML-BulkImport routing to automatically append JustML headers to the scripts in your library (downloaded separately).

A properly cataloged index is a marvelous thing and will serve you for years to come.


#Beyond the Index

SkryeScript is not only an application; it also provides a suggested methodology and a series of standards and templates that can be adopted by anyone who has been struggling with consistency and organization with their scripts.

If you’re looking for a tool to get organized with your scripts then check out the suggested standards and the packed “New Script” and “New Function” templates.  

If utilized, all logging, results output, script data storage, and disk locations will be handled automatically going forward, and SkryeScript is designed to integrate with these standards to allow you to leverage it as a workflow enhancement tool.









