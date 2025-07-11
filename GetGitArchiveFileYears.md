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

Loading...

Searching...

No Matches

-   **copyright\_maintenance\_grocsoftware**
-   **file\_dates**
-   <a
    href="GetGitArchiveFileYears"
    class="el">GetGitArchiveFileYears</a>

[Public Member Functions](#pub-methods) | [Protected
Attributes](#pro-attribs) | [List of all
members](GetGitArchiveFileYears-members)

copyright\_maintenance\_grocsoftware.file\_dates.GetGitArchiveFileYears
Class Reference

File creation and last modification from git archive class.
[More...](GetGitArchiveFileYears#details)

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
<tr id="r_a9b990f445a252efcc7ef2959f58a0f1a"
class="even memitem:a9b990f445a252efcc7ef2959f58a0f1a">
<td class="memItemLeft" style="text-align: right;"
data-valign="top"> </td>
<td class="memItemRight" data-valign="bottom"><a
href="GetGitArchiveFileYears#a9b990f445a252efcc7ef2959f58a0f1a"
class="el">__init__</a> (self, str file_path)</td>
</tr>
<tr class="odd memdesc:a9b990f445a252efcc7ef2959f58a0f1a">
<td class="mdescLeft"> </td>
<td class="mdescRight">Constructor.<br />
</td>
</tr>
<tr class="even separator:a9b990f445a252efcc7ef2959f58a0f1a">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_ac90b9112de213d5aabe88b402076ce33"
class="odd memitem:ac90b9112de213d5aabe88b402076ce33">
<td class="memItemLeft" style="text-align: right;"
data-valign="top">str </td>
<td class="memItemRight" data-valign="bottom"><a
href="GetGitArchiveFileYears#ac90b9112de213d5aabe88b402076ce33"
class="el">get_creation_year</a> (self)</td>
</tr>
<tr class="even memdesc:ac90b9112de213d5aabe88b402076ce33">
<td class="mdescLeft"> </td>
<td class="mdescRight">Get the file creation year from the git
archive.<br />
</td>
</tr>
<tr class="odd separator:ac90b9112de213d5aabe88b402076ce33">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_a52344528b0ab4dbf225742708601f960"
class="even memitem:a52344528b0ab4dbf225742708601f960">
<td class="memItemLeft" style="text-align: right;"
data-valign="top">str </td>
<td class="memItemRight" data-valign="bottom"><a
href="GetGitArchiveFileYears#a52344528b0ab4dbf225742708601f960"
class="el">get_last_modification_year</a> (self)</td>
</tr>
<tr class="odd memdesc:a52344528b0ab4dbf225742708601f960">
<td class="mdescLeft"> </td>
<td class="mdescRight">Get the file last modification year from the git
archive.<br />
</td>
</tr>
<tr class="even separator:a52344528b0ab4dbf225742708601f960">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_ae9602bda576727a6701b0dd5e03ecfff"
class="odd memitem:ae9602bda576727a6701b0dd5e03ecfff">
<td class="memItemLeft" style="text-align: right;"
data-valign="top">tuple </td>
<td class="memItemRight" data-valign="bottom"><a
href="GetGitArchiveFileYears#ae9602bda576727a6701b0dd5e03ecfff"
class="el">get_file_years</a> (self)</td>
</tr>
<tr class="even memdesc:ae9602bda576727a6701b0dd5e03ecfff">
<td class="mdescLeft"> </td>
<td class="mdescRight">Get the file creation year and last modification
n year.<br />
</td>
</tr>
<tr class="odd separator:ae9602bda576727a6701b0dd5e03ecfff">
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
<tr id="r_ac929d047cc423f66ed8f5d4619c30961"
class="even memitem:ac929d047cc423f66ed8f5d4619c30961">
<td class="memItemLeft" style="text-align: right;"
data-valign="top"><span id="ac929d047cc423f66ed8f5d4619c30961"></span>
 </td>
<td class="memItemRight"
data-valign="bottom"><strong>_file_path</strong></td>
</tr>
<tr class="odd memdesc:ac929d047cc423f66ed8f5d4619c30961">
<td class="mdescLeft"> </td>
<td class="mdescRight">Path/file name of the file to process.<br />
</td>
</tr>
<tr class="even separator:ac929d047cc423f66ed8f5d4619c30961">
<td colspan="2" class="memSeparator"> </td>
</tr>
</tbody>
</table>

<span id="details"></span>

## Detailed Description

File creation and last modification from git archive class.

## Constructor & Destructor Documentation

<span id="a9b990f445a252efcc7ef2959f58a0f1a"></span>

## <span class="permalink">[◆ ](#a9b990f445a252efcc7ef2959f58a0f1a)</span>\_\_init\_\_()

<table class="memname">
<tbody>
<tr class="odd">
<td
class="memname">copyright_maintenance_grocsoftware.file_dates.GetGitArchiveFileYears.__init__</td>
<td>(</td>
<td class="paramtype"> </td>
<td class="paramname"><em>self</em>,</td>
</tr>
<tr class="even">
<td class="paramkey"></td>
<td></td>
<td class="paramtype">str </td>
<td class="paramname"><em>file_path</em> </td>
</tr>
<tr class="odd">
<td></td>
<td>)</td>
<td></td>
<td></td>
</tr>
</tbody>
</table>

Constructor.

Parameters  
<table class="params">
<tbody>
<tr class="odd">
<td class="paramname">file_path</td>
<td>(string): Path and file name of the file to query</td>
</tr>
</tbody>
</table>

## Member Function Documentation

<span id="ac90b9112de213d5aabe88b402076ce33"></span>

## <span class="permalink">[◆ ](#ac90b9112de213d5aabe88b402076ce33)</span>get\_creation\_year()

<table class="memname">
<tbody>
<tr class="odd">
<td class="memname">str
copyright_maintenance_grocsoftware.file_dates.GetGitArchiveFileYears.get_creation_year</td>
<td>(</td>
<td class="paramtype"> </td>
<td class="paramname"><em>self</em></td>
<td>)</td>
<td></td>
</tr>
</tbody>
</table>

Get the file creation year from the git archive.

Returns  
str - creation year string or None if the git call failed

<span id="ae9602bda576727a6701b0dd5e03ecfff"></span>

## <span class="permalink">[◆ ](#ae9602bda576727a6701b0dd5e03ecfff)</span>get\_file\_years()

<table class="memname">
<tbody>
<tr class="odd">
<td class="memname">tuple
copyright_maintenance_grocsoftware.file_dates.GetGitArchiveFileYears.get_file_years</td>
<td>(</td>
<td class="paramtype"> </td>
<td class="paramname"><em>self</em></td>
<td>)</td>
<td></td>
</tr>
</tbody>
</table>

Get the file creation year and last modification n year.

Returns  
tuple - creation year string, last modification year string

<span id="a52344528b0ab4dbf225742708601f960"></span>

## <span class="permalink">[◆ ](#a52344528b0ab4dbf225742708601f960)</span>get\_last\_modification\_year()

<table class="memname">
<tbody>
<tr class="odd">
<td class="memname">str
copyright_maintenance_grocsoftware.file_dates.GetGitArchiveFileYears.get_last_modification_year</td>
<td>(</td>
<td class="paramtype"> </td>
<td class="paramname"><em>self</em></td>
<td>)</td>
<td></td>
</tr>
</tbody>
</table>

Get the file last modification year from the git archive.

Returns  
str - last modification year string or None if the git call failed

------------------------------------------------------------------------

The documentation for this class was generated from the following file:

-   src/copyright\_maintenance\_grocsoftware/**file\_dates.py**

------------------------------------------------------------------------

<span class="small">Generated
by [<img src="doxygen.svg" class="footer" width="104" height="31"
alt="doxygen" />](https://www.doxygen.org/index) 1.9.8</span>
