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
    href="WindowsPowerShell"
    class="el">WindowsPowerShell</a>

[Public Member Functions](#pub-methods) | [Protected
Attributes](#pro-attribs) | [List of all
members](WindowsPowerShell-members)

copyright\_maintenance\_grocsoftware.oscmdshell.WindowsPowerShell Class
Reference

Windows shell version.
[More...](WindowsPowerShell#details)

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
<tr id="r_af269a1598e430216034056b862cbe60b"
class="even memitem:af269a1598e430216034056b862cbe60b">
<td class="memItemLeft" style="text-align: right;"
data-valign="top"><span id="af269a1598e430216034056b862cbe60b"></span>
 </td>
<td class="memItemRight" data-valign="bottom"><strong>__init__</strong>
(self)</td>
</tr>
<tr class="odd memdesc:af269a1598e430216034056b862cbe60b">
<td class="mdescLeft"> </td>
<td class="mdescRight">Default constructor.<br />
</td>
</tr>
<tr class="even separator:af269a1598e430216034056b862cbe60b">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_ada39c484d9e0021e975a83e7ac5a9505"
class="odd memitem:ada39c484d9e0021e975a83e7ac5a9505">
<td class="memItemLeft" style="text-align: right;"
data-valign="top">bool </td>
<td class="memItemRight" data-valign="bottom"><a
href="WindowsPowerShell#ada39c484d9e0021e975a83e7ac5a9505"
class="el">stream_edit</a> (self, str input_file_name, str searchregx,
str replaceregx, str output_file_name=None)</td>
</tr>
<tr class="even memdesc:ada39c484d9e0021e975a83e7ac5a9505">
<td class="mdescLeft"> </td>
<td class="mdescRight">Inline stream editor function.<br />
</td>
</tr>
<tr class="odd separator:ada39c484d9e0021e975a83e7ac5a9505">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_ae5b275ec590b327bedf2729576eb3937"
class="even memitem:ae5b275ec590b327bedf2729576eb3937">
<td class="memItemLeft" style="text-align: right;"
data-valign="top">tuple </td>
<td class="memItemRight" data-valign="bottom"><a
href="WindowsPowerShell#ae5b275ec590b327bedf2729576eb3937"
class="el">seach_file</a> (self, str input_file_name, str
searchregx)</td>
</tr>
<tr class="odd memdesc:ae5b275ec590b327bedf2729576eb3937">
<td class="mdescLeft"> </td>
<td class="mdescRight">String search within a file.<br />
</td>
</tr>
<tr class="even separator:ae5b275ec590b327bedf2729576eb3937">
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
<tr id="r_a3257eee7796a052184e940497dcb3d5a"
class="even memitem:a3257eee7796a052184e940497dcb3d5a">
<td class="memItemLeft" style="text-align: right;"
data-valign="top"><span id="a3257eee7796a052184e940497dcb3d5a"></span>
 </td>
<td class="memItemRight"
data-valign="bottom"><strong>_windows_version</strong></td>
</tr>
<tr class="odd memdesc:a3257eee7796a052184e940497dcb3d5a">
<td class="mdescLeft"> </td>
<td class="mdescRight">Windows version used to determine the correct
tool and sequence.<br />
</td>
</tr>
<tr class="even separator:a3257eee7796a052184e940497dcb3d5a">
<td colspan="2" class="memSeparator"> </td>
</tr>
</tbody>
</table>

<span id="details"></span>

## Detailed Description

Windows shell version.

## Member Function Documentation

<span id="ae5b275ec590b327bedf2729576eb3937"></span>

## <span class="permalink">[◆ ](#ae5b275ec590b327bedf2729576eb3937)</span>seach\_file()

<table class="memname">
<tbody>
<tr class="odd">
<td class="memname">tuple
copyright_maintenance_grocsoftware.oscmdshell.WindowsPowerShell.seach_file</td>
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

<span id="ada39c484d9e0021e975a83e7ac5a9505"></span>

## <span class="permalink">[◆ ](#ada39c484d9e0021e975a83e7ac5a9505)</span>stream\_edit()

<table class="memname">
<tbody>
<tr class="odd">
<td class="memname">bool
copyright_maintenance_grocsoftware.oscmdshell.WindowsPowerShell.stream_edit</td>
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
