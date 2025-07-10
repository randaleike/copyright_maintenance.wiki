---
generator: Doxygen 1.9.8
lang: en-US
title: "copyright_maintenance:
  copyright_maintenance_grocsoftware.oscmdshell.LinuxShell Class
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
- **oscmdshell**
- <a
  href="classcopyright__maintenance__grocsoftware_1_1oscmdshell_1_1LinuxShell.html"
  class="el">LinuxShell</a>

</div>

</div>

<div class="header">

<div class="summary">

[Public Member Functions](#pub-methods) \| [List of all
members](classcopyright__maintenance__grocsoftware_1_1oscmdshell_1_1LinuxShell-members.html)

</div>

<div class="headertitle">

<div class="title">

copyright_maintenance_grocsoftware.oscmdshell.LinuxShell Class Reference

</div>

</div>

</div>

<div class="contents">

Linux shell version.
[More...](classcopyright__maintenance__grocsoftware_1_1oscmdshell_1_1LinuxShell.html#details)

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
<tr id="r_a6155751233807012dab98ddb8e49b508"
class="even memitem:a6155751233807012dab98ddb8e49b508">
<td class="memItemLeft" style="text-align: right;"
data-valign="top">bool </td>
<td class="memItemRight" data-valign="bottom"><a
href="classcopyright__maintenance__grocsoftware_1_1oscmdshell_1_1LinuxShell.html#a6155751233807012dab98ddb8e49b508"
class="el">stream_edit</a> (self, str input_file_name, str searchregx,
str replaceregx, str output_file_name=None)</td>
</tr>
<tr class="odd memdesc:a6155751233807012dab98ddb8e49b508">
<td class="mdescLeft"> </td>
<td class="mdescRight">Inline stream editor function.<br />
</td>
</tr>
<tr class="even separator:a6155751233807012dab98ddb8e49b508">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_a9161cf9c7270fa92e9d734404f63a233"
class="odd memitem:a9161cf9c7270fa92e9d734404f63a233">
<td class="memItemLeft" style="text-align: right;"
data-valign="top">tuple </td>
<td class="memItemRight" data-valign="bottom"><a
href="classcopyright__maintenance__grocsoftware_1_1oscmdshell_1_1LinuxShell.html#a9161cf9c7270fa92e9d734404f63a233"
class="el">seach_file</a> (self, str input_file_name, str
searchregx)</td>
</tr>
<tr class="even memdesc:a9161cf9c7270fa92e9d734404f63a233">
<td class="mdescLeft"> </td>
<td class="mdescRight">String search within a file.<br />
</td>
</tr>
<tr class="odd separator:a9161cf9c7270fa92e9d734404f63a233">
<td colspan="2" class="memSeparator"> </td>
</tr>
</tbody>
</table>

<span id="details"></span>

## Detailed Description

<div class="textblock">

Linux shell version.

</div>

## Member Function Documentation

<span id="a9161cf9c7270fa92e9d734404f63a233"></span>

## <span class="permalink">[◆ ](#a9161cf9c7270fa92e9d734404f63a233)</span>seach_file()

<div class="memitem">

<div class="memproto">

|                                                                           |     |      |                    |
|---------------------------------------------------------------------------|-----|------|--------------------|
| tuple copyright_maintenance_grocsoftware.oscmdshell.LinuxShell.seach_file | (   |      | *self*,            |
|                                                                           |     | str  | *input_file_name*, |
|                                                                           |     | str  | *searchregx*       |
|                                                                           | )   |      |                    |

</div>

<div class="memdoc">

String search within a file.

Parameters  
|                 |                                                                |
|-----------------|----------------------------------------------------------------|
| input_file_name | (string): file_path and name of the input file                 |
| searchregx      | (regx string): Regx string describing the string to search for |

<!-- -->

Returns  
bool - True if found, False if there was an error

string list - matching string(s) or None if there was an error

</div>

</div>

<span id="a6155751233807012dab98ddb8e49b508"></span>

## <span class="permalink">[◆ ](#a6155751233807012dab98ddb8e49b508)</span>stream_edit()

<div class="memitem">

<div class="memproto">

|                                                                           |     |       |                              |
|---------------------------------------------------------------------------|-----|-------|------------------------------|
| bool copyright_maintenance_grocsoftware.oscmdshell.LinuxShell.stream_edit | (   |       | *self*,                      |
|                                                                           |     | str   | *input_file_name*,           |
|                                                                           |     | str   | *searchregx*,                |
|                                                                           |     | str   | *replaceregx*,               |
|                                                                           |     | str   | *output_file_name* = `None`  |
|                                                                           | )   |       |                              |

</div>

<div class="memdoc">

Inline stream editor function.

Parameters  
|                  |                                                                                |
|------------------|--------------------------------------------------------------------------------|
| input_file_name  | (string): file_path and name of the input file                                 |
| searchregx       | (regx string): Regx string describing the string to search for                 |
| replaceregx      | (regex string): Regx string describing the replacement string                  |
| output_file_name | (string): file_path and name of the output file or None to force inline change |

<!-- -->

Returns  
bool - True if replacement was successful, False if there was an error

</div>

</div>

------------------------------------------------------------------------

The documentation for this class was generated from the following file:

- src/copyright_maintenance_grocsoftware/**oscmdshell.py**

</div>

------------------------------------------------------------------------

<span class="small">Generated
by [<img src="doxygen.svg" class="footer" width="104" height="31"
alt="doxygen" />](https://www.doxygen.org/index.html) 1.9.8</span>
