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
-   **oscmdshell**
-   <a
    href="LinuxShell"
    class="el">LinuxShell</a>

[Public Member Functions](#pub-methods) | [List of all
members](LinuxShell-members)

copyright\_maintenance\_grocsoftware.oscmdshell.LinuxShell Class
Reference

Linux shell version.
[More...](LinuxShell#details)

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
href="LinuxShell#a6155751233807012dab98ddb8e49b508"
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
href="LinuxShell#a9161cf9c7270fa92e9d734404f63a233"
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

Linux shell version.

## Member Function Documentation

<span id="a9161cf9c7270fa92e9d734404f63a233"></span>

## <span class="permalink">[◆ ](#a9161cf9c7270fa92e9d734404f63a233)</span>seach\_file()

<table class="memname">
<tbody>
<tr class="odd">
<td class="memname">tuple
copyright_maintenance_grocsoftware.oscmdshell.LinuxShell.seach_file</td>
<td>(</td>
<td class="paramtype"> </td>
<td class="paramname"><em>self</em>,</td>
</tr>
<tr class="even">
<td class="paramkey"></td>
<td></td>
<td class="paramtype">str </td>
<td class="paramname"><em>input_file_name</em>,</td>
</tr>
<tr class="odd">
<td class="paramkey"></td>
<td></td>
<td class="paramtype">str </td>
<td class="paramname"><em>searchregx</em> </td>
</tr>
<tr class="even">
<td></td>
<td>)</td>
<td></td>
<td></td>
</tr>
</tbody>
</table>

String search within a file.

Parameters  
<table class="params">
<tbody>
<tr class="odd">
<td class="paramname">input_file_name</td>
<td>(string): file_path and name of the input file</td>
</tr>
<tr class="even">
<td class="paramname">searchregx</td>
<td>(regx string): Regx string describing the string to search for</td>
</tr>
</tbody>
</table>

<!-- -->

Returns  
bool - True if found, False if there was an error

string list - matching string(s) or None if there was an error

<span id="a6155751233807012dab98ddb8e49b508"></span>

## <span class="permalink">[◆ ](#a6155751233807012dab98ddb8e49b508)</span>stream\_edit()

<table class="memname">
<tbody>
<tr class="odd">
<td class="memname">bool
copyright_maintenance_grocsoftware.oscmdshell.LinuxShell.stream_edit</td>
<td>(</td>
<td class="paramtype"> </td>
<td class="paramname"><em>self</em>,</td>
</tr>
<tr class="even">
<td class="paramkey"></td>
<td></td>
<td class="paramtype">str </td>
<td class="paramname"><em>input_file_name</em>,</td>
</tr>
<tr class="odd">
<td class="paramkey"></td>
<td></td>
<td class="paramtype">str </td>
<td class="paramname"><em>searchregx</em>,</td>
</tr>
<tr class="even">
<td class="paramkey"></td>
<td></td>
<td class="paramtype">str </td>
<td class="paramname"><em>replaceregx</em>,</td>
</tr>
<tr class="odd">
<td class="paramkey"></td>
<td></td>
<td class="paramtype">str  </td>
<td class="paramname"><em>output_file_name</em> =
<code>None</code> </td>
</tr>
<tr class="even">
<td></td>
<td>)</td>
<td></td>
<td></td>
</tr>
</tbody>
</table>

Inline stream editor function.

Parameters  
<table class="params">
<tbody>
<tr class="odd">
<td class="paramname">input_file_name</td>
<td>(string): file_path and name of the input file</td>
</tr>
<tr class="even">
<td class="paramname">searchregx</td>
<td>(regx string): Regx string describing the string to search for</td>
</tr>
<tr class="odd">
<td class="paramname">replaceregx</td>
<td>(regex string): Regx string describing the replacement string</td>
</tr>
<tr class="even">
<td class="paramname">output_file_name</td>
<td>(string): file_path and name of the output file or None to force
inline change</td>
</tr>
</tbody>
</table>

<!-- -->

Returns  
bool - True if replacement was successful, False if there was an error

------------------------------------------------------------------------

The documentation for this class was generated from the following file:

-   src/copyright\_maintenance\_grocsoftware/**oscmdshell.py**

------------------------------------------------------------------------

<span class="small">Generated
by [<img src="doxygen.svg" class="footer" width="104" height="31"
alt="doxygen" />](https://www.doxygen.org/index) 1.9.8</span>
