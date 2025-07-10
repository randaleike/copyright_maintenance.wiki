---
generator: Doxygen 1.9.8
lang: en-US
title: "copyright_maintenance:
  copyright_maintenance_grocsoftware.comment_block.TextFileCommentBlock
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
- **comment_block**
- <a
  href="classcopyright__maintenance__grocsoftware_1_1comment__block_1_1TextFileCommentBlock.html"
  class="el">TextFileCommentBlock</a>

</div>

</div>

<div class="header">

<div class="summary">

[Public Member Functions](#pub-methods) \| [Public
Attributes](#pub-attribs) \| [Protected Attributes](#pro-attribs) \|
[List of all
members](classcopyright__maintenance__grocsoftware_1_1comment__block_1_1TextFileCommentBlock-members.html)

</div>

<div class="headertitle">

<div class="title">

copyright_maintenance_grocsoftware.comment_block.TextFileCommentBlock
Class Reference

</div>

</div>

</div>

<div class="contents">

Identify the start and end of a comment text block.
[More...](classcopyright__maintenance__grocsoftware_1_1comment__block_1_1TextFileCommentBlock.html#details)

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
<tr id="r_af4cf4ebb2e3bfcc8fc3cb59d5d0601ea"
class="even memitem:af4cf4ebb2e3bfcc8fc3cb59d5d0601ea">
<td class="memItemLeft" style="text-align: right;"
data-valign="top"> </td>
<td class="memItemRight" data-valign="bottom"><a
href="classcopyright__maintenance__grocsoftware_1_1comment__block_1_1TextFileCommentBlock.html#af4cf4ebb2e3bfcc8fc3cb59d5d0601ea"
class="el">__init__</a> (self, input_file)</td>
</tr>
<tr class="odd memdesc:af4cf4ebb2e3bfcc8fc3cb59d5d0601ea">
<td class="mdescLeft"> </td>
<td class="mdescRight">Constructor.<br />
</td>
</tr>
<tr class="even separator:af4cf4ebb2e3bfcc8fc3cb59d5d0601ea">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_a2b5e9249a072da9942cdddf71bffcd79"
class="odd memitem:a2b5e9249a072da9942cdddf71bffcd79">
<td class="memItemLeft" style="text-align: right;"
data-valign="top">bool </td>
<td class="memItemRight" data-valign="bottom"><a
href="classcopyright__maintenance__grocsoftware_1_1comment__block_1_1TextFileCommentBlock.html#a2b5e9249a072da9942cdddf71bffcd79"
class="el">is_current_line_comment_start</a> (self, str
current_line)</td>
</tr>
<tr class="even memdesc:a2b5e9249a072da9942cdddf71bffcd79">
<td class="mdescLeft"> </td>
<td class="mdescRight">Determine if the input current line is the start
of a comment block.<br />
</td>
</tr>
<tr class="odd separator:a2b5e9249a072da9942cdddf71bffcd79">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_a84c6a6253746a5745cc8198f375635bb"
class="even memitem:a84c6a6253746a5745cc8198f375635bb">
<td class="memItemLeft" style="text-align: right;"
data-valign="top">bool </td>
<td class="memItemRight" data-valign="bottom"><a
href="classcopyright__maintenance__grocsoftware_1_1comment__block_1_1TextFileCommentBlock.html#a84c6a6253746a5745cc8198f375635bb"
class="el">is_current_line_comment_end</a> (self, str current_line)</td>
</tr>
<tr class="odd memdesc:a84c6a6253746a5745cc8198f375635bb">
<td class="mdescLeft"> </td>
<td class="mdescRight">Check if the line is the end of a comment
block.<br />
</td>
</tr>
<tr class="even separator:a84c6a6253746a5745cc8198f375635bb">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_ab331292f17b8bd1a1652e21731d2b07e"
class="odd memitem:ab331292f17b8bd1a1652e21731d2b07e">
<td class="memItemLeft" style="text-align: right;"
data-valign="top"> </td>
<td class="memItemRight" data-valign="bottom"><a
href="classcopyright__maintenance__grocsoftware_1_1comment__block_1_1TextFileCommentBlock.html#ab331292f17b8bd1a1652e21731d2b07e"
class="el">find_next_comment_block</a> (self)</td>
</tr>
<tr class="even memdesc:ab331292f17b8bd1a1652e21731d2b07e">
<td class="mdescLeft"> </td>
<td class="mdescRight">Scan the current file from the current location
to find a comment block.<br />
</td>
</tr>
<tr class="odd separator:ab331292f17b8bd1a1652e21731d2b07e">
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
<tr id="r_a0cdcb7453f2d4eaa35bd51c1819a3396"
class="even memitem:a0cdcb7453f2d4eaa35bd51c1819a3396">
<td class="memItemLeft" style="text-align: right;"
data-valign="top"><span id="a0cdcb7453f2d4eaa35bd51c1819a3396"></span>
 </td>
<td class="memItemRight"
data-valign="bottom"><strong>comment_blk_strt_off</strong></td>
</tr>
<tr class="odd memdesc:a0cdcb7453f2d4eaa35bd51c1819a3396">
<td class="mdescLeft"> </td>
<td class="mdescRight">File offset of the copyright comment block start
if found or None if not found.<br />
</td>
</tr>
<tr class="even separator:a0cdcb7453f2d4eaa35bd51c1819a3396">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_a6ae6f5de9d7a4a9f980d497e87d1c47d"
class="odd memitem:a6ae6f5de9d7a4a9f980d497e87d1c47d">
<td class="memItemLeft" style="text-align: right;"
data-valign="top"><span id="a6ae6f5de9d7a4a9f980d497e87d1c47d"></span>
 </td>
<td class="memItemRight"
data-valign="bottom"><strong>comment_blk_eol_off</strong></td>
</tr>
<tr class="even memdesc:a6ae6f5de9d7a4a9f980d497e87d1c47d">
<td class="mdescLeft"> </td>
<td class="mdescRight">File offset of the copyright comment block end if
found or None if not found.<br />
</td>
</tr>
<tr class="odd separator:a6ae6f5de9d7a4a9f980d497e87d1c47d">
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
<tr id="r_a175b9bf99fdec05110e64980e5e7997f"
class="even memitem:a175b9bf99fdec05110e64980e5e7997f">
<td class="memItemLeft" style="text-align: right;"
data-valign="top"><span id="a175b9bf99fdec05110e64980e5e7997f"></span>
 </td>
<td class="memItemRight"
data-valign="bottom"><strong>_input_file</strong></td>
</tr>
<tr class="odd memdesc:a175b9bf99fdec05110e64980e5e7997f">
<td class="mdescLeft"> </td>
<td class="mdescRight">File to parse and look for the copyright
message.<br />
</td>
</tr>
<tr class="even separator:a175b9bf99fdec05110e64980e5e7997f">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_a9117bf3b251ceb18755e233559c6f8ed"
class="odd memitem:a9117bf3b251ceb18755e233559c6f8ed">
<td class="memItemLeft" style="text-align: right;"
data-valign="top"><span id="a9117bf3b251ceb18755e233559c6f8ed"></span>
 </td>
<td class="memItemRight"
data-valign="bottom"><strong>_foundtext_start</strong></td>
</tr>
<tr class="even memdesc:a9117bf3b251ceb18755e233559c6f8ed">
<td class="mdescLeft"> </td>
<td class="mdescRight">False until a non-blank line is found.<br />
</td>
</tr>
<tr class="odd separator:a9117bf3b251ceb18755e233559c6f8ed">
<td colspan="2" class="memSeparator"> </td>
</tr>
</tbody>
</table>

<span id="details"></span>

## Detailed Description

<div class="textblock">

Identify the start and end of a comment text block.

</div>

## Constructor & Destructor Documentation

<span id="af4cf4ebb2e3bfcc8fc3cb59d5d0601ea"></span>

## <span class="permalink">[◆ ](#af4cf4ebb2e3bfcc8fc3cb59d5d0601ea)</span>\_\_init\_\_()

<div class="memitem">

<div class="memproto">

|                                                                                    |     |     |               |
|------------------------------------------------------------------------------------|-----|-----|---------------|
| copyright_maintenance_grocsoftware.comment_block.TextFileCommentBlock.\_\_init\_\_ | (   |     | *self*,       |
|                                                                                    |     |     | *input_file*  |
|                                                                                    | )   |     |               |

</div>

<div class="memdoc">

Constructor.

Parameters  
|            |                                                                       |
|------------|-----------------------------------------------------------------------|
| input_file | (file): Open file object to read and identify the copyright block in. |

</div>

</div>

## Member Function Documentation

<span id="ab331292f17b8bd1a1652e21731d2b07e"></span>

## <span class="permalink">[◆ ](#ab331292f17b8bd1a1652e21731d2b07e)</span>find_next_comment_block()

<div class="memitem">

<div class="memproto">

|                                                                                               |     |     |        |     |     |
|-----------------------------------------------------------------------------------------------|-----|-----|--------|-----|-----|
| copyright_maintenance_grocsoftware.comment_block.TextFileCommentBlock.find_next_comment_block | (   |     | *self* | )   |     |

</div>

<div class="memdoc">

Scan the current file from the current location to find a comment block.

Returns  
bool: True if comment block found, else False

</div>

</div>

<span id="a84c6a6253746a5745cc8198f375635bb"></span>

## <span class="permalink">[◆ ](#a84c6a6253746a5745cc8198f375635bb)</span>is_current_line_comment_end()

<div class="memitem">

<div class="memproto">

|                                                                                                        |     |      |                 |
|--------------------------------------------------------------------------------------------------------|-----|------|-----------------|
| bool copyright_maintenance_grocsoftware.comment_block.TextFileCommentBlock.is_current_line_comment_end | (   |      | *self*,         |
|                                                                                                        |     | str  | *current_line*  |
|                                                                                                        | )   |      |                 |

</div>

<div class="memdoc">

Check if the line is the end of a comment block.

Parameters  
|              |                                                      |
|--------------|------------------------------------------------------|
| current_line | (string): current line current line of the test file |

<!-- -->

Returns  
bool: True if the current line is the end of a comment block, else False

</div>

</div>

<span id="a2b5e9249a072da9942cdddf71bffcd79"></span>

## <span class="permalink">[◆ ](#a2b5e9249a072da9942cdddf71bffcd79)</span>is_current_line_comment_start()

<div class="memitem">

<div class="memproto">

|                                                                                                          |     |      |                 |
|----------------------------------------------------------------------------------------------------------|-----|------|-----------------|
| bool copyright_maintenance_grocsoftware.comment_block.TextFileCommentBlock.is_current_line_comment_start | (   |      | *self*,         |
|                                                                                                          |     | str  | *current_line*  |
|                                                                                                          | )   |      |                 |

</div>

<div class="memdoc">

Determine if the input current line is the start of a comment block.

Parameters  
|              |                                                      |
|--------------|------------------------------------------------------|
| current_line | (string): current line current line of the test file |

<!-- -->

Returns  
bool: True if this line is the start of a comment block, else False

</div>

</div>

------------------------------------------------------------------------

The documentation for this class was generated from the following file:

- src/copyright_maintenance_grocsoftware/**comment_block.py**

</div>

------------------------------------------------------------------------

<span class="small">Generated
by [<img src="doxygen.svg" class="footer" width="104" height="31"
alt="doxygen" />](https://www.doxygen.org/index.html) 1.9.8</span>
