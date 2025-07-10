---
generator: Doxygen 1.9.8
lang: en-US
title: "copyright_maintenance:
  copyright_maintenance_grocsoftware.update_copyright.CopyrightCommentBlock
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
- **update_copyright**
- <a
  href="classcopyright__maintenance__grocsoftware_1_1update__copyright_1_1CopyrightCommentBlock.html"
  class="el">CopyrightCommentBlock</a>

</div>

</div>

<div class="header">

<div class="summary">

[Public Member Functions](#pub-methods) \| [Public
Attributes](#pub-attribs) \| [Protected Member Functions](#pro-methods)
\| [Protected Attributes](#pro-attribs) \| [List of all
members](classcopyright__maintenance__grocsoftware_1_1update__copyright_1_1CopyrightCommentBlock-members.html)

</div>

<div class="headertitle">

<div class="title">

copyright_maintenance_grocsoftware.update_copyright.CopyrightCommentBlock
Class Reference

</div>

</div>

</div>

<div class="contents">

Identify the start and end of a comment blocks and determine if the
copyright message is in the block(s)
[More...](classcopyright__maintenance__grocsoftware_1_1update__copyright_1_1CopyrightCommentBlock.html#details)

<div class="dynheader">

Inheritance diagram for
copyright_maintenance_grocsoftware.update_copyright.CopyrightCommentBlock:

</div>

<div class="dyncontent">

<div class="center">

<img
src="classcopyright__maintenance__grocsoftware_1_1update__copyright_1_1CopyrightCommentBlock__inherit__graph.png"
data-border="0"
usemap="#acopyright__maintenance__grocsoftware_8update__copyright_8CopyrightCommentBlock_inherit__map"
alt="Inheritance graph" />

</div>

<span class="legend">\[[legend](graph_legend.html)\]</span>

</div>

<div class="dynheader">

Collaboration diagram for
copyright_maintenance_grocsoftware.update_copyright.CopyrightCommentBlock:

</div>

<div class="dyncontent">

<div class="center">

<img
src="classcopyright__maintenance__grocsoftware_1_1update__copyright_1_1CopyrightCommentBlock__coll__graph.png"
data-border="0"
usemap="#acopyright__maintenance__grocsoftware_8update__copyright_8CopyrightCommentBlock_coll__map"
alt="Collaboration graph" />

</div>

<span class="legend">\[[legend](graph_legend.html)\]</span>

</div>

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
<tr id="r_a3ca86a2eaa85293a79945de9eabb520e"
class="even memitem:a3ca86a2eaa85293a79945de9eabb520e">
<td class="memItemLeft" style="text-align: right;"
data-valign="top"> </td>
<td class="memItemRight" data-valign="bottom"><a
href="classcopyright__maintenance__grocsoftware_1_1update__copyright_1_1CopyrightCommentBlock.html#a3ca86a2eaa85293a79945de9eabb520e"
class="el">__init__</a> (self, <a
href="classcopyright__maintenance__grocsoftware_1_1update__copyright_1_1CopyrightCommentBlock.html#a77cdcb87ba0ffaa41ca257376ce0d0b4"
class="el">input_file</a>, dict comment_markers=None,
copyright_parser=None)</td>
</tr>
<tr class="odd memdesc:a3ca86a2eaa85293a79945de9eabb520e">
<td class="mdescLeft"> </td>
<td class="mdescRight">Constructor.<br />
</td>
</tr>
<tr class="even separator:a3ca86a2eaa85293a79945de9eabb520e">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_abd55a00700212f16024e77b6eb3adb32"
class="odd memitem:abd55a00700212f16024e77b6eb3adb32">
<td class="memItemLeft" style="text-align: right;"
data-valign="top">list </td>
<td class="memItemRight" data-valign="bottom"><a
href="classcopyright__maintenance__grocsoftware_1_1update__copyright_1_1CopyrightCommentBlock.html#abd55a00700212f16024e77b6eb3adb32"
class="el">find_copyright_blocks</a> (self)</td>
</tr>
<tr class="even memdesc:abd55a00700212f16024e77b6eb3adb32">
<td class="mdescLeft"> </td>
<td class="mdescRight">Scan the file for the comment block.<br />
</td>
</tr>
<tr class="odd separator:abd55a00700212f16024e77b6eb3adb32">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr
class="even inherit_header pub_methods_classcopyright__maintenance__grocsoftware_1_1comment__block_1_1CommentBlock">
<td colspan="2"
onclick="javascript:toggleInherit(&#39;pub_methods_classcopyright__maintenance__grocsoftware_1_1comment__block_1_1CommentBlock&#39;)"><img
src="closed.png" alt="-" /> Public Member Functions inherited from <a
href="classcopyright__maintenance__grocsoftware_1_1comment__block_1_1CommentBlock.html"
class="el">copyright_maintenance_grocsoftware.comment_block.CommentBlock</a></td>
</tr>
<tr id="r_a18bf69dd1ed8de0b1224cce62327b2b1"
class="odd memitem:a18bf69dd1ed8de0b1224cce62327b2b1 inherit pub_methods_classcopyright__maintenance__grocsoftware_1_1comment__block_1_1CommentBlock">
<td class="memItemLeft" style="text-align: right;"
data-valign="top">bool </td>
<td class="memItemRight" data-valign="bottom"><a
href="classcopyright__maintenance__grocsoftware_1_1comment__block_1_1CommentBlock.html#a18bf69dd1ed8de0b1224cce62327b2b1"
class="el">is_current_line_comment_start</a> (self, str
current_line)</td>
</tr>
<tr
class="even memdesc:a18bf69dd1ed8de0b1224cce62327b2b1 inherit pub_methods_classcopyright__maintenance__grocsoftware_1_1comment__block_1_1CommentBlock">
<td class="mdescLeft"> </td>
<td class="mdescRight">Determine if the input current line is the start
of a comment block.<br />
</td>
</tr>
<tr
class="odd separator:a18bf69dd1ed8de0b1224cce62327b2b1 inherit pub_methods_classcopyright__maintenance__grocsoftware_1_1comment__block_1_1CommentBlock">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_a9ea821a6a3d20877a7c0e724e5a6d473"
class="even memitem:a9ea821a6a3d20877a7c0e724e5a6d473 inherit pub_methods_classcopyright__maintenance__grocsoftware_1_1comment__block_1_1CommentBlock">
<td class="memItemLeft" style="text-align: right;"
data-valign="top">bool </td>
<td class="memItemRight" data-valign="bottom"><a
href="classcopyright__maintenance__grocsoftware_1_1comment__block_1_1CommentBlock.html#a9ea821a6a3d20877a7c0e724e5a6d473"
class="el">is_current_line_comment_end</a> (self, str current_line)</td>
</tr>
<tr
class="odd memdesc:a9ea821a6a3d20877a7c0e724e5a6d473 inherit pub_methods_classcopyright__maintenance__grocsoftware_1_1comment__block_1_1CommentBlock">
<td class="mdescLeft"> </td>
<td class="mdescRight">Check if the line is the end of a comment
block.<br />
</td>
</tr>
<tr
class="even separator:a9ea821a6a3d20877a7c0e724e5a6d473 inherit pub_methods_classcopyright__maintenance__grocsoftware_1_1comment__block_1_1CommentBlock">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_acb303d68ad3dd6289199e43fe187aa8f"
class="odd memitem:acb303d68ad3dd6289199e43fe187aa8f inherit pub_methods_classcopyright__maintenance__grocsoftware_1_1comment__block_1_1CommentBlock">
<td class="memItemLeft" style="text-align: right;"
data-valign="top">bool </td>
<td class="memItemRight" data-valign="bottom"><a
href="classcopyright__maintenance__grocsoftware_1_1comment__block_1_1CommentBlock.html#acb303d68ad3dd6289199e43fe187aa8f"
class="el">find_next_comment_block</a> (self)</td>
</tr>
<tr
class="even memdesc:acb303d68ad3dd6289199e43fe187aa8f inherit pub_methods_classcopyright__maintenance__grocsoftware_1_1comment__block_1_1CommentBlock">
<td class="mdescLeft"> </td>
<td class="mdescRight">Scan the current file from the current location
to find a copyright comment block.<br />
</td>
</tr>
<tr
class="odd separator:acb303d68ad3dd6289199e43fe187aa8f inherit pub_methods_classcopyright__maintenance__grocsoftware_1_1comment__block_1_1CommentBlock">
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
<tr id="r_a77cdcb87ba0ffaa41ca257376ce0d0b4"
class="even memitem:a77cdcb87ba0ffaa41ca257376ce0d0b4">
<td class="memItemLeft" style="text-align: right;"
data-valign="top"><span id="a77cdcb87ba0ffaa41ca257376ce0d0b4"></span>
 </td>
<td class="memItemRight"
data-valign="bottom"><strong>input_file</strong></td>
</tr>
<tr class="odd memdesc:a77cdcb87ba0ffaa41ca257376ce0d0b4">
<td class="mdescLeft"> </td>
<td class="mdescRight">File to parse and look for the copyright
message.<br />
</td>
</tr>
<tr class="even separator:a77cdcb87ba0ffaa41ca257376ce0d0b4">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_a06cb6a4e0f5527541379095211b785bf"
class="odd memitem:a06cb6a4e0f5527541379095211b785bf">
<td class="memItemLeft" style="text-align: right;"
data-valign="top"><span id="a06cb6a4e0f5527541379095211b785bf"></span>
 </td>
<td class="memItemRight"
data-valign="bottom"><strong>comment_blk_eol_off</strong></td>
</tr>
<tr class="even separator:a06cb6a4e0f5527541379095211b785bf">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_a33ef579bfb8528b3473969685b046727"
class="odd memitem:a33ef579bfb8528b3473969685b046727">
<td class="memItemLeft" style="text-align: right;"
data-valign="top"><span id="a33ef579bfb8528b3473969685b046727"></span>
 </td>
<td class="memItemRight"
data-valign="bottom"><strong>comment_blk_sol_off</strong></td>
</tr>
<tr class="even separator:a33ef579bfb8528b3473969685b046727">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr
class="odd inherit_header pub_attribs_classcopyright__maintenance__grocsoftware_1_1comment__block_1_1CommentBlock">
<td colspan="2"
onclick="javascript:toggleInherit(&#39;pub_attribs_classcopyright__maintenance__grocsoftware_1_1comment__block_1_1CommentBlock&#39;)"><img
src="closed.png" alt="-" /> Public Attributes inherited from <a
href="classcopyright__maintenance__grocsoftware_1_1comment__block_1_1CommentBlock.html"
class="el">copyright_maintenance_grocsoftware.comment_block.CommentBlock</a></td>
</tr>
<tr id="r_a43f8246a2ea7984c6cd7a7a14084be3f"
class="even memitem:a43f8246a2ea7984c6cd7a7a14084be3f inherit pub_attribs_classcopyright__maintenance__grocsoftware_1_1comment__block_1_1CommentBlock">
<td class="memItemLeft" style="text-align: right;"
data-valign="top"> </td>
<td class="memItemRight"
data-valign="bottom"><strong>comment_blk_strt_off</strong></td>
</tr>
<tr
class="odd memdesc:a43f8246a2ea7984c6cd7a7a14084be3f inherit pub_attribs_classcopyright__maintenance__grocsoftware_1_1comment__block_1_1CommentBlock">
<td class="mdescLeft"> </td>
<td class="mdescRight">File offset of the copyright comment block start
if found or None if not found.<br />
</td>
</tr>
<tr
class="even separator:a43f8246a2ea7984c6cd7a7a14084be3f inherit pub_attribs_classcopyright__maintenance__grocsoftware_1_1comment__block_1_1CommentBlock">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_a94c615989f41df467999c317a5c4a3c4"
class="odd memitem:a94c615989f41df467999c317a5c4a3c4 inherit pub_attribs_classcopyright__maintenance__grocsoftware_1_1comment__block_1_1CommentBlock">
<td class="memItemLeft" style="text-align: right;"
data-valign="top"> </td>
<td class="memItemRight"
data-valign="bottom"><strong>comment_blk_eol_off</strong></td>
</tr>
<tr
class="even memdesc:a94c615989f41df467999c317a5c4a3c4 inherit pub_attribs_classcopyright__maintenance__grocsoftware_1_1comment__block_1_1CommentBlock">
<td class="mdescLeft"> </td>
<td class="mdescRight">File offset of the copyright comment block end
end of line if found or None if not found.<br />
</td>
</tr>
<tr
class="odd separator:a94c615989f41df467999c317a5c4a3c4 inherit pub_attribs_classcopyright__maintenance__grocsoftware_1_1comment__block_1_1CommentBlock">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_a106b17373f7f3d8cdae9b82f3223f693"
class="even memitem:a106b17373f7f3d8cdae9b82f3223f693 inherit pub_attribs_classcopyright__maintenance__grocsoftware_1_1comment__block_1_1CommentBlock">
<td class="memItemLeft" style="text-align: right;"
data-valign="top"> </td>
<td class="memItemRight"
data-valign="bottom"><strong>comment_blk_sol_off</strong></td>
</tr>
<tr
class="odd memdesc:a106b17373f7f3d8cdae9b82f3223f693 inherit pub_attribs_classcopyright__maintenance__grocsoftware_1_1comment__block_1_1CommentBlock">
<td class="mdescLeft"> </td>
<td class="mdescRight">File offset of the copyright comment block end
start of line if found or None if not found.<br />
</td>
</tr>
<tr
class="even separator:a106b17373f7f3d8cdae9b82f3223f693 inherit pub_attribs_classcopyright__maintenance__grocsoftware_1_1comment__block_1_1CommentBlock">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_a05fe149015fdb9e7c86dcfcd593d2262"
class="odd memitem:a05fe149015fdb9e7c86dcfcd593d2262 inherit pub_attribs_classcopyright__maintenance__grocsoftware_1_1comment__block_1_1CommentBlock">
<td class="memItemLeft" style="text-align: right;"
data-valign="top"> </td>
<td class="memItemRight"
data-valign="bottom"><strong>comment_data</strong></td>
</tr>
<tr
class="even memdesc:a05fe149015fdb9e7c86dcfcd593d2262 inherit pub_attribs_classcopyright__maintenance__grocsoftware_1_1comment__block_1_1CommentBlock">
<td class="mdescLeft"> </td>
<td class="mdescRight">Comment block markers typical for the file
type.<br />
</td>
</tr>
<tr
class="odd separator:a05fe149015fdb9e7c86dcfcd593d2262 inherit pub_attribs_classcopyright__maintenance__grocsoftware_1_1comment__block_1_1CommentBlock">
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
<tr id="r_ace1a463e64100e733101c67fe489ffc3"
class="even memitem:ace1a463e64100e733101c67fe489ffc3">
<td class="memItemLeft" style="text-align: right;"
data-valign="top">tuple </td>
<td class="memItemRight" data-valign="bottom"><a
href="classcopyright__maintenance__grocsoftware_1_1update__copyright_1_1CopyrightCommentBlock.html#ace1a463e64100e733101c67fe489ffc3"
class="el">_is_copyright_comment_block</a> (self, int <a
href="classcopyright__maintenance__grocsoftware_1_1comment__block_1_1CommentBlock.html#a43f8246a2ea7984c6cd7a7a14084be3f"
class="el">comment_blk_strt_off</a>, int comment_blk_end_off)</td>
</tr>
<tr class="odd memdesc:ace1a463e64100e733101c67fe489ffc3">
<td class="mdescLeft"> </td>
<td class="mdescRight">Check if the copyright message is within the
current comment block.<br />
</td>
</tr>
<tr class="even separator:ace1a463e64100e733101c67fe489ffc3">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_a3d58cd3236a6833c48983343f855ab00"
class="odd memitem:a3d58cd3236a6833c48983343f855ab00">
<td class="memItemLeft" style="text-align: right;"
data-valign="top">dict </td>
<td class="memItemRight" data-valign="bottom"><a
href="classcopyright__maintenance__grocsoftware_1_1update__copyright_1_1CopyrightCommentBlock.html#a3d58cd3236a6833c48983343f855ab00"
class="el">_is_find_next_copyright_block</a> (self)</td>
</tr>
<tr class="even memdesc:a3d58cd3236a6833c48983343f855ab00">
<td class="mdescLeft"> </td>
<td class="mdescRight">Scan the current file from the current location
to find a copyright comment block.<br />
</td>
</tr>
<tr class="odd separator:a3d58cd3236a6833c48983343f855ab00">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr
class="even inherit_header pro_methods_classcopyright__maintenance__grocsoftware_1_1comment__block_1_1CommentBlock">
<td colspan="2"
onclick="javascript:toggleInherit(&#39;pro_methods_classcopyright__maintenance__grocsoftware_1_1comment__block_1_1CommentBlock&#39;)"><img
src="closed.png" alt="-" /> Protected Member Functions inherited from <a
href="classcopyright__maintenance__grocsoftware_1_1comment__block_1_1CommentBlock.html"
class="el">copyright_maintenance_grocsoftware.comment_block.CommentBlock</a></td>
</tr>
<tr id="r_aeb8a215eb794f263252564bb6622a05f"
class="odd memitem:aeb8a215eb794f263252564bb6622a05f inherit pro_methods_classcopyright__maintenance__grocsoftware_1_1comment__block_1_1CommentBlock">
<td class="memItemLeft" style="text-align: right;"
data-valign="top">bool </td>
<td class="memItemRight" data-valign="bottom"><a
href="classcopyright__maintenance__grocsoftware_1_1comment__block_1_1CommentBlock.html#aeb8a215eb794f263252564bb6622a05f"
class="el">_is_previous_line_comment_start</a> (self, str previous_line,
str current_line)</td>
</tr>
<tr
class="even memdesc:aeb8a215eb794f263252564bb6622a05f inherit pro_methods_classcopyright__maintenance__grocsoftware_1_1comment__block_1_1CommentBlock">
<td class="mdescLeft"> </td>
<td class="mdescRight">Check if the previous line is the start of a
comment block.<br />
</td>
</tr>
<tr
class="odd separator:aeb8a215eb794f263252564bb6622a05f inherit pro_methods_classcopyright__maintenance__grocsoftware_1_1comment__block_1_1CommentBlock">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_ad113ae023cf7462288dcada616b988cc"
class="even memitem:ad113ae023cf7462288dcada616b988cc inherit pro_methods_classcopyright__maintenance__grocsoftware_1_1comment__block_1_1CommentBlock">
<td class="memItemLeft" style="text-align: right;"
data-valign="top">bool </td>
<td class="memItemRight" data-valign="bottom"><a
href="classcopyright__maintenance__grocsoftware_1_1comment__block_1_1CommentBlock.html#ad113ae023cf7462288dcada616b988cc"
class="el">_is_previous_line_comment_end</a> (self, str previous_line,
str current_line)</td>
</tr>
<tr
class="odd memdesc:ad113ae023cf7462288dcada616b988cc inherit pro_methods_classcopyright__maintenance__grocsoftware_1_1comment__block_1_1CommentBlock">
<td class="mdescLeft"> </td>
<td class="mdescRight">Check if the previous line is the end of a
comment block.<br />
</td>
</tr>
<tr
class="even separator:ad113ae023cf7462288dcada616b988cc inherit pro_methods_classcopyright__maintenance__grocsoftware_1_1comment__block_1_1CommentBlock">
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
<tr id="r_a10804e4b1bad60dda7d294261c62e561"
class="even memitem:a10804e4b1bad60dda7d294261c62e561">
<td class="memItemLeft" style="text-align: right;"
data-valign="top"><span id="a10804e4b1bad60dda7d294261c62e561"></span>
 </td>
<td class="memItemRight"
data-valign="bottom"><strong>_copyright_parser</strong></td>
</tr>
<tr class="odd memdesc:a10804e4b1bad60dda7d294261c62e561">
<td class="mdescLeft"> </td>
<td class="mdescRight">Copyright parser object to use for
generation.<br />
</td>
</tr>
<tr class="even separator:a10804e4b1bad60dda7d294261c62e561">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_a921536294ba09498e10ae624aa00b242"
class="odd memitem:a921536294ba09498e10ae624aa00b242">
<td class="memItemLeft" style="text-align: right;"
data-valign="top"><span id="a921536294ba09498e10ae624aa00b242"></span>
 </td>
<td class="memItemRight"
data-valign="bottom"><strong>_copyright_block_data</strong></td>
</tr>
<tr class="even memdesc:a921536294ba09498e10ae624aa00b242">
<td class="mdescLeft"> </td>
<td class="mdescRight">List of copyright comment block dictionary
entries found.<br />
</td>
</tr>
<tr class="odd separator:a921536294ba09498e10ae624aa00b242">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr
class="even inherit_header pro_attribs_classcopyright__maintenance__grocsoftware_1_1comment__block_1_1CommentBlock">
<td colspan="2"
onclick="javascript:toggleInherit(&#39;pro_attribs_classcopyright__maintenance__grocsoftware_1_1comment__block_1_1CommentBlock&#39;)"><img
src="closed.png" alt="-" /> Protected Attributes inherited from <a
href="classcopyright__maintenance__grocsoftware_1_1comment__block_1_1CommentBlock.html"
class="el">copyright_maintenance_grocsoftware.comment_block.CommentBlock</a></td>
</tr>
<tr id="r_a985aec8e0ec5bb740acaae25a17e6750"
class="odd memitem:a985aec8e0ec5bb740acaae25a17e6750 inherit pro_attribs_classcopyright__maintenance__grocsoftware_1_1comment__block_1_1CommentBlock">
<td class="memItemLeft" style="text-align: right;"
data-valign="top"> </td>
<td class="memItemRight"
data-valign="bottom"><strong>_input_file</strong></td>
</tr>
<tr
class="even memdesc:a985aec8e0ec5bb740acaae25a17e6750 inherit pro_attribs_classcopyright__maintenance__grocsoftware_1_1comment__block_1_1CommentBlock">
<td class="mdescLeft"> </td>
<td class="mdescRight">File to parse and look for the copyright
message.<br />
</td>
</tr>
<tr
class="odd separator:a985aec8e0ec5bb740acaae25a17e6750 inherit pro_attribs_classcopyright__maintenance__grocsoftware_1_1comment__block_1_1CommentBlock">
<td colspan="2" class="memSeparator"> </td>
</tr>
</tbody>
</table>

<span id="details"></span>

## Detailed Description

<div class="textblock">

Identify the start and end of a comment blocks and determine if the
copyright message is in the block(s)

</div>

## Constructor & Destructor Documentation

<span id="a3ca86a2eaa85293a79945de9eabb520e"></span>

## <span class="permalink">[◆ ](#a3ca86a2eaa85293a79945de9eabb520e)</span>\_\_init\_\_()

<div class="memitem">

<div class="memproto">

|                                                                                        |     |        |                              |
|----------------------------------------------------------------------------------------|-----|--------|------------------------------|
| copyright_maintenance_grocsoftware.update_copyright.CopyrightCommentBlock.\_\_init\_\_ | (   |        | *self*,                      |
|                                                                                        |     |        | *input_file*,                |
|                                                                                        |     | dict   | *comment_markers* = `None`,  |
|                                                                                        |     |        | *copyright_parser* = `None`  |
|                                                                                        | )   |        |                              |

</div>

<div class="memdoc">

Constructor.

Parameters  
|                                   |                                                                            |
|-----------------------------------|----------------------------------------------------------------------------|
| self(CopyrightCommentBlock)       | \- Object reference                                                        |
| input_file(file)                  | \- Open file object to read and identify the copyright block in.           |
| comment_markers(CommentBlockDelim | element) - Comment deliminter markers for the input file type.             |
| copyright_parser(CopyrightParse   | object) - Copyright parser object or None if default parser is to be used. |

<!-- -->

Returns  
pass

Reimplemented from <a
href="classcopyright__maintenance__grocsoftware_1_1comment__block_1_1CommentBlock.html#aa0ec13b9b779b6a37f2a4b6e29a12649"
class="el">copyright_maintenance_grocsoftware.comment_block.CommentBlock</a>.

</div>

</div>

## Member Function Documentation

<span id="ace1a463e64100e733101c67fe489ffc3"></span>

## <span class="permalink">[◆ ](#ace1a463e64100e733101c67fe489ffc3)</span>\_is_copyright_comment_block()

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
<td class="memname">tuple
copyright_maintenance_grocsoftware.update_copyright.CopyrightCommentBlock._is_copyright_comment_block</td>
<td>(</td>
<td class="paramtype"> </td>
<td class="paramname"><em>self</em>,</td>
</tr>
<tr class="even">
<td class="paramkey"></td>
<td></td>
<td class="paramtype">int </td>
<td class="paramname"><em>comment_blk_strt_off</em>,</td>
</tr>
<tr class="odd">
<td class="paramkey"></td>
<td></td>
<td class="paramtype">int </td>
<td class="paramname"><em>comment_blk_end_off</em> </td>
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

</div>

<div class="memdoc">

Check if the copyright message is within the current comment block.

Parameters  
|                      |                                                      |
|----------------------|------------------------------------------------------|
| comment_blk_strt_off | (fileoffset): File offset of the comment block start |
| comment_blk_end_off  | (fileoffset): File offset of the comment block start |

<!-- -->

Returns  
bool: True if copyright message is found, else false

dictionary: {'lineOffset': Starting file offset of the copyright message
line, 'text': Current copyright text line}

</div>

</div>

<span id="a3d58cd3236a6833c48983343f855ab00"></span>

## <span class="permalink">[◆ ](#a3d58cd3236a6833c48983343f855ab00)</span>\_is_find_next_copyright_block()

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
<td class="memname">dict
copyright_maintenance_grocsoftware.update_copyright.CopyrightCommentBlock._is_find_next_copyright_block</td>
<td>(</td>
<td class="paramtype"> </td>
<td class="paramname"><em>self</em></td>
<td>)</td>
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

Scan the current file from the current location to find a copyright
comment block.

Returns  
bool: True if copyright block is found, else false

dictionary: Copyright comment block location data dictionary
{'blkStart': copyright comment block starting file offset, 'blkEndEOL':
copyright comment block ending file offset, 'blkEndSOL': copyright
comment block ending line start file offset, 'copyrightMsgs': list of
copyright data dictionaries \[{'lineOffset': Starting file offset of the
copyright message line, 'text': Current copyright text line}\] }

</div>

</div>

<span id="abd55a00700212f16024e77b6eb3adb32"></span>

## <span class="permalink">[◆ ](#abd55a00700212f16024e77b6eb3adb32)</span>find_copyright_blocks()

<div class="memitem">

<div class="memproto">

|                                                                                                      |     |     |        |     |     |
|------------------------------------------------------------------------------------------------------|-----|-----|--------|-----|-----|
| list copyright_maintenance_grocsoftware.update_copyright.CopyrightCommentBlock.find_copyright_blocks | (   |     | *self* | )   |     |

</div>

<div class="memdoc">

Scan the file for the comment block.

Returns  
(list): List of copyright block comment block location dictionaries
\[{'blkStart': copyright comment block starting file offset,
'blkEndEOL': copyright comment block ending file offset, 'blkEndSOL':
copyright comment block ending line start file offset, 'copyrightMsgs':
list of copyright data dictionaries \[{'lineOffset': Starting file
offset of the copyright message line, 'text': Current copyright text
line}\] }\]

</div>

</div>

------------------------------------------------------------------------

The documentation for this class was generated from the following file:

- src/copyright_maintenance_grocsoftware/**update_copyright.py**

</div>

------------------------------------------------------------------------

<span class="small">Generated
by [<img src="doxygen.svg" class="footer" width="104" height="31"
alt="doxygen" />](https://www.doxygen.org/index.html) 1.9.8</span>
