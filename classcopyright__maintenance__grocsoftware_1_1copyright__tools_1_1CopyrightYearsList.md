---
generator: Doxygen 1.9.8
lang: en-US
title: "copyright_maintenance:
  copyright_maintenance_grocsoftware.copyright_tools.CopyrightYearsList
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
  href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightYearsList.html"
  class="el">CopyrightYearsList</a>

</div>

</div>

<div class="header">

<div class="summary">

[Public Member Functions](#pub-methods) \| [Protected Member
Functions](#pro-methods) \| [Protected Attributes](#pro-attribs) \|
[List of all
members](classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightYearsList-members.html)

</div>

<div class="headertitle">

<div class="title">

copyright_maintenance_grocsoftware.copyright_tools.CopyrightYearsList
Class Reference

</div>

</div>

</div>

<div class="contents">

Parse dates return data structure.
[More...](classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightYearsList.html#details)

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
<tr id="r_aa12f417a1aad2ed6ec316d82280e7cd1"
class="even memitem:aa12f417a1aad2ed6ec316d82280e7cd1">
<td class="memItemLeft" style="text-align: right;"
data-valign="top"> </td>
<td class="memItemRight" data-valign="bottom"><a
href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightYearsList.html#aa12f417a1aad2ed6ec316d82280e7cd1"
class="el">__init__</a> (self, str year_string, str year_regex, int
base_index=0)</td>
</tr>
<tr class="odd memdesc:aa12f417a1aad2ed6ec316d82280e7cd1">
<td class="mdescLeft"> </td>
<td class="mdescRight">Default constructor.<br />
</td>
</tr>
<tr class="even separator:aa12f417a1aad2ed6ec316d82280e7cd1">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_aa26509ea624463cfabe866b64bc48610"
class="odd memitem:aa26509ea624463cfabe866b64bc48610">
<td class="memItemLeft" style="text-align: right;"
data-valign="top">bool </td>
<td class="memItemRight" data-valign="bottom"><a
href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightYearsList.html#aa26509ea624463cfabe866b64bc48610"
class="el">is_valid</a> (self)</td>
</tr>
<tr class="even memdesc:aa26509ea624463cfabe866b64bc48610">
<td class="mdescLeft"> </td>
<td class="mdescRight"><ul>
<li>Determine if anything was added to the list</li>
</ul>
<br />
</td>
</tr>
<tr class="odd separator:aa26509ea624463cfabe866b64bc48610">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_a0c8d57480fbc6c7b9e46a025ed6821c7"
class="even memitem:a0c8d57480fbc6c7b9e46a025ed6821c7">
<td class="memItemLeft" style="text-align: right;"
data-valign="top">list </td>
<td class="memItemRight" data-valign="bottom"><a
href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightYearsList.html#a0c8d57480fbc6c7b9e46a025ed6821c7"
class="el">get_numeric_year_list</a> (self)</td>
</tr>
<tr class="odd memdesc:a0c8d57480fbc6c7b9e46a025ed6821c7">
<td class="mdescLeft"> </td>
<td class="mdescRight">Pull the numeric year data from the years
list.<br />
</td>
</tr>
<tr class="even separator:a0c8d57480fbc6c7b9e46a025ed6821c7">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_a25f2e922163ff1d2108313e6b499dce0"
class="odd memitem:a25f2e922163ff1d2108313e6b499dce0">
<td class="memItemLeft" style="text-align: right;"
data-valign="top">int </td>
<td class="memItemRight" data-valign="bottom"><a
href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightYearsList.html#a25f2e922163ff1d2108313e6b499dce0"
class="el">get_first_entry</a> (self)</td>
</tr>
<tr class="even memdesc:a25f2e922163ff1d2108313e6b499dce0">
<td class="mdescLeft"> </td>
<td class="mdescRight">Get the first year entry.<br />
</td>
</tr>
<tr class="odd separator:a25f2e922163ff1d2108313e6b499dce0">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_a3d203be975b1561b0dde46d1dc671ba0"
class="even memitem:a3d203be975b1561b0dde46d1dc671ba0">
<td class="memItemLeft" style="text-align: right;"
data-valign="top">int </td>
<td class="memItemRight" data-valign="bottom"><a
href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightYearsList.html#a3d203be975b1561b0dde46d1dc671ba0"
class="el">get_last_entry</a> (self)</td>
</tr>
<tr class="odd memdesc:a3d203be975b1561b0dde46d1dc671ba0">
<td class="mdescLeft"> </td>
<td class="mdescRight">Get the last year entry.<br />
</td>
</tr>
<tr class="even separator:a3d203be975b1561b0dde46d1dc671ba0">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_a71a6d485d3667b04327a6dd1229acd91"
class="odd memitem:a71a6d485d3667b04327a6dd1229acd91">
<td class="memItemLeft" style="text-align: right;"
data-valign="top">int </td>
<td class="memItemRight" data-valign="bottom"><a
href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightYearsList.html#a71a6d485d3667b04327a6dd1229acd91"
class="el">get_starting_string_index</a> (self)</td>
</tr>
<tr class="even memdesc:a71a6d485d3667b04327a6dd1229acd91">
<td class="mdescLeft"> </td>
<td class="mdescRight">Return the starting index of first year in the
year list.<br />
</td>
</tr>
<tr class="odd separator:a71a6d485d3667b04327a6dd1229acd91">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_ae772a59908649892a040952b5b22bfb4"
class="even memitem:ae772a59908649892a040952b5b22bfb4">
<td class="memItemLeft" style="text-align: right;"
data-valign="top">int </td>
<td class="memItemRight" data-valign="bottom"><a
href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightYearsList.html#ae772a59908649892a040952b5b22bfb4"
class="el">get_ending_string_index</a> (self)</td>
</tr>
<tr class="odd memdesc:ae772a59908649892a040952b5b22bfb4">
<td class="mdescLeft"> </td>
<td class="mdescRight">Return the ending index of last year in the year
list.<br />
</td>
</tr>
<tr class="even separator:ae772a59908649892a040952b5b22bfb4">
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
<tr id="r_a5f609afe2a55bd5ff3a95ed1f8ada8da"
class="even memitem:a5f609afe2a55bd5ff3a95ed1f8ada8da">
<td class="memItemLeft" style="text-align: right;"
data-valign="top">int </td>
<td class="memItemRight" data-valign="bottom"><a
href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightYearsList.html#a5f609afe2a55bd5ff3a95ed1f8ada8da"
class="el">_parse_year_from_date_str</a> (self, str year_str)</td>
</tr>
<tr class="odd memdesc:a5f609afe2a55bd5ff3a95ed1f8ada8da">
<td class="mdescLeft"> </td>
<td class="mdescRight">Convert year text to year int.<br />
</td>
</tr>
<tr class="even separator:a5f609afe2a55bd5ff3a95ed1f8ada8da">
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
<tr id="r_a1011ceacabf9d755ea525ecfea146591"
class="even memitem:a1011ceacabf9d755ea525ecfea146591">
<td class="memItemLeft" style="text-align: right;"
data-valign="top"><span id="a1011ceacabf9d755ea525ecfea146591"></span>
 </td>
<td class="memItemRight"
data-valign="bottom"><strong>_years</strong></td>
</tr>
<tr class="odd memdesc:a1011ceacabf9d755ea525ecfea146591">
<td class="mdescLeft"> </td>
<td class="mdescRight">List of found years as strings.<br />
</td>
</tr>
<tr class="even separator:a1011ceacabf9d755ea525ecfea146591">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_abba22c59763589f950f1ad97514b37c4"
class="odd memitem:abba22c59763589f950f1ad97514b37c4">
<td class="memItemLeft" style="text-align: right;"
data-valign="top"><span id="abba22c59763589f950f1ad97514b37c4"></span>
 </td>
<td class="memItemRight"
data-valign="bottom"><strong>_intyears</strong></td>
</tr>
<tr class="even memdesc:abba22c59763589f950f1ad97514b37c4">
<td class="mdescLeft"> </td>
<td class="mdescRight">List of found years as integers.<br />
</td>
</tr>
<tr class="odd separator:abba22c59763589f950f1ad97514b37c4">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_a3c4992b7f3f8324b8e3db53cd8056485"
class="even memitem:a3c4992b7f3f8324b8e3db53cd8056485">
<td class="memItemLeft" style="text-align: right;"
data-valign="top"><span id="a3c4992b7f3f8324b8e3db53cd8056485"></span>
 </td>
<td class="memItemRight"
data-valign="bottom"><strong>_start</strong></td>
</tr>
<tr class="odd memdesc:a3c4992b7f3f8324b8e3db53cd8056485">
<td class="mdescLeft"> </td>
<td class="mdescRight">Start index of the first date text within the
parsed input string.<br />
</td>
</tr>
<tr class="even separator:a3c4992b7f3f8324b8e3db53cd8056485">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_a32a20bc7d2d456d31d34840932fe4665"
class="odd memitem:a32a20bc7d2d456d31d34840932fe4665">
<td class="memItemLeft" style="text-align: right;"
data-valign="top"><span id="a32a20bc7d2d456d31d34840932fe4665"></span>
 </td>
<td class="memItemRight" data-valign="bottom"><strong>_end</strong></td>
</tr>
<tr class="even memdesc:a32a20bc7d2d456d31d34840932fe4665">
<td class="mdescLeft"> </td>
<td class="mdescRight">End index of the last date text within the parsed
input string.<br />
</td>
</tr>
<tr class="odd separator:a32a20bc7d2d456d31d34840932fe4665">
<td colspan="2" class="memSeparator"> </td>
</tr>
</tbody>
</table>

<span id="details"></span>

## Detailed Description

<div class="textblock">

Parse dates return data structure.

</div>

## Constructor & Destructor Documentation

<span id="aa12f417a1aad2ed6ec316d82280e7cd1"></span>

## <span class="permalink">[◆ ](#aa12f417a1aad2ed6ec316d82280e7cd1)</span>\_\_init\_\_()

<div class="memitem">

<div class="memproto">

|                                                                                    |     |       |                     |
|------------------------------------------------------------------------------------|-----|-------|---------------------|
| copyright_maintenance_grocsoftware.copyright_tools.CopyrightYearsList.\_\_init\_\_ | (   |       | *self*,             |
|                                                                                    |     | str   | *year_string*,      |
|                                                                                    |     | str   | *year_regex*,       |
|                                                                                    |     | int   | *base_index* = `0`  |
|                                                                                    | )   |       |                     |

</div>

<div class="memdoc">

Default constructor.

Parameters  
|             |                                                                     |
|-------------|---------------------------------------------------------------------|
| year_string | {string} - String to parse years from                               |
| year_regex  | {RegExp} - Regex year matching criteria                             |
| base_index  | {int} - Index of the year data substring within the original string |

</div>

</div>

## Member Function Documentation

<span id="a5f609afe2a55bd5ff3a95ed1f8ada8da"></span>

## <span class="permalink">[◆ ](#a5f609afe2a55bd5ff3a95ed1f8ada8da)</span>\_parse_year_from_date_str()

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
<td class="memname">int
copyright_maintenance_grocsoftware.copyright_tools.CopyrightYearsList._parse_year_from_date_str</td>
<td>(</td>
<td class="paramtype"> </td>
<td class="paramname"><em>self</em>,</td>
</tr>
<tr class="even">
<td class="paramkey"></td>
<td></td>
<td class="paramtype">str </td>
<td class="paramname"><em>year_str</em> </td>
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
class="mlabel">protected</span></span></td>
</tr>
</tbody>
</table>

</div>

<div class="memdoc">

Convert year text to year int.

Parameters  
|          |                                   |
|----------|-----------------------------------|
| year_str | {string} - Date string to convert |

<!-- -->

Returns  
int - Year as a numeric value

</div>

</div>

<span id="ae772a59908649892a040952b5b22bfb4"></span>

## <span class="permalink">[◆ ](#ae772a59908649892a040952b5b22bfb4)</span>get_ending_string_index()

<div class="memitem">

<div class="memproto">

|                                                                                                   |     |     |        |     |     |
|---------------------------------------------------------------------------------------------------|-----|-----|--------|-----|-----|
| int copyright_maintenance_grocsoftware.copyright_tools.CopyrightYearsList.get_ending_string_index | (   |     | *self* | )   |     |

</div>

<div class="memdoc">

Return the ending index of last year in the year list.

Returns -1 if the list is empty.

Returns  
int - Starting index of the first entry or -1 if list is empty

</div>

</div>

<span id="a25f2e922163ff1d2108313e6b499dce0"></span>

## <span class="permalink">[◆ ](#a25f2e922163ff1d2108313e6b499dce0)</span>get_first_entry()

<div class="memitem">

<div class="memproto">

|                                                                                           |     |     |        |     |     |
|-------------------------------------------------------------------------------------------|-----|-----|--------|-----|-----|
| int copyright_maintenance_grocsoftware.copyright_tools.CopyrightYearsList.get_first_entry | (   |     | *self* | )   |     |

</div>

<div class="memdoc">

Get the first year entry.

Returns  
Entry 0 or None if the list is empty

</div>

</div>

<span id="a3d203be975b1561b0dde46d1dc671ba0"></span>

## <span class="permalink">[◆ ](#a3d203be975b1561b0dde46d1dc671ba0)</span>get_last_entry()

<div class="memitem">

<div class="memproto">

|                                                                                          |     |     |        |     |     |
|------------------------------------------------------------------------------------------|-----|-----|--------|-----|-----|
| int copyright_maintenance_grocsoftware.copyright_tools.CopyrightYearsList.get_last_entry | (   |     | *self* | )   |     |

</div>

<div class="memdoc">

Get the last year entry.

Returns  
Last year entry or None if the list is empty

</div>

</div>

<span id="a0c8d57480fbc6c7b9e46a025ed6821c7"></span>

## <span class="permalink">[◆ ](#a0c8d57480fbc6c7b9e46a025ed6821c7)</span>get_numeric_year_list()

<div class="memitem">

<div class="memproto">

|                                                                                                  |     |     |        |     |     |
|--------------------------------------------------------------------------------------------------|-----|-----|--------|-----|-----|
| list copyright_maintenance_grocsoftware.copyright_tools.CopyrightYearsList.get_numeric_year_list | (   |     | *self* | )   |     |

</div>

<div class="memdoc">

Pull the numeric year data from the years list.

Returns  
int\[\] - Numeric List of years

</div>

</div>

<span id="a71a6d485d3667b04327a6dd1229acd91"></span>

## <span class="permalink">[◆ ](#a71a6d485d3667b04327a6dd1229acd91)</span>get_starting_string_index()

<div class="memitem">

<div class="memproto">

|                                                                                                     |     |     |        |     |     |
|-----------------------------------------------------------------------------------------------------|-----|-----|--------|-----|-----|
| int copyright_maintenance_grocsoftware.copyright_tools.CopyrightYearsList.get_starting_string_index | (   |     | *self* | )   |     |

</div>

<div class="memdoc">

Return the starting index of first year in the year list.

Returns -1 if the list is empty.

Returns  
int - Starting index of the first entry or -1 if list is empty

</div>

</div>

<span id="aa26509ea624463cfabe866b64bc48610"></span>

## <span class="permalink">[◆ ](#aa26509ea624463cfabe866b64bc48610)</span>is_valid()

<div class="memitem">

<div class="memproto">

|                                                                                     |     |     |        |     |     |
|-------------------------------------------------------------------------------------|-----|-----|--------|-----|-----|
| bool copyright_maintenance_grocsoftware.copyright_tools.CopyrightYearsList.is_valid | (   |     | *self* | )   |     |

</div>

<div class="memdoc">

- Determine if anything was added to the list

Returns  
\- True if list is not empty, else false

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
