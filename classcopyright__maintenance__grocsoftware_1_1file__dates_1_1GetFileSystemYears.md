---
generator: Doxygen 1.9.8
lang: en-US
title: "copyright_maintenance:
  copyright_maintenance_grocsoftware.file_dates.GetFileSystemYears Class
  Reference"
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
- **file_dates**
- <a
  href="classcopyright__maintenance__grocsoftware_1_1file__dates_1_1GetFileSystemYears.html"
  class="el">GetFileSystemYears</a>

</div>

</div>

<div class="header">

<div class="summary">

[Public Member Functions](#pub-methods) \| [Protected
Attributes](#pro-attribs) \| [List of all
members](classcopyright__maintenance__grocsoftware_1_1file__dates_1_1GetFileSystemYears-members.html)

</div>

<div class="headertitle">

<div class="title">

copyright_maintenance_grocsoftware.file_dates.GetFileSystemYears Class
Reference

</div>

</div>

</div>

<div class="contents">

File system creation and last modification identification class.
[More...](classcopyright__maintenance__grocsoftware_1_1file__dates_1_1GetFileSystemYears.html#details)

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
<tr id="r_a2d8df3048faeb2b71d5f76ccc4960f3c"
class="even memitem:a2d8df3048faeb2b71d5f76ccc4960f3c">
<td class="memItemLeft" style="text-align: right;"
data-valign="top"> </td>
<td class="memItemRight" data-valign="bottom"><a
href="classcopyright__maintenance__grocsoftware_1_1file__dates_1_1GetFileSystemYears.html#a2d8df3048faeb2b71d5f76ccc4960f3c"
class="el">__init__</a> (self, str file_path)</td>
</tr>
<tr class="odd memdesc:a2d8df3048faeb2b71d5f76ccc4960f3c">
<td class="mdescLeft"> </td>
<td class="mdescRight">Constructor.<br />
</td>
</tr>
<tr class="even separator:a2d8df3048faeb2b71d5f76ccc4960f3c">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_a1ac871cbcc757a8f27c5f5ed2a0bf7d0"
class="odd memitem:a1ac871cbcc757a8f27c5f5ed2a0bf7d0">
<td class="memItemLeft" style="text-align: right;"
data-valign="top">str </td>
<td class="memItemRight" data-valign="bottom"><a
href="classcopyright__maintenance__grocsoftware_1_1file__dates_1_1GetFileSystemYears.html#a1ac871cbcc757a8f27c5f5ed2a0bf7d0"
class="el">cvt_timestamp_to_year</a> (self, float seconds)</td>
</tr>
<tr class="even memdesc:a1ac871cbcc757a8f27c5f5ed2a0bf7d0">
<td class="mdescLeft"> </td>
<td class="mdescRight">Convert the input seconds timestamp to the year
value.<br />
</td>
</tr>
<tr class="odd separator:a1ac871cbcc757a8f27c5f5ed2a0bf7d0">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_aa935889ddb0ced80dcf1b95c4c364239"
class="even memitem:aa935889ddb0ced80dcf1b95c4c364239">
<td class="memItemLeft" style="text-align: right;"
data-valign="top">tuple </td>
<td class="memItemRight" data-valign="bottom"><a
href="classcopyright__maintenance__grocsoftware_1_1file__dates_1_1GetFileSystemYears.html#aa935889ddb0ced80dcf1b95c4c364239"
class="el">get_file_years</a> (self)</td>
</tr>
<tr class="odd memdesc:aa935889ddb0ced80dcf1b95c4c364239">
<td class="mdescLeft"> </td>
<td class="mdescRight">Get the file creation year and last modification
n year.<br />
</td>
</tr>
<tr class="even separator:aa935889ddb0ced80dcf1b95c4c364239">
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
<tr id="r_a4e609c79dec1f13c247a0935aa36dbe0"
class="even memitem:a4e609c79dec1f13c247a0935aa36dbe0">
<td class="memItemLeft" style="text-align: right;"
data-valign="top"><span id="a4e609c79dec1f13c247a0935aa36dbe0"></span>
 </td>
<td class="memItemRight"
data-valign="bottom"><strong>_file_path</strong></td>
</tr>
<tr class="odd separator:a4e609c79dec1f13c247a0935aa36dbe0">
<td colspan="2" class="memSeparator"> </td>
</tr>
</tbody>
</table>

<span id="details"></span>

## Detailed Description

<div class="textblock">

File system creation and last modification identification class.

</div>

## Constructor & Destructor Documentation

<span id="a2d8df3048faeb2b71d5f76ccc4960f3c"></span>

## <span class="permalink">[◆ ](#a2d8df3048faeb2b71d5f76ccc4960f3c)</span>\_\_init\_\_()

<div class="memitem">

<div class="memproto">

|                                                                               |     |      |              |
|-------------------------------------------------------------------------------|-----|------|--------------|
| copyright_maintenance_grocsoftware.file_dates.GetFileSystemYears.\_\_init\_\_ | (   |      | *self*,      |
|                                                                               |     | str  | *file_path*  |
|                                                                               | )   |      |              |

</div>

<div class="memdoc">

Constructor.

Parameters  
|           |                                                   |
|-----------|---------------------------------------------------|
| file_path | (string): Path and file name of the file to query |

</div>

</div>

## Member Function Documentation

<span id="a1ac871cbcc757a8f27c5f5ed2a0bf7d0"></span>

## <span class="permalink">[◆ ](#a1ac871cbcc757a8f27c5f5ed2a0bf7d0)</span>cvt_timestamp_to_year()

<div class="memitem">

<div class="memproto">

|                                                                                            |     |        |            |
|--------------------------------------------------------------------------------------------|-----|--------|------------|
| str copyright_maintenance_grocsoftware.file_dates.GetFileSystemYears.cvt_timestamp_to_year | (   |        | *self*,    |
|                                                                                            |     | float  | *seconds*  |
|                                                                                            | )   |        |            |

</div>

<div class="memdoc">

Convert the input seconds timestamp to the year value.

Parameters  
|         |                                             |
|---------|---------------------------------------------|
| seconds | (float) Number of seconds since 01-Jan-1970 |

<!-- -->

Returns  
str - Year value string corresponding to the input seconds or None if
there was a conversion error

</div>

</div>

<span id="aa935889ddb0ced80dcf1b95c4c364239"></span>

## <span class="permalink">[◆ ](#aa935889ddb0ced80dcf1b95c4c364239)</span>get_file_years()

<div class="memitem">

<div class="memproto">

|                                                                                       |     |     |        |     |     |
|---------------------------------------------------------------------------------------|-----|-----|--------|-----|-----|
| tuple copyright_maintenance_grocsoftware.file_dates.GetFileSystemYears.get_file_years | (   |     | *self* | )   |     |

</div>

<div class="memdoc">

Get the file creation year and last modification n year.

Returns  
tuple - creation year string, last modification year string

</div>

</div>

------------------------------------------------------------------------

The documentation for this class was generated from the following file:

- src/copyright_maintenance_grocsoftware/**file_dates.py**

</div>

------------------------------------------------------------------------

<span class="small">Generated
by [<img src="doxygen.svg" class="footer" width="104" height="31"
alt="doxygen" />](https://www.doxygen.org/index.html) 1.9.8</span>
