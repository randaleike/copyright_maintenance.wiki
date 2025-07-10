---
generator: Doxygen 1.9.8
lang: en-US
title: "copyright_maintenance:
  copyright_maintenance_grocsoftware.copyright_tools.CopyrightFinder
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
  href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightFinder.html"
  class="el">CopyrightFinder</a>

</div>

</div>

<div class="header">

<div class="summary">

[Public Member Functions](#pub-methods) \| [Protected
Attributes](#pro-attribs) \| [List of all
members](classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightFinder-members.html)

</div>

<div class="headertitle">

<div class="title">

copyright_maintenance_grocsoftware.copyright_tools.CopyrightFinder Class
Reference

</div>

</div>

</div>

<div class="contents">

Copyright message finder class.
[More...](classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightFinder.html#details)

<div class="dynheader">

Inheritance diagram for
copyright_maintenance_grocsoftware.copyright_tools.CopyrightFinder:

</div>

<div class="dyncontent">

<div class="center">

<img
src="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightFinder__inherit__graph.png"
data-border="0"
usemap="#acopyright__maintenance__grocsoftware_8copyright__tools_8CopyrightFinder_inherit__map"
alt="Inheritance graph" />

</div>

<span class="legend">\[[legend](graph_legend.html)\]</span>

</div>

<div class="dynheader">

Collaboration diagram for
copyright_maintenance_grocsoftware.copyright_tools.CopyrightFinder:

</div>

<div class="dyncontent">

<div class="center">

<img
src="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightFinder__coll__graph.png"
data-border="0"
usemap="#acopyright__maintenance__grocsoftware_8copyright__tools_8CopyrightFinder_coll__map"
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
<tr id="r_a392ded808cf0608471b1c497d78386a9"
class="even memitem:a392ded808cf0608471b1c497d78386a9">
<td class="memItemLeft" style="text-align: right;"
data-valign="top"> </td>
<td class="memItemRight" data-valign="bottom"><a
href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightFinder.html#a392ded808cf0608471b1c497d78386a9"
class="el">__init__</a> (self, parser=None)</td>
</tr>
<tr class="odd memdesc:a392ded808cf0608471b1c497d78386a9">
<td class="mdescLeft"> </td>
<td class="mdescRight">Constructor.<br />
</td>
</tr>
<tr class="even separator:a392ded808cf0608471b1c497d78386a9">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_af62bb87517b73c3b47f8e20387e23564"
class="odd memitem:af62bb87517b73c3b47f8e20387e23564">
<td class="memItemLeft" style="text-align: right;"
data-valign="top">tuple </td>
<td class="memItemRight" data-valign="bottom"><a
href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightFinder.html#af62bb87517b73c3b47f8e20387e23564"
class="el">findNextCopyrightMsg</a> (self, inputFile, int startOffset,
int|None endOffset=None)</td>
</tr>
<tr class="even memdesc:af62bb87517b73c3b47f8e20387e23564">
<td class="mdescLeft"> </td>
<td class="mdescRight">Scan the current file from the startOffset
location to find the next copyright messag.<br />
</td>
</tr>
<tr class="odd separator:af62bb87517b73c3b47f8e20387e23564">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_a5e13423ab8e9e33219071e7c62c44110"
class="even memitem:a5e13423ab8e9e33219071e7c62c44110">
<td class="memItemLeft" style="text-align: right;"
data-valign="top">tuple </td>
<td class="memItemRight" data-valign="bottom"><a
href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightFinder.html#a5e13423ab8e9e33219071e7c62c44110"
class="el">findCopyrightMsg</a> (self, inputFile)</td>
</tr>
<tr class="odd memdesc:a5e13423ab8e9e33219071e7c62c44110">
<td class="mdescLeft"> </td>
<td class="mdescRight">Scan the current file from the current location
to find a copyright messge.<br />
</td>
</tr>
<tr class="even separator:a5e13423ab8e9e33219071e7c62c44110">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_ab9134958f0545ba2dac0827b27e7806b"
class="odd memitem:ab9134958f0545ba2dac0827b27e7806b">
<td class="memItemLeft" style="text-align: right;"
data-valign="top">tuple </td>
<td class="memItemRight" data-valign="bottom"><a
href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightFinder.html#ab9134958f0545ba2dac0827b27e7806b"
class="el">findAllCopyrightMsg</a> (self, inputFile)</td>
</tr>
<tr class="even memdesc:ab9134958f0545ba2dac0827b27e7806b">
<td class="mdescLeft"> </td>
<td class="mdescRight">Scan the current file from the current location
to find a copyright comment block.<br />
</td>
</tr>
<tr class="odd separator:ab9134958f0545ba2dac0827b27e7806b">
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
<td colspan="2"><h2 id="protected-attributes" class="groupheader"><span
id="pro-attribs"></span> Protected Attributes</h2></td>
</tr>
<tr id="r_a92d3256f2123acd3a107117d406a2f76"
class="even memitem:a92d3256f2123acd3a107117d406a2f76">
<td class="memItemLeft" style="text-align: right;"
data-valign="top"><span id="a92d3256f2123acd3a107117d406a2f76"></span>
 </td>
<td class="memItemRight"
data-valign="bottom"><strong>_parser</strong></td>
</tr>
<tr class="odd memdesc:a92d3256f2123acd3a107117d406a2f76">
<td class="mdescLeft"> </td>
<td class="mdescRight">Copyright parser object for regex search
criteria, default copyright text and order specification.<br />
</td>
</tr>
<tr class="even separator:a92d3256f2123acd3a107117d406a2f76">
<td colspan="2" class="memSeparator"> </td>
</tr>
</tbody>
</table>

<span id="details"></span>

## Detailed Description

<div class="textblock">

Copyright message finder class.

</div>

## Constructor & Destructor Documentation

<span id="a392ded808cf0608471b1c497d78386a9"></span>

## <span class="permalink">[◆ ](#a392ded808cf0608471b1c497d78386a9)</span>\_\_init\_\_()

<div class="memitem">

<div class="memproto">

|                                                                                 |     |     |                    |
|---------------------------------------------------------------------------------|-----|-----|--------------------|
| copyright_maintenance_grocsoftware.copyright_tools.CopyrightFinder.\_\_init\_\_ | (   |     | *self*,            |
|                                                                                 |     |     | *parser* = `None`  |
|                                                                                 | )   |     |                    |

</div>

<div class="memdoc">

Constructor.

Parameters  
|        |                                                                                          |
|--------|------------------------------------------------------------------------------------------|
| parser | (CopyrightParse object) - Copyright parser object to use or None to use a default parser |

</div>

</div>

## Member Function Documentation

<span id="ab9134958f0545ba2dac0827b27e7806b"></span>

## <span class="permalink">[◆ ](#ab9134958f0545ba2dac0827b27e7806b)</span>findAllCopyrightMsg()

<div class="memitem">

<div class="memproto">

|                                                                                              |     |     |              |
|----------------------------------------------------------------------------------------------|-----|-----|--------------|
| tuple copyright_maintenance_grocsoftware.copyright_tools.CopyrightFinder.findAllCopyrightMsg | (   |     | *self*,      |
|                                                                                              |     |     | *inputFile*  |
|                                                                                              | )   |     |              |

</div>

<div class="memdoc">

Scan the current file from the current location to find a copyright
comment block.

Returns  
bool: True if copyright block is found, else false

list of dictionary: Copyright message location data dictionary
{'lineOffset': file offset of the copy right line, 'text': Copyright
text line from the file}

</div>

</div>

<span id="a5e13423ab8e9e33219071e7c62c44110"></span>

## <span class="permalink">[◆ ](#a5e13423ab8e9e33219071e7c62c44110)</span>findCopyrightMsg()

<div class="memitem">

<div class="memproto">

|                                                                                           |     |     |              |
|-------------------------------------------------------------------------------------------|-----|-----|--------------|
| tuple copyright_maintenance_grocsoftware.copyright_tools.CopyrightFinder.findCopyrightMsg | (   |     | *self*,      |
|                                                                                           |     |     | *inputFile*  |
|                                                                                           | )   |     |              |

</div>

<div class="memdoc">

Scan the current file from the current location to find a copyright
messge.

Parameters  
|           |                                              |
|-----------|----------------------------------------------|
| inputFile | (file object): File object, open for reading |

<!-- -->

Returns  
bool: True if copyright block is found, else false

dictionary: Copyright message location data dictionary {'lineOffset':
file offset of the copy right line, 'text': Copyright text line from the
file}

</div>

</div>

<span id="af62bb87517b73c3b47f8e20387e23564"></span>

## <span class="permalink">[◆ ](#af62bb87517b73c3b47f8e20387e23564)</span>findNextCopyrightMsg()

<div class="memitem">

<div class="memproto">

|                                                                                               |     |             |                       |
|-----------------------------------------------------------------------------------------------|-----|-------------|-----------------------|
| tuple copyright_maintenance_grocsoftware.copyright_tools.CopyrightFinder.findNextCopyrightMsg | (   |             | *self*,               |
|                                                                                               |     |             | *inputFile*,          |
|                                                                                               |     | int         | *startOffset*,        |
|                                                                                               |     | int\|None   | *endOffset* = `None`  |
|                                                                                               | )   |             |                       |

</div>

<div class="memdoc">

Scan the current file from the startOffset location to find the next
copyright messag.

Parameters  
|             |                                                                                  |
|-------------|----------------------------------------------------------------------------------|
| inputFile   | (file object): File object, open for reading                                     |
| startOffset | (file offset): File offset to begin the scan at.                                 |
| endOffset   | (file offset): File offset to end the scan at or None to continue to end of file |

<!-- -->

Returns  
bool: True if copyright block is found, else false

dictionary: Copyright message location data dictionary {'lineOffset':
file offset of the copy right line, 'text': Copyright text line from the
file}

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
