# JustML Markup Language

JustML is an original markup language created by Justin Brazil designed to allow the parsing, indexing, sorting, and rendering of structured data.  It is comprised of two components: a formalized header structure, and a structured text body syntax.

# JustML Header

A JustML header can be added to the top of any text file in order to add detailed metadata that can later be parsed, filtered, and searched.

# JustML Header Syntax

The following represents an empty JustML header:

`#####################SCRIPT_CONTROLS##  `  
`#!#Name:  `  
`#!#Author:   `  
`#!#Description:  `  
`#!#Tags:  `  
`#!#Type:  `  
`#!#Product:   `  
`#!#Modes:  `  
`#!#Notes:  `  
`#!#Link:  `  
`#!#Group:  `  
`#!#Special:   `  
`####################/SCRIPT_CONTROLS##  `  

Each of these fields can be populated with user-defined data designed to document, group, and tag the script programmatically and allow for comprehensive indexing.

# JustML Header Example

The following represents a populated JustML header:


`#####################SCRIPT_CONTROLS##  `  
`#!#Name:  Exchange New User Creation Wizard`  
`#!#Author:   Crusty D. SysAdmin`  
`#!#Description:  PowerShell 4.0 function that allows the automated creation of new users in Exchange`  
`#!#Tags:  Exchange,User,New,2013,Mailbox,email,inbox,Microsoft,`  
`#!#Type:  Function`  
`#!#Product:   Exchange 2013`  
`#!#Modes:  Work,Scripting                 (used for programmatic targeting)`  
`#!#Notes:  This script reduced the need to have an assistant Exchange admin on staff...  We will miss you Todd!`  
`#!#Link:  https://github.com`  
`#!#Group:  Exchange Toolkit              (used to group multiple files together)`  
`#!#Special:   Favorites,Universal         (Used for special file indicators)`  
`####################/SCRIPT_CONTROLS##  `  





