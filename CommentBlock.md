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
-   **comment\_block**
-   <a
    href="CommentBlock"
    class="el">CommentBlock</a>

[Public Member Functions](#pub-methods) | [Public
Attributes](#pub-attribs) | [Protected Member Functions](#pro-methods) |
[Protected Attributes](#pro-attribs) | [List of all
members](CommentBlock-members)

copyright\_maintenance\_grocsoftware.comment\_block.CommentBlock Class
Reference

Identify the start and end of a comment block.
[More...](CommentBlock#details)

Inheritance diagram for
copyright\_maintenance\_grocsoftware.comment\_block.CommentBlock:

<img
src="CommentBlock__inherit__graph.png"
data-border="0"
usemap="#acopyright__maintenance__grocsoftware_8comment__block_8CommentBlock_inherit__map"
alt="Inheritance graph" />

<span class="legend">\[[legend](graph_legend)\]</span>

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
<tr id="r_aa0ec13b9b779b6a37f2a4b6e29a12649"
class="even memitem:aa0ec13b9b779b6a37f2a4b6e29a12649">
<td class="memItemLeft" style="text-align: right;"
data-valign="top"> </td>
<td class="memItemRight" data-valign="bottom"><a
href="CommentBlock#aa0ec13b9b779b6a37f2a4b6e29a12649"
class="el">__init__</a> (self, input_file, dict
comment_markers=None)</td>
</tr>
<tr class="odd memdesc:aa0ec13b9b779b6a37f2a4b6e29a12649">
<td class="mdescLeft"> </td>
<td class="mdescRight">Constructor.<br />
</td>
</tr>
<tr class="even separator:aa0ec13b9b779b6a37f2a4b6e29a12649">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_a18bf69dd1ed8de0b1224cce62327b2b1"
class="odd memitem:a18bf69dd1ed8de0b1224cce62327b2b1">
<td class="memItemLeft" style="text-align: right;"
data-valign="top">bool </td>
<td class="memItemRight" data-valign="bottom"><a
href="CommentBlock#a18bf69dd1ed8de0b1224cce62327b2b1"
class="el">is_current_line_comment_start</a> (self, str
current_line)</td>
</tr>
<tr class="even memdesc:a18bf69dd1ed8de0b1224cce62327b2b1">
<td class="mdescLeft"> </td>
<td class="mdescRight">Determine if the input current line is the start
of a comment block.<br />
</td>
</tr>
<tr class="odd separator:a18bf69dd1ed8de0b1224cce62327b2b1">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_a9ea821a6a3d20877a7c0e724e5a6d473"
class="even memitem:a9ea821a6a3d20877a7c0e724e5a6d473">
<td class="memItemLeft" style="text-align: right;"
data-valign="top">bool </td>
<td class="memItemRight" data-valign="bottom"><a
href="CommentBlock#a9ea821a6a3d20877a7c0e724e5a6d473"
class="el">is_current_line_comment_end</a> (self, str current_line)</td>
</tr>
<tr class="odd memdesc:a9ea821a6a3d20877a7c0e724e5a6d473">
<td class="mdescLeft"> </td>
<td class="mdescRight">Check if the line is the end of a comment
block.<br />
</td>
</tr>
<tr class="even separator:a9ea821a6a3d20877a7c0e724e5a6d473">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_acb303d68ad3dd6289199e43fe187aa8f"
class="odd memitem:acb303d68ad3dd6289199e43fe187aa8f">
<td class="memItemLeft" style="text-align: right;"
data-valign="top">bool </td>
<td class="memItemRight" data-valign="bottom"><a
href="CommentBlock#acb303d68ad3dd6289199e43fe187aa8f"
class="el">find_next_comment_block</a> (self)</td>
</tr>
<tr class="even memdesc:acb303d68ad3dd6289199e43fe187aa8f">
<td class="mdescLeft"> </td>
<td class="mdescRight">Scan the current file from the current location
to find a copyright comment block.<br />
</td>
</tr>
<tr class="odd separator:acb303d68ad3dd6289199e43fe187aa8f">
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
<tr id="r_a43f8246a2ea7984c6cd7a7a14084be3f"
class="even memitem:a43f8246a2ea7984c6cd7a7a14084be3f">
<td class="memItemLeft" style="text-align: right;"
data-valign="top"><span id="a43f8246a2ea7984c6cd7a7a14084be3f"></span>
 </td>
<td class="memItemRight"
data-valign="bottom"><strong>comment_blk_strt_off</strong></td>
</tr>
<tr class="odd memdesc:a43f8246a2ea7984c6cd7a7a14084be3f">
<td class="mdescLeft"> </td>
<td class="mdescRight">File offset of the copyright comment block start
if found or None if not found.<br />
</td>
</tr>
<tr class="even separator:a43f8246a2ea7984c6cd7a7a14084be3f">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_a94c615989f41df467999c317a5c4a3c4"
class="odd memitem:a94c615989f41df467999c317a5c4a3c4">
<td class="memItemLeft" style="text-align: right;"
data-valign="top"><span id="a94c615989f41df467999c317a5c4a3c4"></span>
 </td>
<td class="memItemRight"
data-valign="bottom"><strong>comment_blk_eol_off</strong></td>
</tr>
<tr class="even memdesc:a94c615989f41df467999c317a5c4a3c4">
<td class="mdescLeft"> </td>
<td class="mdescRight">File offset of the copyright comment block end
end of line if found or None if not found.<br />
</td>
</tr>
<tr class="odd separator:a94c615989f41df467999c317a5c4a3c4">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_a106b17373f7f3d8cdae9b82f3223f693"
class="even memitem:a106b17373f7f3d8cdae9b82f3223f693">
<td class="memItemLeft" style="text-align: right;"
data-valign="top"><span id="a106b17373f7f3d8cdae9b82f3223f693"></span>
 </td>
<td class="memItemRight"
data-valign="bottom"><strong>comment_blk_sol_off</strong></td>
</tr>
<tr class="odd memdesc:a106b17373f7f3d8cdae9b82f3223f693">
<td class="mdescLeft"> </td>
<td class="mdescRight">File offset of the copyright comment block end
start of line if found or None if not found.<br />
</td>
</tr>
<tr class="even separator:a106b17373f7f3d8cdae9b82f3223f693">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_a05fe149015fdb9e7c86dcfcd593d2262"
class="odd memitem:a05fe149015fdb9e7c86dcfcd593d2262">
<td class="memItemLeft" style="text-align: right;"
data-valign="top"><span id="a05fe149015fdb9e7c86dcfcd593d2262"></span>
 </td>
<td class="memItemRight"
data-valign="bottom"><strong>comment_data</strong></td>
</tr>
<tr class="even memdesc:a05fe149015fdb9e7c86dcfcd593d2262">
<td class="mdescLeft"> </td>
<td class="mdescRight">Comment block markers typical for the file
type.<br />
</td>
</tr>
<tr class="odd separator:a05fe149015fdb9e7c86dcfcd593d2262">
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
<tr id="r_aeb8a215eb794f263252564bb6622a05f"
class="even memitem:aeb8a215eb794f263252564bb6622a05f">
<td class="memItemLeft" style="text-align: right;"
data-valign="top">bool </td>
<td class="memItemRight" data-valign="bottom"><a
href="CommentBlock#aeb8a215eb794f263252564bb6622a05f"
class="el">_is_previous_line_comment_start</a> (self, str previous_line,
str current_line)</td>
</tr>
<tr class="odd memdesc:aeb8a215eb794f263252564bb6622a05f">
<td class="mdescLeft"> </td>
<td class="mdescRight">Check if the previous line is the start of a
comment block.<br />
</td>
</tr>
<tr class="even separator:aeb8a215eb794f263252564bb6622a05f">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_ad113ae023cf7462288dcada616b988cc"
class="odd memitem:ad113ae023cf7462288dcada616b988cc">
<td class="memItemLeft" style="text-align: right;"
data-valign="top">bool </td>
<td class="memItemRight" data-valign="bottom"><a
href="CommentBlock#ad113ae023cf7462288dcada616b988cc"
class="el">_is_previous_line_comment_end</a> (self, str previous_line,
str current_line)</td>
</tr>
<tr class="even memdesc:ad113ae023cf7462288dcada616b988cc">
<td class="mdescLeft"> </td>
<td class="mdescRight">Check if the previous line is the end of a
comment block.<br />
</td>
</tr>
<tr class="odd separator:ad113ae023cf7462288dcada616b988cc">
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
<tr id="r_a985aec8e0ec5bb740acaae25a17e6750"
class="even memitem:a985aec8e0ec5bb740acaae25a17e6750">
<td class="memItemLeft" style="text-align: right;"
data-valign="top"><span id="a985aec8e0ec5bb740acaae25a17e6750"></span>
 </td>
<td class="memItemRight"
data-valign="bottom"><strong>_input_file</strong></td>
</tr>
<tr class="odd memdesc:a985aec8e0ec5bb740acaae25a17e6750">
<td class="mdescLeft"> </td>
<td class="mdescRight">File to parse and look for the copyright
message.<br />
</td>
</tr>
<tr class="even separator:a985aec8e0ec5bb740acaae25a17e6750">
<td colspan="2" class="memSeparator"> </td>
</tr>
</tbody>
</table>

<span id="details"></span>

## Detailed Description

Identify the start and end of a comment block.

## Constructor & Destructor Documentation

<span id="aa0ec13b9b779b6a37f2a4b6e29a12649"></span>

## <span class="permalink">[◆ ](#aa0ec13b9b779b6a37f2a4b6e29a12649)</span>\_\_init\_\_()

<table class="memname">
<tbody>
<tr class="odd">
<td
class="memname">copyright_maintenance_grocsoftware.comment_block.CommentBlock.__init__</td>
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
<td class="paramtype">dict  </td>
<td class="paramname"><em>comment_markers</em> = <code>None</code> </td>
</tr>
<tr class="even">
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
<td class="paramname">input_file</td>
<td>(file): Open file object to read and identify the copyright block
in.</td>
</tr>
<tr class="even">
<td class="paramname">comment_markers</td>
<td>(CommentBlockDelim element): Comment deliminter markers for the
input file type.</td>
</tr>
</tbody>
</table>

Reimplemented in <a
href="CopyrightCommentBlock#a3ca86a2eaa85293a79945de9eabb520e"
class="el">copyright_maintenance_grocsoftware.update_copyright.CopyrightCommentBlock</a>.

## Member Function Documentation

<span id="ad113ae023cf7462288dcada616b988cc"></span>

## <span class="permalink">[◆ ](#ad113ae023cf7462288dcada616b988cc)</span>\_is\_previous\_line\_comment\_end()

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
<td class="memname">bool
copyright_maintenance_grocsoftware.comment_block.CommentBlock._is_previous_line_comment_end</td>
<td>(</td>
<td class="paramtype"> </td>
<td class="paramname"><em>self</em>,</td>
</tr>
<tr class="even">
<td class="paramkey"></td>
<td></td>
<td class="paramtype">str </td>
<td class="paramname"><em>previous_line</em>,</td>
</tr>
<tr class="odd">
<td class="paramkey"></td>
<td></td>
<td class="paramtype">str </td>
<td class="paramname"><em>current_line</em> </td>
</tr>
<tr class="even">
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

Check if the previous line is the end of a comment block.

Parameters  
<table class="params">
<tbody>
<tr class="odd">
<td class="paramname">previous_line</td>
<td>(string): previous line previous line of the test file</td>
</tr>
<tr class="even">
<td class="paramname">current_line</td>
<td>(string): current line current line of the test file</td>
</tr>
</tbody>
</table>

<!-- -->

Returns  
bool: True if the previous line is the end of a comment block, else
False

<span id="aeb8a215eb794f263252564bb6622a05f"></span>

## <span class="permalink">[◆ ](#aeb8a215eb794f263252564bb6622a05f)</span>\_is\_previous\_line\_comment\_start()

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
<td class="memname">bool
copyright_maintenance_grocsoftware.comment_block.CommentBlock._is_previous_line_comment_start</td>
<td>(</td>
<td class="paramtype"> </td>
<td class="paramname"><em>self</em>,</td>
</tr>
<tr class="even">
<td class="paramkey"></td>
<td></td>
<td class="paramtype">str </td>
<td class="paramname"><em>previous_line</em>,</td>
</tr>
<tr class="odd">
<td class="paramkey"></td>
<td></td>
<td class="paramtype">str </td>
<td class="paramname"><em>current_line</em> </td>
</tr>
<tr class="even">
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

Check if the previous line is the start of a comment block.

Parameters  
<table class="params">
<tbody>
<tr class="odd">
<td class="paramname">previous_line</td>
<td>(string): previous line previous line of the test file</td>
</tr>
<tr class="even">
<td class="paramname">current_line</td>
<td>(string): current line current line of the test file</td>
</tr>
</tbody>
</table>

<!-- -->

Returns  
bool: True if the previous line is the start of a comment block, else
False

<span id="acb303d68ad3dd6289199e43fe187aa8f"></span>

## <span class="permalink">[◆ ](#acb303d68ad3dd6289199e43fe187aa8f)</span>find\_next\_comment\_block()

<table class="memname">
<tbody>
<tr class="odd">
<td class="memname">bool
copyright_maintenance_grocsoftware.comment_block.CommentBlock.find_next_comment_block</td>
<td>(</td>
<td class="paramtype"> </td>
<td class="paramname"><em>self</em></td>
<td>)</td>
<td></td>
</tr>
</tbody>
</table>

Scan the current file from the current location to find a copyright
comment block.

Returns  
bool: True if comment block found, else False if end of file found
before next comment block

<span id="a9ea821a6a3d20877a7c0e724e5a6d473"></span>

## <span class="permalink">[◆ ](#a9ea821a6a3d20877a7c0e724e5a6d473)</span>is\_current\_line\_comment\_end()

<table class="memname">
<tbody>
<tr class="odd">
<td class="memname">bool
copyright_maintenance_grocsoftware.comment_block.CommentBlock.is_current_line_comment_end</td>
<td>(</td>
<td class="paramtype"> </td>
<td class="paramname"><em>self</em>,</td>
</tr>
<tr class="even">
<td class="paramkey"></td>
<td></td>
<td class="paramtype">str </td>
<td class="paramname"><em>current_line</em> </td>
</tr>
<tr class="odd">
<td></td>
<td>)</td>
<td></td>
<td></td>
</tr>
</tbody>
</table>

Check if the line is the end of a comment block.

Parameters  
<table class="params">
<tbody>
<tr class="odd">
<td class="paramname">current_line</td>
<td>(string): current line current line of the test file</td>
</tr>
</tbody>
</table>

<!-- -->

Returns  
bool: True if the current line is the end of a comment block, else False

<span id="a18bf69dd1ed8de0b1224cce62327b2b1"></span>

## <span class="permalink">[◆ ](#a18bf69dd1ed8de0b1224cce62327b2b1)</span>is\_current\_line\_comment\_start()

<table class="memname">
<tbody>
<tr class="odd">
<td class="memname">bool
copyright_maintenance_grocsoftware.comment_block.CommentBlock.is_current_line_comment_start</td>
<td>(</td>
<td class="paramtype"> </td>
<td class="paramname"><em>self</em>,</td>
</tr>
<tr class="even">
<td class="paramkey"></td>
<td></td>
<td class="paramtype">str </td>
<td class="paramname"><em>current_line</em> </td>
</tr>
<tr class="odd">
<td></td>
<td>)</td>
<td></td>
<td></td>
</tr>
</tbody>
</table>

Determine if the input current line is the start of a comment block.

Parameters  
<table class="params">
<tbody>
<tr class="odd">
<td class="paramname">current_line</td>
<td>(string): current line current line of the test file</td>
</tr>
</tbody>
</table>

<!-- -->

Returns  
bool: True if this line is the start of a comment block, else False

------------------------------------------------------------------------

The documentation for this class was generated from the following file:

-   src/copyright\_maintenance\_grocsoftware/**comment\_block.py**

------------------------------------------------------------------------

<span class="small">Generated
by [<img src="doxygen.svg" class="footer" width="104" height="31"
alt="doxygen" />](https://www.doxygen.org/index) 1.9.8</span>
