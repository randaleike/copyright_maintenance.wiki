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
    href="GetFileSystemYears"
    class="el">GetFileSystemYears</a>

[Public Member Functions](#pub-methods) | [Protected
Attributes](#pro-attribs) | [List of all
members](GetFileSystemYears-members)

copyright\_maintenance\_grocsoftware.file\_dates.GetFileSystemYears
Class Reference

File system creation and last modification identification class.
[More...](GetFileSystemYears#details)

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
href="GetFileSystemYears#a2d8df3048faeb2b71d5f76ccc4960f3c"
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
href="GetFileSystemYears#a1ac871cbcc757a8f27c5f5ed2a0bf7d0"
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
href="GetFileSystemYears#aa935889ddb0ced80dcf1b95c4c364239"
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

File system creation and last modification identification class.

## Constructor & Destructor Documentation

<span id="a2d8df3048faeb2b71d5f76ccc4960f3c"></span>

## <span class="permalink">[◆ ](#a2d8df3048faeb2b71d5f76ccc4960f3c)</span>\_\_init\_\_()

<table class="memname">
<tbody>
<tr class="odd">
<td
class="memname">copyright_maintenance_grocsoftware.file_dates.GetFileSystemYears.__init__</td>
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

<span id="a1ac871cbcc757a8f27c5f5ed2a0bf7d0"></span>

## <span class="permalink">[◆ ](#a1ac871cbcc757a8f27c5f5ed2a0bf7d0)</span>cvt\_timestamp\_to\_year()

<table class="memname">
<tbody>
<tr class="odd">
<td class="memname">str
copyright_maintenance_grocsoftware.file_dates.GetFileSystemYears.cvt_timestamp_to_year</td>
<td>(</td>
<td class="paramtype"> </td>
<td class="paramname"><em>self</em>,</td>
</tr>
<tr class="even">
<td class="paramkey"></td>
<td></td>
<td class="paramtype">float </td>
<td class="paramname"><em>seconds</em> </td>
</tr>
<tr class="odd">
<td></td>
<td>)</td>
<td></td>
<td></td>
</tr>
</tbody>
</table>

Convert the input seconds timestamp to the year value.

Parameters  
<table class="params">
<tbody>
<tr class="odd">
<td class="paramname">seconds</td>
<td>(float) Number of seconds since 01-Jan-1970</td>
</tr>
</tbody>
</table>

<!-- -->

Returns  
str - Year value string corresponding to the input seconds or None if
there was a conversion error

<span id="aa935889ddb0ced80dcf1b95c4c364239"></span>

## <span class="permalink">[◆ ](#aa935889ddb0ced80dcf1b95c4c364239)</span>get\_file\_years()

<table class="memname">
<tbody>
<tr class="odd">
<td class="memname">tuple
copyright_maintenance_grocsoftware.file_dates.GetFileSystemYears.get_file_years</td>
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

------------------------------------------------------------------------

The documentation for this class was generated from the following file:

-   src/copyright\_maintenance\_grocsoftware/**file\_dates.py**

------------------------------------------------------------------------

<span class="small">Generated
by [<img src="doxygen.svg" class="footer" width="104" height="31"
alt="doxygen" />](https://www.doxygen.org/index) 1.9.8</span>
