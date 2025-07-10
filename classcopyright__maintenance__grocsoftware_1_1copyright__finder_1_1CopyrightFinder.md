---
generator: Doxygen 1.9.8
lang: en-US
title: "copyright_maintenance:
  copyright_maintenance_grocsoftware.copyright_finder.CopyrightFinder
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
- **copyright_finder**
- <a
  href="classcopyright__maintenance__grocsoftware_1_1copyright__finder_1_1CopyrightFinder.html"
  class="el">CopyrightFinder</a>

</div>

</div>

<div class="header">

<div class="summary">

[Public Member Functions](#pub-methods) \| [Protected
Attributes](#pro-attribs) \| [List of all
members](classcopyright__maintenance__grocsoftware_1_1copyright__finder_1_1CopyrightFinder-members.html)

</div>

<div class="headertitle">

<div class="title">

copyright_maintenance_grocsoftware.copyright_finder.CopyrightFinder
Class Reference

</div>

</div>

</div>

<div class="contents">

Copyright message finder class.
[More...](classcopyright__maintenance__grocsoftware_1_1copyright__finder_1_1CopyrightFinder.html#details)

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
<tr id="r_a08e2d54030a5d7083e847fb7feb4693b"
class="even memitem:a08e2d54030a5d7083e847fb7feb4693b">
<td class="memItemLeft" style="text-align: right;"
data-valign="top"> </td>
<td class="memItemRight" data-valign="bottom"><a
href="classcopyright__maintenance__grocsoftware_1_1copyright__finder_1_1CopyrightFinder.html#a08e2d54030a5d7083e847fb7feb4693b"
class="el">__init__</a> (self, parser=None)</td>
</tr>
<tr class="odd memdesc:a08e2d54030a5d7083e847fb7feb4693b">
<td class="mdescLeft"> </td>
<td class="mdescRight">Constructor.<br />
</td>
</tr>
<tr class="even separator:a08e2d54030a5d7083e847fb7feb4693b">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_a73f0f672d5b9b1aa27004a2bb12e1cd7"
class="odd memitem:a73f0f672d5b9b1aa27004a2bb12e1cd7">
<td class="memItemLeft" style="text-align: right;"
data-valign="top">tuple </td>
<td class="memItemRight" data-valign="bottom"><a
href="classcopyright__maintenance__grocsoftware_1_1copyright__finder_1_1CopyrightFinder.html#a73f0f672d5b9b1aa27004a2bb12e1cd7"
class="el">find_next_copyright_msg</a> (self, input_file, int
start_offset, int end_offset=None)</td>
</tr>
<tr class="even memdesc:a73f0f672d5b9b1aa27004a2bb12e1cd7">
<td class="mdescLeft"> </td>
<td class="mdescRight">Scan the current file from the start_offset
location to find the next copyright message.<br />
</td>
</tr>
<tr class="odd separator:a73f0f672d5b9b1aa27004a2bb12e1cd7">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_ae8d21246592c765be6127942a3fbe37f"
class="even memitem:ae8d21246592c765be6127942a3fbe37f">
<td class="memItemLeft" style="text-align: right;"
data-valign="top">tuple </td>
<td class="memItemRight" data-valign="bottom"><a
href="classcopyright__maintenance__grocsoftware_1_1copyright__finder_1_1CopyrightFinder.html#ae8d21246592c765be6127942a3fbe37f"
class="el">find_copyright_msg</a> (self, input_file)</td>
</tr>
<tr class="odd memdesc:ae8d21246592c765be6127942a3fbe37f">
<td class="mdescLeft"> </td>
<td class="mdescRight">Scan the current file from the current location
to find a copyright messge.<br />
</td>
</tr>
<tr class="even separator:ae8d21246592c765be6127942a3fbe37f">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_a772665fcafc0c68428041eb5d346e0f7"
class="odd memitem:a772665fcafc0c68428041eb5d346e0f7">
<td class="memItemLeft" style="text-align: right;"
data-valign="top">tuple </td>
<td class="memItemRight" data-valign="bottom"><a
href="classcopyright__maintenance__grocsoftware_1_1copyright__finder_1_1CopyrightFinder.html#a772665fcafc0c68428041eb5d346e0f7"
class="el">find_all_copyright_msg</a> (self, input_file)</td>
</tr>
<tr class="even memdesc:a772665fcafc0c68428041eb5d346e0f7">
<td class="mdescLeft"> </td>
<td class="mdescRight">Scan the current file from the current location
to find a copyright comment block.<br />
</td>
</tr>
<tr class="odd separator:a772665fcafc0c68428041eb5d346e0f7">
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
<tr id="r_ab78299843d6b2766e2023087f06cc075"
class="even memitem:ab78299843d6b2766e2023087f06cc075">
<td class="memItemLeft" style="text-align: right;"
data-valign="top"><span id="ab78299843d6b2766e2023087f06cc075"></span>
 </td>
<td class="memItemRight"
data-valign="bottom"><strong>_parser</strong></td>
</tr>
<tr class="odd memdesc:ab78299843d6b2766e2023087f06cc075">
<td class="mdescLeft"> </td>
<td class="mdescRight">Copyright parser object for regex search
criteria, default copyright text and order specification.<br />
</td>
</tr>
<tr class="even separator:ab78299843d6b2766e2023087f06cc075">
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

<span id="a08e2d54030a5d7083e847fb7feb4693b"></span>

## <span class="permalink">[◆ ](#a08e2d54030a5d7083e847fb7feb4693b)</span>\_\_init\_\_()

<div class="memitem">

<div class="memproto">

|                                                                                  |     |     |                    |
|----------------------------------------------------------------------------------|-----|-----|--------------------|
| copyright_maintenance_grocsoftware.copyright_finder.CopyrightFinder.\_\_init\_\_ | (   |     | *self*,            |
|                                                                                  |     |     | *parser* = `None`  |
|                                                                                  | )   |     |                    |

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

<span id="a772665fcafc0c68428041eb5d346e0f7"></span>

## <span class="permalink">[◆ ](#a772665fcafc0c68428041eb5d346e0f7)</span>find_all_copyright_msg()

<div class="memitem">

<div class="memproto">

|                                                                                                  |     |     |               |
|--------------------------------------------------------------------------------------------------|-----|-----|---------------|
| tuple copyright_maintenance_grocsoftware.copyright_finder.CopyrightFinder.find_all_copyright_msg | (   |     | *self*,       |
|                                                                                                  |     |     | *input_file*  |
|                                                                                                  | )   |     |               |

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

<span id="ae8d21246592c765be6127942a3fbe37f"></span>

## <span class="permalink">[◆ ](#ae8d21246592c765be6127942a3fbe37f)</span>find_copyright_msg()

<div class="memitem">

<div class="memproto">

|                                                                                              |     |     |               |
|----------------------------------------------------------------------------------------------|-----|-----|---------------|
| tuple copyright_maintenance_grocsoftware.copyright_finder.CopyrightFinder.find_copyright_msg | (   |     | *self*,       |
|                                                                                              |     |     | *input_file*  |
|                                                                                              | )   |     |               |

</div>

<div class="memdoc">

Scan the current file from the current location to find a copyright
messge.

Parameters  
|            |                                              |
|------------|----------------------------------------------|
| input_file | (file object): File object, open for reading |

<!-- -->

Returns  
bool: True if copyright block is found, else false

dictionary: Copyright message location data dictionary {'lineOffset':
file offset of the copy right line, 'text': Copyright text line from the
file}

</div>

</div>

<span id="a73f0f672d5b9b1aa27004a2bb12e1cd7"></span>

## <span class="permalink">[◆ ](#a73f0f672d5b9b1aa27004a2bb12e1cd7)</span>find_next_copyright_msg()

<div class="memitem">

<div class="memproto">

|                                                                                                   |     |       |                        |
|---------------------------------------------------------------------------------------------------|-----|-------|------------------------|
| tuple copyright_maintenance_grocsoftware.copyright_finder.CopyrightFinder.find_next_copyright_msg | (   |       | *self*,                |
|                                                                                                   |     |       | *input_file*,          |
|                                                                                                   |     | int   | *start_offset*,        |
|                                                                                                   |     | int   | *end_offset* = `None`  |
|                                                                                                   | )   |       |                        |

</div>

<div class="memdoc">

Scan the current file from the start_offset location to find the next
copyright message.

Parameters  
|              |                                                                                  |
|--------------|----------------------------------------------------------------------------------|
| input_file   | (file object): File object, open for reading                                     |
| start_offset | (file offset): File offset to begin the scan at.                                 |
| end_offset   | (file offset): File offset to end the scan at or None to continue to end of file |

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

- src/copyright_maintenance_grocsoftware/**copyright_finder.py**

</div>

------------------------------------------------------------------------

<span class="small">Generated
by [<img src="doxygen.svg" class="footer" width="104" height="31"
alt="doxygen" />](https://www.doxygen.org/index.html) 1.9.8</span>
