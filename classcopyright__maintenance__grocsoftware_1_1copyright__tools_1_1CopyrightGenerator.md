---
generator: Doxygen 1.9.8
lang: en-US
title: "copyright_maintenance:
  copyright_maintenance_grocsoftware.copyright_tools.CopyrightGenerator
  Class Reference"
viewport: width=device-width, initial-scale=1
---

<div id="top">

<div id="titlearea">

<table data-cellspacing="0" data-cellpadding="0">
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr id="projectrow" class="odd">
<td id="projectalign"><div id="projectname">
copyright_maintenance<span id="projectnumber"> 0.4.3</span>
</div>
<div id="projectbrief">
Copyright maintenance tool for C/CPP/Python/Typescript files
</div></td>
</tr>
</tbody>
</table>

</div>

<div id="main-nav">

</div>

<div id="MSearchSelectWindow"
onmouseover="return searchBox.OnSearchSelectShow()"
onmouseout="return searchBox.OnSearchSelectHide()"
onkeydown="return searchBox.OnSearchSelectKey(event)">

</div>

<div id="MSearchResultsWindow">

<div id="MSearchResults">

<div class="SRPage">

<div id="SRIndex">

<div id="SRResults">

</div>

<div id="Loading" class="SRStatus">

Loading...

</div>

<div id="Searching" class="SRStatus">

Searching...

</div>

<div id="NoMatches" class="SRStatus">

No Matches

</div>

</div>

</div>

</div>

</div>

<div id="nav-path" class="navpath">

- **copyright_maintenance_grocsoftware**
- **copyright_tools**
- <a
  href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightGenerator.html"
  class="el">CopyrightGenerator</a>

</div>

</div>

<div class="header">

<div class="summary">

[Public Member Functions](#pub-methods) \| [Public
Attributes](#pub-attribs) \| [Protected Member Functions](#pro-methods)
\| [Static Protected Member Functions](#pro-static-methods) \| [List of
all
members](classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightGenerator-members.html)

</div>

<div class="headertitle">

<div class="title">

copyright_maintenance_grocsoftware.copyright_tools.CopyrightGenerator
Class Reference

</div>

</div>

</div>

<div class="contents">

Copyright message generator.
[More...](classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightGenerator.html#details)

<div class="dynheader">

Inheritance diagram for
copyright_maintenance_grocsoftware.copyright_tools.CopyrightGenerator:

</div>

<div class="dyncontent">

<div class="center">

<img
src="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightGenerator__inherit__graph.png"
data-border="0"
usemap="#acopyright__maintenance__grocsoftware_8copyright__tools_8CopyrightGenerator_inherit__map"
alt="Inheritance graph" />

</div>

<span class="legend">\[[legend](graph_legend.html)\]</span>

</div>

<div class="dynheader">

Collaboration diagram for
copyright_maintenance_grocsoftware.copyright_tools.CopyrightGenerator:

</div>

<div class="dyncontent">

<div class="center">

<img
src="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightGenerator__coll__graph.png"
data-border="0"
usemap="#acopyright__maintenance__grocsoftware_8copyright__tools_8CopyrightGenerator_coll__map"
alt="Collaboration graph" />

</div>

<span class="legend">\[[legend](graph_legend.html)\]</span>

</div>

<table class="memberdecls">
<colgroup>
<col style="width: 50%" />
<col style="width: 50%" />
</colgroup>
<tbody>
<tr class="odd heading">
<td colspan="2"><h2 id="public-member-functions"
class="groupheader"><span id="pub-methods"></span> Public Member
Functions</h2></td>
</tr>
<tr id="r_a9d0e98e6bbc9b0b255b6258cb58129c5"
class="even memitem:a9d0e98e6bbc9b0b255b6258cb58129c5">
<td class="memItemLeft" style="text-align: right;"
data-valign="top"><span id="a9d0e98e6bbc9b0b255b6258cb58129c5"></span>
 </td>
<td class="memItemRight" data-valign="bottom"><strong>__init__</strong>
(self, <a
href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightGenerator.html#a73d9c658d1513bd6699eaa8b43cf1cbc"
class="el">parser</a>=None)</td>
</tr>
<tr class="odd memdesc:a9d0e98e6bbc9b0b255b6258cb58129c5">
<td class="mdescLeft"> </td>
<td class="mdescRight">Constructor.<br />
</td>
</tr>
<tr class="even separator:a9d0e98e6bbc9b0b255b6258cb58129c5">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_afead02531ffb266a07ae4c50d1319669"
class="odd memitem:afead02531ffb266a07ae4c50d1319669">
<td class="memItemLeft" style="text-align: right;"
data-valign="top">tuple </td>
<td class="memItemRight" data-valign="bottom"><a
href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightGenerator.html#afead02531ffb266a07ae4c50d1319669"
class="el">getNewCopyrightMsg</a> (self, int createYear, int|None
lastModYear=None)</td>
</tr>
<tr class="even memdesc:afead02531ffb266a07ae4c50d1319669">
<td class="mdescLeft"> </td>
<td class="mdescRight">Determine if a new copyright message is required
and return if message changed and the new copyright message.<br />
</td>
</tr>
<tr class="odd separator:afead02531ffb266a07ae4c50d1319669">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_a6b3d1009bf5cacc68ba17c8e6245d6b6"
class="even memitem:a6b3d1009bf5cacc68ba17c8e6245d6b6">
<td class="memItemLeft" style="text-align: right;"
data-valign="top">tuple </td>
<td class="memItemRight" data-valign="bottom"><a
href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightGenerator.html#a6b3d1009bf5cacc68ba17c8e6245d6b6"
class="el">createCopyrightTransition</a> (self, int createYear, int
transitionYear, int lastModYear, str newOwner)</td>
</tr>
<tr class="odd memdesc:a6b3d1009bf5cacc68ba17c8e6245d6b6">
<td class="mdescLeft"> </td>
<td class="mdescRight">Modify the old copyright message to end with the
transition year input and create a new copyright message with the
transition year and new owner.<br />
</td>
</tr>
<tr class="even separator:a6b3d1009bf5cacc68ba17c8e6245d6b6">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_ad43ac1c728076968d0336088a1b01d52"
class="odd memitem:ad43ac1c728076968d0336088a1b01d52">
<td class="memItemLeft" style="text-align: right;"
data-valign="top">tuple </td>
<td class="memItemRight" data-valign="bottom"><a
href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightGenerator.html#ad43ac1c728076968d0336088a1b01d52"
class="el">addCopyrightOwner</a> (self, int createYear, int lastModYear,
str newOwner)</td>
</tr>
<tr class="even memdesc:ad43ac1c728076968d0336088a1b01d52">
<td class="mdescLeft"> </td>
<td class="mdescRight">Modify the old copyright message to end with the
transition year input and create a new copyright message with the
transition year and new owner.<br />
</td>
</tr>
<tr class="odd separator:ad43ac1c728076968d0336088a1b01d52">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_a23de574ea1d1147acc5c82629561dde0"
class="even memitem:a23de574ea1d1147acc5c82629561dde0">
<td class="memItemLeft" style="text-align: right;"
data-valign="top">str </td>
<td class="memItemRight" data-valign="bottom"><a
href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightGenerator.html#a23de574ea1d1147acc5c82629561dde0"
class="el">createNewCopyright</a> (self, str owner, int createYear,
int|None lastModYear=None)</td>
</tr>
<tr class="odd memdesc:a23de574ea1d1147acc5c82629561dde0">
<td class="mdescLeft"> </td>
<td class="mdescRight">Create a new copyright message from
scratch.<br />
</td>
</tr>
<tr class="even separator:a23de574ea1d1147acc5c82629561dde0">
<td colspan="2" class="memSeparator"> </td>
</tr>
</tbody>
</table>

<table class="memberdecls">
<colgroup>
<col style="width: 50%" />
<col style="width: 50%" />
</colgroup>
<tbody>
<tr class="odd heading">
<td colspan="2"><h2 id="public-attributes" class="groupheader"><span
id="pub-attribs"></span> Public Attributes</h2></td>
</tr>
<tr id="r_a73d9c658d1513bd6699eaa8b43cf1cbc"
class="even memitem:a73d9c658d1513bd6699eaa8b43cf1cbc">
<td class="memItemLeft" style="text-align: right;"
data-valign="top"><span id="a73d9c658d1513bd6699eaa8b43cf1cbc"></span>
 </td>
<td class="memItemRight"
data-valign="bottom"><strong>parser</strong></td>
</tr>
<tr class="odd memdesc:a73d9c658d1513bd6699eaa8b43cf1cbc">
<td class="mdescLeft"> </td>
<td class="mdescRight">Copyright parser object for parsed data, default
copyright text and order specification.<br />
</td>
</tr>
<tr class="even separator:a73d9c658d1513bd6699eaa8b43cf1cbc">
<td colspan="2" class="memSeparator"> </td>
</tr>
</tbody>
</table>

<table class="memberdecls">
<colgroup>
<col style="width: 50%" />
<col style="width: 50%" />
</colgroup>
<tbody>
<tr class="odd heading">
<td colspan="2"><h2 id="protected-member-functions"
class="groupheader"><span id="pro-methods"></span> Protected Member
Functions</h2></td>
</tr>
<tr id="r_ae95f7f5b010e8edd5be8eefd16efcbf8"
class="even memitem:ae95f7f5b010e8edd5be8eefd16efcbf8">
<td class="memItemLeft" style="text-align: right;"
data-valign="top">tuple </td>
<td class="memItemRight" data-valign="bottom"><a
href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightGenerator.html#ae95f7f5b010e8edd5be8eefd16efcbf8"
class="el">_getNewCopyrightMsg</a> (self, int createYear, int|None
lastModYear=None)</td>
</tr>
<tr class="odd memdesc:ae95f7f5b010e8edd5be8eefd16efcbf8">
<td class="mdescLeft"> </td>
<td class="mdescRight">Determine if a new copyright message is required
and return if message changed and the new copyright message.<br />
</td>
</tr>
<tr class="even separator:ae95f7f5b010e8edd5be8eefd16efcbf8">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_a1b515fd5058fe1b24c19b7d5b656bc05"
class="odd memitem:a1b515fd5058fe1b24c19b7d5b656bc05">
<td class="memItemLeft" style="text-align: right;"
data-valign="top">tuple </td>
<td class="memItemRight" data-valign="bottom"><a
href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightGenerator.html#a1b515fd5058fe1b24c19b7d5b656bc05"
class="el">_getDefaultCopyrightMsg</a> (self, int createYear, int|None
lastModYear=None)</td>
</tr>
<tr class="even memdesc:a1b515fd5058fe1b24c19b7d5b656bc05">
<td class="mdescLeft"> </td>
<td class="mdescRight">Generate a new multiyear copyright message using
default values.<br />
</td>
</tr>
<tr class="odd separator:a1b515fd5058fe1b24c19b7d5b656bc05">
<td colspan="2" class="memSeparator"> </td>
</tr>
</tbody>
</table>

<table class="memberdecls">
<colgroup>
<col style="width: 50%" />
<col style="width: 50%" />
</colgroup>
<tbody>
<tr class="odd heading">
<td colspan="2"><h2 id="static-protected-member-functions"
class="groupheader"><span id="pro-static-methods"></span> Static
Protected Member Functions</h2></td>
</tr>
<tr id="r_acadd39e11f6b97443faf72e3d89cb161"
class="even memitem:acadd39e11f6b97443faf72e3d89cb161">
<td class="memItemLeft" style="text-align: right;"
data-valign="top">bool </td>
<td class="memItemRight" data-valign="bottom"><a
href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightGenerator.html#acadd39e11f6b97443faf72e3d89cb161"
class="el">_isMultiYear</a> (int createYear, int|None lastModYear)</td>
</tr>
<tr class="odd memdesc:acadd39e11f6b97443faf72e3d89cb161">
<td class="mdescLeft"> </td>
<td class="mdescRight">Determine if this is a multi or single year
message.<br />
</td>
</tr>
<tr class="even separator:acadd39e11f6b97443faf72e3d89cb161">
<td colspan="2" class="memSeparator"> </td>
</tr>
</tbody>
</table>

<span id="details"></span>

## Detailed Description

<div class="textblock">

Copyright message generator.

This class is used to generate new copyright message values based on a
previously parsed copyright message and new dates or completely new
copyright messages if a previously parsed message is unavailable.

</div>

## Member Function Documentation

<span id="a1b515fd5058fe1b24c19b7d5b656bc05"></span>

## <span class="permalink">[◆ ](#a1b515fd5058fe1b24c19b7d5b656bc05)</span>\_getDefaultCopyrightMsg()

<div class="memitem">

<div class="memproto">

<table class="mlabels">
<colgroup>
<col style="width: 50%" />
<col style="width: 50%" />
</colgroup>
<tbody>
<tr class="odd">
<td class="mlabels-left"><table class="memname">
<tbody>
<tr class="odd">
<td class="memname">tuple
copyright_maintenance_grocsoftware.copyright_tools.CopyrightGenerator._getDefaultCopyrightMsg</td>
<td>(</td>
<td class="paramtype"> </td>
<td class="paramname"><em>self</em>,</td>
</tr>
<tr class="even">
<td class="paramkey"></td>
<td></td>
<td class="paramtype">int </td>
<td class="paramname"><em>createYear</em>,</td>
</tr>
<tr class="odd">
<td class="paramkey"></td>
<td></td>
<td class="paramtype">int|None  </td>
<td class="paramname"><em>lastModYear</em> = <code>None</code> </td>
</tr>
<tr class="even">
<td></td>
<td>)</td>
<td></td>
<td></td>
</tr>
</tbody>
</table></td>
<td class="mlabels-right"><span class="mlabels"><span
class="mlabel">protected</span></span></td>
</tr>
</tbody>
</table>

</div>

<div class="memdoc">

Generate a new multiyear copyright message using default values.

Parameters  
|             |                                               |
|-------------|-----------------------------------------------|
| createYear  | (integer): File creation date                 |
| lastModYear | (integer): Last modification date of the file |

<!-- -->

Returns  
bool: True is the copyright dates changed, else false

string : New or old copyright message

</div>

</div>

<span id="ae95f7f5b010e8edd5be8eefd16efcbf8"></span>

## <span class="permalink">[◆ ](#ae95f7f5b010e8edd5be8eefd16efcbf8)</span>\_getNewCopyrightMsg()

<div class="memitem">

<div class="memproto">

<table class="mlabels">
<colgroup>
<col style="width: 50%" />
<col style="width: 50%" />
</colgroup>
<tbody>
<tr class="odd">
<td class="mlabels-left"><table class="memname">
<tbody>
<tr class="odd">
<td class="memname">tuple
copyright_maintenance_grocsoftware.copyright_tools.CopyrightGenerator._getNewCopyrightMsg</td>
<td>(</td>
<td class="paramtype"> </td>
<td class="paramname"><em>self</em>,</td>
</tr>
<tr class="even">
<td class="paramkey"></td>
<td></td>
<td class="paramtype">int </td>
<td class="paramname"><em>createYear</em>,</td>
</tr>
<tr class="odd">
<td class="paramkey"></td>
<td></td>
<td class="paramtype">int|None  </td>
<td class="paramname"><em>lastModYear</em> = <code>None</code> </td>
</tr>
<tr class="even">
<td></td>
<td>)</td>
<td></td>
<td></td>
</tr>
</tbody>
</table></td>
<td class="mlabels-right"><span class="mlabels"><span
class="mlabel">protected</span></span></td>
</tr>
</tbody>
</table>

</div>

<div class="memdoc">

Determine if a new copyright message is required and return if message
changed and the new copyright message.

Parameters  
|             |                                               |
|-------------|-----------------------------------------------|
| createYear  | (integer): File creation date                 |
| lastModYear | (integer): Last modification date of the file |

<!-- -->

Returns  
bool: True is the copyright dates changed, else false

string : New or old copyright message

</div>

</div>

<span id="acadd39e11f6b97443faf72e3d89cb161"></span>

## <span class="permalink">[◆ ](#acadd39e11f6b97443faf72e3d89cb161)</span>\_isMultiYear()

<div class="memitem">

<div class="memproto">

<table class="mlabels">
<colgroup>
<col style="width: 50%" />
<col style="width: 50%" />
</colgroup>
<tbody>
<tr class="odd">
<td class="mlabels-left"><table class="memname">
<tbody>
<tr class="odd">
<td class="memname">bool
copyright_maintenance_grocsoftware.copyright_tools.CopyrightGenerator._isMultiYear</td>
<td>(</td>
<td class="paramtype">int </td>
<td class="paramname"><em>createYear</em>,</td>
</tr>
<tr class="even">
<td class="paramkey"></td>
<td></td>
<td class="paramtype">int|None </td>
<td class="paramname"><em>lastModYear</em> </td>
</tr>
<tr class="odd">
<td></td>
<td>)</td>
<td></td>
<td></td>
</tr>
</tbody>
</table></td>
<td class="mlabels-right"><span class="mlabels"><span
class="mlabel">static</span><span
class="mlabel">protected</span></span></td>
</tr>
</tbody>
</table>

</div>

<div class="memdoc">

Determine if this is a multi or single year message.

Parameters  
|             |                                                       |
|-------------|-------------------------------------------------------|
| createYear  | (integer): File creation date                         |
| lastModYear | (integer): Last modification date of the file or None |

<!-- -->

Returns  
bool - True if lastModYear is not None and lastModYear != createYear

</div>

</div>

<span id="ad43ac1c728076968d0336088a1b01d52"></span>

## <span class="permalink">[◆ ](#ad43ac1c728076968d0336088a1b01d52)</span>addCopyrightOwner()

<div class="memitem">

<div class="memproto">

|                                                                                               |     |      |                |
|-----------------------------------------------------------------------------------------------|-----|------|----------------|
| tuple copyright_maintenance_grocsoftware.copyright_tools.CopyrightGenerator.addCopyrightOwner | (   |      | *self*,        |
|                                                                                               |     | int  | *createYear*,  |
|                                                                                               |     | int  | *lastModYear*, |
|                                                                                               |     | str  | *newOwner*     |
|                                                                                               | )   |      |                |

</div>

<div class="memdoc">

Modify the old copyright message to end with the transition year input
and create a new copyright message with the transition year and new
owner.

Parameters  
|             |                                               |
|-------------|-----------------------------------------------|
| createYear  | (integer): File creation date                 |
| lastModYear | (integer): Last modification date of the file |
| newOwner    | (string): Owner for the new message           |

<!-- -->

Returns  
bool: True is the copyright dates changed, else false

string : New owner copyright message

</div>

</div>

<span id="a6b3d1009bf5cacc68ba17c8e6245d6b6"></span>

## <span class="permalink">[◆ ](#a6b3d1009bf5cacc68ba17c8e6245d6b6)</span>createCopyrightTransition()

<div class="memitem">

<div class="memproto">

|                                                                                                       |     |      |                   |
|-------------------------------------------------------------------------------------------------------|-----|------|-------------------|
| tuple copyright_maintenance_grocsoftware.copyright_tools.CopyrightGenerator.createCopyrightTransition | (   |      | *self*,           |
|                                                                                                       |     | int  | *createYear*,     |
|                                                                                                       |     | int  | *transitionYear*, |
|                                                                                                       |     | int  | *lastModYear*,    |
|                                                                                                       |     | str  | *newOwner*        |
|                                                                                                       | )   |      |                   |

</div>

<div class="memdoc">

Modify the old copyright message to end with the transition year input
and create a new copyright message with the transition year and new
owner.

Parameters  
|                |                                                                  |
|----------------|------------------------------------------------------------------|
| createYear     | (integer): File creation date                                    |
| transitionYear | (integer): Last year of first message, first year of new message |
| lastModYear    | (integer): Last modification date of the file                    |
| newOwner       | (string): Owner for the new message                              |

<!-- -->

Returns  
bool: True is the copyright dates changed, else false

string : New or old copyright message

string : New owner copyright message

</div>

</div>

<span id="a23de574ea1d1147acc5c82629561dde0"></span>

## <span class="permalink">[◆ ](#a23de574ea1d1147acc5c82629561dde0)</span>createNewCopyright()

<div class="memitem">

<div class="memproto">

|                                                                                              |     |             |                         |
|----------------------------------------------------------------------------------------------|-----|-------------|-------------------------|
| str copyright_maintenance_grocsoftware.copyright_tools.CopyrightGenerator.createNewCopyright | (   |             | *self*,                 |
|                                                                                              |     | str         | *owner*,                |
|                                                                                              |     | int         | *createYear*,           |
|                                                                                              |     | int\|None   | *lastModYear* = `None`  |
|                                                                                              | )   |             |                         |

</div>

<div class="memdoc">

Create a new copyright message from scratch.

Parameters  
|             |                                               |
|-------------|-----------------------------------------------|
| owner       | (string): Owner for the new message           |
| createYear  | (integer): File creation date                 |
| lastModYear | (integer): Last modification date of the file |

<!-- -->

Returns  
string : New owner copyright message

</div>

</div>

<span id="afead02531ffb266a07ae4c50d1319669"></span>

## <span class="permalink">[◆ ](#afead02531ffb266a07ae4c50d1319669)</span>getNewCopyrightMsg()

<div class="memitem">

<div class="memproto">

|                                                                                                |     |             |                         |
|------------------------------------------------------------------------------------------------|-----|-------------|-------------------------|
| tuple copyright_maintenance_grocsoftware.copyright_tools.CopyrightGenerator.getNewCopyrightMsg | (   |             | *self*,                 |
|                                                                                                |     | int         | *createYear*,           |
|                                                                                                |     | int\|None   | *lastModYear* = `None`  |
|                                                                                                | )   |             |                         |

</div>

<div class="memdoc">

Determine if a new copyright message is required and return if message
changed and the new copyright message.

Parameters  
|             |                                                       |
|-------------|-------------------------------------------------------|
| createYear  | (integer): File creation date                         |
| lastModYear | (integer): Last modification date of the file or None |

<!-- -->

Returns  
bool: True is the copyright dates changed, else false

string : New or old copyright message

</div>

</div>

------------------------------------------------------------------------

The documentation for this class was generated from the following file:

- src/copyright_maintenance_grocsoftware/**copyright_tools.py**

</div>

------------------------------------------------------------------------

<span class="small">Generated
by [<img src="doxygen.svg" class="footer" width="104" height="31"
alt="doxygen" />](https://www.doxygen.org/index.html) 1.9.8</span>
