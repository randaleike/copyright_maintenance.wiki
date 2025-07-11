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
-   **copyright\_finder**
-   <a
    href="CopyrightFinder"
    class="el">CopyrightFinder</a>

[Public Member Functions](#pub-methods) | [Protected
Attributes](#pro-attribs) | [List of all
members](CopyrightFinder-members)

copyright\_maintenance\_grocsoftware.copyright\_finder.CopyrightFinder
Class Reference

Copyright message finder class.
[More...](CopyrightFinder#details)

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
href="CopyrightFinder#a08e2d54030a5d7083e847fb7feb4693b"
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
href="CopyrightFinder#a73f0f672d5b9b1aa27004a2bb12e1cd7"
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
href="CopyrightFinder#ae8d21246592c765be6127942a3fbe37f"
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
href="CopyrightFinder#a772665fcafc0c68428041eb5d346e0f7"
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

Copyright message finder class.

## Constructor & Destructor Documentation

<span id="a08e2d54030a5d7083e847fb7feb4693b"></span>

## <span class="permalink">[◆ ](#a08e2d54030a5d7083e847fb7feb4693b)</span>\_\_init\_\_()

<table class="memname">
<tbody>
<tr class="odd">
<td
class="memname">copyright_maintenance_grocsoftware.copyright_finder.CopyrightFinder.__init__</td>
<td>(</td>
<td class="paramtype"> </td>
<td class="paramname"><em>self</em>,</td>
</tr>
<tr class="even">
<td class="paramkey"></td>
<td></td>
<td class="paramtype"> </td>
<td class="paramname"><em>parser</em> = <code>None</code> </td>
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
<td class="paramname">parser</td>
<td>(CopyrightParse object) - Copyright parser object to use or None to
use a default parser</td>
</tr>
</tbody>
</table>

## Member Function Documentation

<span id="a772665fcafc0c68428041eb5d346e0f7"></span>

## <span class="permalink">[◆ ](#a772665fcafc0c68428041eb5d346e0f7)</span>find\_all\_copyright\_msg()

<table class="memname">
<tbody>
<tr class="odd">
<td class="memname">tuple
copyright_maintenance_grocsoftware.copyright_finder.CopyrightFinder.find_all_copyright_msg</td>
<td>(</td>
<td class="paramtype"> </td>
<td class="paramname"><em>self</em>,</td>
</tr>
<tr class="even">
<td class="paramkey"></td>
<td></td>
<td class="paramtype"> </td>
<td class="paramname"><em>input_file</em> </td>
</tr>
<tr class="odd">
<td></td>
<td>)</td>
<td></td>
<td></td>
</tr>
</tbody>
</table>

Scan the current file from the current location to find a copyright
comment block.

Returns  
bool: True if copyright block is found, else false

list of dictionary: Copyright message location data dictionary
{'lineOffset': file offset of the copy right line, 'text': Copyright
text line from the file}

<span id="ae8d21246592c765be6127942a3fbe37f"></span>

## <span class="permalink">[◆ ](#ae8d21246592c765be6127942a3fbe37f)</span>find\_copyright\_msg()

<table class="memname">
<tbody>
<tr class="odd">
<td class="memname">tuple
copyright_maintenance_grocsoftware.copyright_finder.CopyrightFinder.find_copyright_msg</td>
<td>(</td>
<td class="paramtype"> </td>
<td class="paramname"><em>self</em>,</td>
</tr>
<tr class="even">
<td class="paramkey"></td>
<td></td>
<td class="paramtype"> </td>
<td class="paramname"><em>input_file</em> </td>
</tr>
<tr class="odd">
<td></td>
<td>)</td>
<td></td>
<td></td>
</tr>
</tbody>
</table>

Scan the current file from the current location to find a copyright
messge.

Parameters  
<table class="params">
<tbody>
<tr class="odd">
<td class="paramname">input_file</td>
<td>(file object): File object, open for reading</td>
</tr>
</tbody>
</table>

<!-- -->

Returns  
bool: True if copyright block is found, else false

dictionary: Copyright message location data dictionary {'lineOffset':
file offset of the copy right line, 'text': Copyright text line from the
file}

<span id="a73f0f672d5b9b1aa27004a2bb12e1cd7"></span>

## <span class="permalink">[◆ ](#a73f0f672d5b9b1aa27004a2bb12e1cd7)</span>find\_next\_copyright\_msg()

<table class="memname">
<tbody>
<tr class="odd">
<td class="memname">tuple
copyright_maintenance_grocsoftware.copyright_finder.CopyrightFinder.find_next_copyright_msg</td>
<td>(</td>
<td class="paramtype"> </td>
<td class="paramname"><em>self</em>,</td>
</tr>
<tr class="even">
<td class="paramkey"></td>
<td></td>
<td class="paramtype"> </td>
<td class="paramname"><em>input_file</em>,</td>
</tr>
<tr class="odd">
<td class="paramkey"></td>
<td></td>
<td class="paramtype">int </td>
<td class="paramname"><em>start_offset</em>,</td>
</tr>
<tr class="even">
<td class="paramkey"></td>
<td></td>
<td class="paramtype">int  </td>
<td class="paramname"><em>end_offset</em> = <code>None</code> </td>
</tr>
<tr class="odd">
<td></td>
<td>)</td>
<td></td>
<td></td>
</tr>
</tbody>
</table>

Scan the current file from the start\_offset location to find the next
copyright message.

Parameters  
<table class="params">
<tbody>
<tr class="odd">
<td class="paramname">input_file</td>
<td>(file object): File object, open for reading</td>
</tr>
<tr class="even">
<td class="paramname">start_offset</td>
<td>(file offset): File offset to begin the scan at.</td>
</tr>
<tr class="odd">
<td class="paramname">end_offset</td>
<td>(file offset): File offset to end the scan at or None to continue to
end of file</td>
</tr>
</tbody>
</table>

<!-- -->

Returns  
bool: True if copyright block is found, else false

dictionary: Copyright message location data dictionary {'lineOffset':
file offset of the copy right line, 'text': Copyright text line from the
file}

------------------------------------------------------------------------

The documentation for this class was generated from the following file:

-   src/copyright\_maintenance\_grocsoftware/**copyright\_finder.py**

------------------------------------------------------------------------

<span class="small">Generated
by [<img src="doxygen.svg" class="footer" width="104" height="31"
alt="doxygen" />](https://www.doxygen.org/index) 1.9.8</span>
