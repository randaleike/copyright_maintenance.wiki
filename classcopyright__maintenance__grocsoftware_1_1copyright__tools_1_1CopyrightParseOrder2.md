---
generator: Doxygen 1.9.8
lang: en-US
title: "copyright_maintenance:
  copyright_maintenance_grocsoftware.copyright_tools.CopyrightParseOrder2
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
  href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParseOrder2.html"
  class="el">CopyrightParseOrder2</a>

</div>

</div>

<div class="header">

<div class="summary">

[Public Member Functions](#pub-methods) \| [Public
Attributes](#pub-attribs) \| [Protected Member Functions](#pro-methods)
\| [List of all
members](classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParseOrder2-members.html)

</div>

<div class="headertitle">

<div class="title">

copyright_maintenance_grocsoftware.copyright_tools.CopyrightParseOrder2
Class Reference

</div>

</div>

</div>

<div class="contents">

Copyright order parsing and new message class.
[More...](classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParseOrder2.html#details)

<div class="dynheader">

Inheritance diagram for
copyright_maintenance_grocsoftware.copyright_tools.CopyrightParseOrder2:

</div>

<div class="dyncontent">

<div class="center">

<img
src="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParseOrder2__inherit__graph.png"
data-border="0"
usemap="#acopyright__maintenance__grocsoftware_8copyright__tools_8CopyrightParseOrder2_inherit__map"
alt="Inheritance graph" />

</div>

<span class="legend">\[[legend](graph_legend.html)\]</span>

</div>

<div class="dynheader">

Collaboration diagram for
copyright_maintenance_grocsoftware.copyright_tools.CopyrightParseOrder2:

</div>

<div class="dyncontent">

<div class="center">

<img
src="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParseOrder2__coll__graph.png"
data-border="0"
usemap="#acopyright__maintenance__grocsoftware_8copyright__tools_8CopyrightParseOrder2_coll__map"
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
<tr id="r_a1210f1bd4ac67c22a0b5546a60d46df9"
class="even memitem:a1210f1bd4ac67c22a0b5546a60d46df9">
<td class="memItemLeft" style="text-align: right;"
data-valign="top">bool </td>
<td class="memItemRight" data-valign="bottom"><a
href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParseOrder2.html#a1210f1bd4ac67c22a0b5546a60d46df9"
class="el">is_copyright_line</a> (self, str copyright_string)</td>
</tr>
<tr class="odd memdesc:a1210f1bd4ac67c22a0b5546a60d46df9">
<td class="mdescLeft"> </td>
<td class="mdescRight">Check if the input text is a copyright message
with all the required components and in the correct order.<br />
</td>
</tr>
<tr class="even separator:a1210f1bd4ac67c22a0b5546a60d46df9">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_a9946928d3671e9eeb7844b0d17ca22e2"
class="odd memitem:a9946928d3671e9eeb7844b0d17ca22e2">
<td class="memItemLeft" style="text-align: right;"
data-valign="top"> </td>
<td class="memItemRight" data-valign="bottom"><a
href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParseOrder2.html#a9946928d3671e9eeb7844b0d17ca22e2"
class="el">parse_copyright_msg</a> (self, str copyright_string)</td>
</tr>
<tr class="even memdesc:a9946928d3671e9eeb7844b0d17ca22e2">
<td class="mdescLeft"> </td>
<td class="mdescRight">Parse the input copyright string into it's
components.<br />
</td>
</tr>
<tr class="odd separator:a9946928d3671e9eeb7844b0d17ca22e2">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_acf8dea9d4764b47ed26a0a4842f61598"
class="even memitem:acf8dea9d4764b47ed26a0a4842f61598">
<td class="memItemLeft" style="text-align: right;"
data-valign="top">str </td>
<td class="memItemRight" data-valign="bottom"><a
href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParseOrder2.html#acf8dea9d4764b47ed26a0a4842f61598"
class="el">build_new_copyright_msg</a> (self, int create_year, int
last_modify_year=None, bool add_start_end=False)</td>
</tr>
<tr class="odd memdesc:acf8dea9d4764b47ed26a0a4842f61598">
<td class="mdescLeft"> </td>
<td class="mdescRight">Generate a new copyright message for the input
years.<br />
</td>
</tr>
<tr class="even separator:acf8dea9d4764b47ed26a0a4842f61598">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr
class="odd inherit_header pub_methods_classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse">
<td colspan="2"
onclick="javascript:toggleInherit(&#39;pub_methods_classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse&#39;)"><img
src="closed.png" alt="-" /> Public Member Functions inherited from <a
href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse.html"
class="el">copyright_maintenance_grocsoftware.copyright_tools.CopyrightParse</a></td>
</tr>
<tr id="r_a1b26b86f222ecbeb562e4b32902ea05c"
class="even memitem:a1b26b86f222ecbeb562e4b32902ea05c inherit pub_methods_classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse">
<td class="memItemLeft" style="text-align: right;"
data-valign="top"> </td>
<td class="memItemRight" data-valign="bottom"><a
href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse.html#a1b26b86f222ecbeb562e4b32902ea05c"
class="el">__init__</a> (self, str copyright_search_msg, str
copyright_search_tag, str copyright_search_date, str
copyright_owner_spec, bool use_unicode=False)</td>
</tr>
<tr
class="odd memdesc:a1b26b86f222ecbeb562e4b32902ea05c inherit pub_methods_classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse">
<td class="mdescLeft"> </td>
<td class="mdescRight">Constructor.<br />
</td>
</tr>
<tr
class="even separator:a1b26b86f222ecbeb562e4b32902ea05c inherit pub_methods_classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_a7a55631ff49806abdca25c9d3e4d2d81"
class="odd memitem:a7a55631ff49806abdca25c9d3e4d2d81 inherit pub_methods_classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse">
<td class="memItemLeft" style="text-align: right;"
data-valign="top">bool </td>
<td class="memItemRight" data-valign="bottom"><a
href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse.html#a7a55631ff49806abdca25c9d3e4d2d81"
class="el">is_copyright_text_valid</a> (self)</td>
</tr>
<tr
class="even memdesc:a7a55631ff49806abdca25c9d3e4d2d81 inherit pub_methods_classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse">
<td class="mdescLeft"> </td>
<td class="mdescRight">Determine if a previous parse was run and
valid.<br />
</td>
</tr>
<tr
class="odd separator:a7a55631ff49806abdca25c9d3e4d2d81 inherit pub_methods_classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_aa920fe5cc63c3150011a54607ca616c5"
class="even memitem:aa920fe5cc63c3150011a54607ca616c5 inherit pub_methods_classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse">
<td class="memItemLeft" style="text-align: right;"
data-valign="top">str </td>
<td class="memItemRight" data-valign="bottom"><a
href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse.html#aa920fe5cc63c3150011a54607ca616c5"
class="el">get_copyright_text</a> (self)</td>
</tr>
<tr
class="odd memdesc:aa920fe5cc63c3150011a54607ca616c5 inherit pub_methods_classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse">
<td class="mdescLeft"> </td>
<td class="mdescRight">Get the last valid parsed copyright text.<br />
</td>
</tr>
<tr
class="even separator:aa920fe5cc63c3150011a54607ca616c5 inherit pub_methods_classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_a3994e06c996d47e00901361ab7044a2d"
class="odd memitem:a3994e06c996d47e00901361ab7044a2d inherit pub_methods_classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse">
<td class="memItemLeft" style="text-align: right;"
data-valign="top">list </td>
<td class="memItemRight" data-valign="bottom"><a
href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse.html#a3994e06c996d47e00901361ab7044a2d"
class="el">get_copyright_dates</a> (self)</td>
</tr>
<tr
class="even memdesc:a3994e06c996d47e00901361ab7044a2d inherit pub_methods_classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse">
<td class="mdescLeft"> </td>
<td class="mdescRight">Get the last valid parsed copyright date
list.<br />
</td>
</tr>
<tr
class="odd separator:a3994e06c996d47e00901361ab7044a2d inherit pub_methods_classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_ad9bda5adbbf852413a664f2164e6c8b3"
class="even memitem:ad9bda5adbbf852413a664f2164e6c8b3 inherit pub_methods_classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse">
<td class="memItemLeft" style="text-align: right;"
data-valign="top">bool </td>
<td class="memItemRight" data-valign="bottom"><a
href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse.html#ad9bda5adbbf852413a664f2164e6c8b3"
class="el">add_owner</a> (self, str new_owner)</td>
</tr>
<tr
class="odd memdesc:ad9bda5adbbf852413a664f2164e6c8b3 inherit pub_methods_classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse">
<td class="mdescLeft"> </td>
<td class="mdescRight">Add an owner to the ownership string.<br />
</td>
</tr>
<tr
class="even separator:ad9bda5adbbf852413a664f2164e6c8b3 inherit pub_methods_classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_a9a4efd2febaaa90ce5809323f52c8f06"
class="odd memitem:a9a4efd2febaaa90ce5809323f52c8f06 inherit pub_methods_classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse">
<td class="memItemLeft" style="text-align: right;"
data-valign="top">bool </td>
<td class="memItemRight" data-valign="bottom"><a
href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse.html#a9a4efd2febaaa90ce5809323f52c8f06"
class="el">replace_owner</a> (self, str new_owner)</td>
</tr>
<tr
class="even memdesc:a9a4efd2febaaa90ce5809323f52c8f06 inherit pub_methods_classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse">
<td class="mdescLeft"> </td>
<td class="mdescRight">Replace the ownership string with a new ownership
string.<br />
</td>
</tr>
<tr
class="odd separator:a9a4efd2febaaa90ce5809323f52c8f06 inherit pub_methods_classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse">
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
<tr id="r_af26bfd0767df9ae55d1f1ef34b462a22"
class="even memitem:af26bfd0767df9ae55d1f1ef34b462a22">
<td class="memItemLeft" style="text-align: right;"
data-valign="top"><span id="af26bfd0767df9ae55d1f1ef34b462a22"></span>
 </td>
<td class="memItemRight"
data-valign="bottom"><strong>copyright_text_msg</strong></td>
</tr>
<tr class="odd separator:af26bfd0767df9ae55d1f1ef34b462a22">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_aebe51fc834c4ed1129b8c80f62387cc7"
class="even memitem:aebe51fc834c4ed1129b8c80f62387cc7">
<td class="memItemLeft" style="text-align: right;"
data-valign="top"><span id="aebe51fc834c4ed1129b8c80f62387cc7"></span>
 </td>
<td class="memItemRight"
data-valign="bottom"><strong>copyright_text_tag</strong></td>
</tr>
<tr class="odd separator:aebe51fc834c4ed1129b8c80f62387cc7">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr
class="even inherit_header pub_attribs_classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse">
<td colspan="2"
onclick="javascript:toggleInherit(&#39;pub_attribs_classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse&#39;)"><img
src="closed.png" alt="-" /> Public Attributes inherited from <a
href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse.html"
class="el">copyright_maintenance_grocsoftware.copyright_tools.CopyrightParse</a></td>
</tr>
<tr id="r_a51afa4c3faffc56b82ab19392ad3fdee"
class="odd memitem:a51afa4c3faffc56b82ab19392ad3fdee inherit pub_attribs_classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse">
<td class="memItemLeft" style="text-align: right;"
data-valign="top"> </td>
<td class="memItemRight"
data-valign="bottom"><strong>copyright_text</strong></td>
</tr>
<tr
class="even memdesc:a51afa4c3faffc56b82ab19392ad3fdee inherit pub_attribs_classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse">
<td class="mdescLeft"> </td>
<td class="mdescRight">Actual text of the copyright message line.<br />
</td>
</tr>
<tr
class="odd separator:a51afa4c3faffc56b82ab19392ad3fdee inherit pub_attribs_classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_a80085c40be87dd3204d3ed9096d9298b"
class="even memitem:a80085c40be87dd3204d3ed9096d9298b inherit pub_attribs_classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse">
<td class="memItemLeft" style="text-align: right;"
data-valign="top"> </td>
<td class="memItemRight"
data-valign="bottom"><strong>copyright_regx_msg</strong></td>
</tr>
<tr
class="odd memdesc:a80085c40be87dd3204d3ed9096d9298b inherit pub_attribs_classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse">
<td class="mdescLeft"> </td>
<td class="mdescRight">Regex expression for the copyright part of the
copyright string.<br />
</td>
</tr>
<tr
class="even separator:a80085c40be87dd3204d3ed9096d9298b inherit pub_attribs_classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_ae769da7ac1332d9b614aedac334e5238"
class="odd memitem:ae769da7ac1332d9b614aedac334e5238 inherit pub_attribs_classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse">
<td class="memItemLeft" style="text-align: right;"
data-valign="top"> </td>
<td class="memItemRight"
data-valign="bottom"><strong>copyright_regx_tag</strong></td>
</tr>
<tr
class="even memdesc:ae769da7ac1332d9b614aedac334e5238 inherit pub_attribs_classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse">
<td class="mdescLeft"> </td>
<td class="mdescRight">Regex expression for the copyright tag of the
copyright string.<br />
</td>
</tr>
<tr
class="odd separator:ae769da7ac1332d9b614aedac334e5238 inherit pub_attribs_classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_a37c0d3e1135b53a75a0deab6aa07f33a"
class="even memitem:a37c0d3e1135b53a75a0deab6aa07f33a inherit pub_attribs_classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse">
<td class="memItemLeft" style="text-align: right;"
data-valign="top"> </td>
<td class="memItemRight"
data-valign="bottom"><strong>copyright_regx_year</strong></td>
</tr>
<tr
class="odd memdesc:a37c0d3e1135b53a75a0deab6aa07f33a inherit pub_attribs_classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse">
<td class="mdescLeft"> </td>
<td class="mdescRight">Regex expression for the copyright year(s) of the
copyright string.<br />
</td>
</tr>
<tr
class="even separator:a37c0d3e1135b53a75a0deab6aa07f33a inherit pub_attribs_classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_a17746c55dafa6c2e155a6e91d6bee88f"
class="odd memitem:a17746c55dafa6c2e155a6e91d6bee88f inherit pub_attribs_classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse">
<td class="memItemLeft" style="text-align: right;"
data-valign="top"> </td>
<td class="memItemRight"
data-valign="bottom"><strong>copyright_regx_owner</strong></td>
</tr>
<tr
class="even memdesc:a17746c55dafa6c2e155a6e91d6bee88f inherit pub_attribs_classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse">
<td class="mdescLeft"> </td>
<td class="mdescRight">Regex expression for the copyright owner text of
the copyright string.<br />
</td>
</tr>
<tr
class="odd separator:a17746c55dafa6c2e155a6e91d6bee88f inherit pub_attribs_classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_af4307df9fd5c090fca7c1a7e0dcd336f"
class="even memitem:af4307df9fd5c090fca7c1a7e0dcd336f inherit pub_attribs_classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse">
<td class="memItemLeft" style="text-align: right;"
data-valign="top"> </td>
<td class="memItemRight" data-valign="bottom"><a
href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse.html#af4307df9fd5c090fca7c1a7e0dcd336f"
class="el">copyright_text_valid</a></td>
</tr>
<tr
class="odd memdesc:af4307df9fd5c090fca7c1a7e0dcd336f inherit pub_attribs_classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse">
<td class="mdescLeft"> </td>
<td class="mdescRight">Copyright message valid flag.<br />
</td>
</tr>
<tr
class="even separator:af4307df9fd5c090fca7c1a7e0dcd336f inherit pub_attribs_classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_a6cb873da276ec874efdced780c888de8"
class="odd memitem:a6cb873da276ec874efdced780c888de8 inherit pub_attribs_classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse">
<td class="memItemLeft" style="text-align: right;"
data-valign="top"> </td>
<td class="memItemRight"
data-valign="bottom"><strong>copyright_text_start</strong></td>
</tr>
<tr
class="even memdesc:a6cb873da276ec874efdced780c888de8 inherit pub_attribs_classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse">
<td class="mdescLeft"> </td>
<td class="mdescRight">Any text preceeding the valid copyright
string.<br />
</td>
</tr>
<tr
class="odd separator:a6cb873da276ec874efdced780c888de8 inherit pub_attribs_classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_a3ab002995ff75d82daf9c680c76ad5c7"
class="even memitem:a3ab002995ff75d82daf9c680c76ad5c7 inherit pub_attribs_classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse">
<td class="memItemLeft" style="text-align: right;"
data-valign="top"> </td>
<td class="memItemRight"
data-valign="bottom"><strong>copyright_text_eol</strong></td>
</tr>
<tr
class="odd memdesc:a3ab002995ff75d82daf9c680c76ad5c7 inherit pub_attribs_classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse">
<td class="mdescLeft"> </td>
<td class="mdescRight">Any non-white text following the valid copyright
string.<br />
</td>
</tr>
<tr
class="even separator:a3ab002995ff75d82daf9c680c76ad5c7 inherit pub_attribs_classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_af8dc0981b494d415aade6fed9f709082"
class="odd memitem:af8dc0981b494d415aade6fed9f709082 inherit pub_attribs_classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse">
<td class="memItemLeft" style="text-align: right;"
data-valign="top"> </td>
<td class="memItemRight"
data-valign="bottom"><strong>copyright_text_msg</strong></td>
</tr>
<tr
class="even memdesc:af8dc0981b494d415aade6fed9f709082 inherit pub_attribs_classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse">
<td class="mdescLeft"> </td>
<td class="mdescRight">Text from the input copyright string that matched
the self.copyright_regx_msg criteria.<br />
</td>
</tr>
<tr
class="odd separator:af8dc0981b494d415aade6fed9f709082 inherit pub_attribs_classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_a94712a7f9fb1fb65876817c8f5f35c46"
class="even memitem:a94712a7f9fb1fb65876817c8f5f35c46 inherit pub_attribs_classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse">
<td class="memItemLeft" style="text-align: right;"
data-valign="top"> </td>
<td class="memItemRight"
data-valign="bottom"><strong>copyright_text_tag</strong></td>
</tr>
<tr
class="odd memdesc:a94712a7f9fb1fb65876817c8f5f35c46 inherit pub_attribs_classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse">
<td class="mdescLeft"> </td>
<td class="mdescRight">Text from the input copyright string that matched
the self.copyright_regx_tag criteria.<br />
</td>
</tr>
<tr
class="even separator:a94712a7f9fb1fb65876817c8f5f35c46 inherit pub_attribs_classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_ac4a4b30606f62db2163c412e3ac93f2d"
class="odd memitem:ac4a4b30606f62db2163c412e3ac93f2d inherit pub_attribs_classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse">
<td class="memItemLeft" style="text-align: right;"
data-valign="top"> </td>
<td class="memItemRight"
data-valign="bottom"><strong>copyright_text_owner</strong></td>
</tr>
<tr
class="even memdesc:ac4a4b30606f62db2163c412e3ac93f2d inherit pub_attribs_classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse">
<td class="mdescLeft"> </td>
<td class="mdescRight">Text from the input copyright string that matched
the self.copyright_regx_owner criteria.<br />
</td>
</tr>
<tr
class="odd separator:ac4a4b30606f62db2163c412e3ac93f2d inherit pub_attribs_classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_a3b42f9e6dfc4a70a703388bc85f44c41"
class="even memitem:a3b42f9e6dfc4a70a703388bc85f44c41 inherit pub_attribs_classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse">
<td class="memItemLeft" style="text-align: right;"
data-valign="top"> </td>
<td class="memItemRight"
data-valign="bottom"><strong>copyright_year_list</strong></td>
</tr>
<tr
class="odd memdesc:a3b42f9e6dfc4a70a703388bc85f44c41 inherit pub_attribs_classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse">
<td class="mdescLeft"> </td>
<td class="mdescRight">List of years from the input copyright string
that matched the self.copyright_regx_year criteria.<br />
</td>
</tr>
<tr
class="even separator:a3b42f9e6dfc4a70a703388bc85f44c41 inherit pub_attribs_classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse">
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
<tr id="r_a0a6ea2c85fdd7fe9573ba9899d06fc20"
class="even memitem:a0a6ea2c85fdd7fe9573ba9899d06fc20">
<td class="memItemLeft" style="text-align: right;"
data-valign="top"> </td>
<td class="memItemRight" data-valign="bottom"><a
href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParseOrder2.html#a0a6ea2c85fdd7fe9573ba9899d06fc20"
class="el">_find_owner_start</a> (self, str copyright_string, int
copyright_start)</td>
</tr>
<tr class="odd memdesc:a0a6ea2c85fdd7fe9573ba9899d06fc20">
<td class="mdescLeft"> </td>
<td class="mdescRight">Find the start of the owner text between the
start of line and Copyright message start.<br />
</td>
</tr>
<tr class="even separator:a0a6ea2c85fdd7fe9573ba9899d06fc20">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_a29eb3c89b8da597489f40b0df68c376e"
class="odd memitem:a29eb3c89b8da597489f40b0df68c376e">
<td class="memItemLeft" style="text-align: right;"
data-valign="top">str </td>
<td class="memItemRight" data-valign="bottom"><a
href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParseOrder2.html#a29eb3c89b8da597489f40b0df68c376e"
class="el">_create_copyright_msg</a> (self, str owner, str
copyright_msg_text, str copyright_tag_text, int create_year, int
last_modify_year=None)</td>
</tr>
<tr class="even memdesc:a29eb3c89b8da597489f40b0df68c376e">
<td class="mdescLeft"> </td>
<td class="mdescRight">Generate a new multiple year copyright message
for the input creation year with the parsed copyright message, tag and
owner.<br />
</td>
</tr>
<tr class="odd separator:a29eb3c89b8da597489f40b0df68c376e">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr
class="even inherit_header pro_methods_classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse">
<td colspan="2"
onclick="javascript:toggleInherit(&#39;pro_methods_classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse&#39;)"><img
src="closed.png" alt="-" /> Protected Member Functions inherited from <a
href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse.html"
class="el">copyright_maintenance_grocsoftware.copyright_tools.CopyrightParse</a></td>
</tr>
<tr id="r_a485b74936641d568baa50d4fbfdb8511"
class="odd memitem:a485b74936641d568baa50d4fbfdb8511 inherit pro_methods_classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse">
<td class="memItemLeft" style="text-align: right;" data-valign="top"><a
href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1SubTextMarker.html"
class="el">SubTextMarker</a> </td>
<td class="memItemRight" data-valign="bottom"><a
href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse.html#a485b74936641d568baa50d4fbfdb8511"
class="el">_parse_eol_string</a> (self, str test_string, int
base_index=0)</td>
</tr>
<tr
class="even memdesc:a485b74936641d568baa50d4fbfdb8511 inherit pro_methods_classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse">
<td class="mdescLeft"> </td>
<td class="mdescRight">Parse the EOL text string out of the message
substring.<br />
</td>
</tr>
<tr
class="odd separator:a485b74936641d568baa50d4fbfdb8511 inherit pro_methods_classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_a71205c6e5298a2f1752b54276749b2f5"
class="even memitem:a71205c6e5298a2f1752b54276749b2f5 inherit pro_methods_classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse">
<td class="memItemLeft" style="text-align: right;" data-valign="top"><a
href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1SubTextMarker.html"
class="el">SubTextMarker</a> </td>
<td class="memItemRight" data-valign="bottom"><a
href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse.html#a71205c6e5298a2f1752b54276749b2f5"
class="el">_parse_owner_string</a> (self, str test_string, int
base_index=0)</td>
</tr>
<tr
class="odd memdesc:a71205c6e5298a2f1752b54276749b2f5 inherit pro_methods_classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse">
<td class="mdescLeft"> </td>
<td class="mdescRight">Parse the owner string out of the message
substring.<br />
</td>
</tr>
<tr
class="even separator:a71205c6e5298a2f1752b54276749b2f5 inherit pro_methods_classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_afa85380d3f5ef0bc0e5c6fa6894496c4"
class="odd memitem:afa85380d3f5ef0bc0e5c6fa6894496c4 inherit pro_methods_classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse">
<td class="memItemLeft" style="text-align: right;" data-valign="top"><a
href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightYearsList.html"
class="el">CopyrightYearsList</a> </td>
<td class="memItemRight" data-valign="bottom"><a
href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse.html#afa85380d3f5ef0bc0e5c6fa6894496c4"
class="el">_parse_years</a> (self, str current_msg)</td>
</tr>
<tr
class="even memdesc:afa85380d3f5ef0bc0e5c6fa6894496c4 inherit pro_methods_classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse">
<td class="mdescLeft"> </td>
<td class="mdescRight">Parse the dates from the input string.<br />
</td>
</tr>
<tr
class="odd separator:afa85380d3f5ef0bc0e5c6fa6894496c4 inherit pro_methods_classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_a83ee410317e3b04e42666a3eb66055ee"
class="even memitem:a83ee410317e3b04e42666a3eb66055ee inherit pro_methods_classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse">
<td class="memItemLeft" style="text-align: right;"
data-valign="top">tuple </td>
<td class="memItemRight" data-valign="bottom"><a
href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse.html#a83ee410317e3b04e42666a3eb66055ee"
class="el">_parse_copyright_components</a> (self, str current_msg)</td>
</tr>
<tr
class="odd memdesc:a83ee410317e3b04e42666a3eb66055ee inherit pro_methods_classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse">
<td class="mdescLeft"> </td>
<td class="mdescRight">Parse the copyright line into it's
components.<br />
</td>
</tr>
<tr
class="even separator:a83ee410317e3b04e42666a3eb66055ee inherit pro_methods_classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_aceea5aefd79378d184f4c63d85c8792b"
class="odd memitem:aceea5aefd79378d184f4c63d85c8792b inherit pro_methods_classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse">
<td class="memItemLeft" style="text-align: right;"
data-valign="top">bool </td>
<td class="memItemRight" data-valign="bottom"><a
href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse.html#aceea5aefd79378d184f4c63d85c8792b"
class="el">_check_components</a> (self, re.Match msg_marker, re.Match
tag_marker, <a
href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightYearsList.html"
class="el">CopyrightYearsList</a> year_list, <a
href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1SubTextMarker.html"
class="el">SubTextMarker</a> owner)</td>
</tr>
<tr
class="even memdesc:aceea5aefd79378d184f4c63d85c8792b inherit pro_methods_classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse">
<td class="mdescLeft"> </td>
<td class="mdescRight">Determine if the current line matches the
copyright search criteria.<br />
</td>
</tr>
<tr
class="odd separator:aceea5aefd79378d184f4c63d85c8792b inherit pro_methods_classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_a1674d27143027ba706731fe228a60709"
class="even memitem:a1674d27143027ba706731fe228a60709 inherit pro_methods_classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse">
<td class="memItemLeft" style="text-align: right;"
data-valign="top"> </td>
<td class="memItemRight" data-valign="bottom"><a
href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse.html#a1674d27143027ba706731fe228a60709"
class="el">_set_parsed_copyright_data</a> (self, str current_msg,
re.Match msg_marker, re.Match tag_marker, <a
href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightYearsList.html"
class="el">CopyrightYearsList</a> year_list, <a
href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1SubTextMarker.html"
class="el">SubTextMarker</a> owner, str sol_text, <a
href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1SubTextMarker.html"
class="el">SubTextMarker</a> eol_marker)</td>
</tr>
<tr
class="odd memdesc:a1674d27143027ba706731fe228a60709 inherit pro_methods_classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse">
<td class="mdescLeft"> </td>
<td class="mdescRight">Set the parsed copyright data elements.<br />
</td>
</tr>
<tr
class="even separator:a1674d27143027ba706731fe228a60709 inherit pro_methods_classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_ad217cd499f11633d88b112386ae0fa4e"
class="odd memitem:ad217cd499f11633d88b112386ae0fa4e inherit pro_methods_classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse">
<td class="memItemLeft" style="text-align: right;"
data-valign="top">str </td>
<td class="memItemRight" data-valign="bottom"><a
href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse.html#ad217cd499f11633d88b112386ae0fa4e"
class="el">_add_eol_text</a> (self, str new_copyright_msg)</td>
</tr>
<tr
class="even memdesc:ad217cd499f11633d88b112386ae0fa4e inherit pro_methods_classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse">
<td class="mdescLeft"> </td>
<td class="mdescRight">Append the EOL text to the new copyright
message.<br />
</td>
</tr>
<tr
class="odd separator:ad217cd499f11633d88b112386ae0fa4e inherit pro_methods_classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_a11fdf5426e992e44861dceb5fb8b03d8"
class="even memitem:a11fdf5426e992e44861dceb5fb8b03d8 inherit pro_methods_classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse">
<td class="memItemLeft" style="text-align: right;"
data-valign="top">str </td>
<td class="memItemRight" data-valign="bottom"><a
href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse.html#a11fdf5426e992e44861dceb5fb8b03d8"
class="el">_build_copyright_year_string</a> (self, int create_year, int
last_modify_year=None)</td>
</tr>
<tr
class="odd memdesc:a11fdf5426e992e44861dceb5fb8b03d8 inherit pro_methods_classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse">
<td class="mdescLeft"> </td>
<td class="mdescRight">Build the proper copyright year string.<br />
</td>
</tr>
<tr
class="even separator:a11fdf5426e992e44861dceb5fb8b03d8 inherit pro_methods_classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse">
<td colspan="2" class="memSeparator"> </td>
</tr>
</tbody>
</table>

<span id="details"></span>

## Detailed Description

<div class="textblock">

Copyright order parsing and new message class.

Add order setup to the copyright parsing and generation functions
Expected order2 = CopyrightOwner CopyrightMsg CopyrightTag
CopyrightYears

</div>

## Member Function Documentation

<span id="a29eb3c89b8da597489f40b0df68c376e"></span>

## <span class="permalink">[◆ ](#a29eb3c89b8da597489f40b0df68c376e)</span>\_create_copyright_msg()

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
<td class="memname">str
copyright_maintenance_grocsoftware.copyright_tools.CopyrightParseOrder2._create_copyright_msg</td>
<td>(</td>
<td class="paramtype"> </td>
<td class="paramname"><em>self</em>,</td>
</tr>
<tr class="even">
<td class="paramkey"></td>
<td></td>
<td class="paramtype">str </td>
<td class="paramname"><em>owner</em>,</td>
</tr>
<tr class="odd">
<td class="paramkey"></td>
<td></td>
<td class="paramtype">str </td>
<td class="paramname"><em>copyright_msg_text</em>,</td>
</tr>
<tr class="even">
<td class="paramkey"></td>
<td></td>
<td class="paramtype">str </td>
<td class="paramname"><em>copyright_tag_text</em>,</td>
</tr>
<tr class="odd">
<td class="paramkey"></td>
<td></td>
<td class="paramtype">int </td>
<td class="paramname"><em>create_year</em>,</td>
</tr>
<tr class="even">
<td class="paramkey"></td>
<td></td>
<td class="paramtype">int  </td>
<td class="paramname"><em>last_modify_year</em> =
<code>None</code> </td>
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

Generate a new multiple year copyright message for the input creation
year with the parsed copyright message, tag and owner.

Parameters  
|                    |                                        |
|--------------------|----------------------------------------|
| owner              | (string): Copyright owner text         |
| copyright_msg_text | (string): Copyright message text       |
| copyright_tag_text | (string): Copyright tag text           |
| create_year        | (integer): File creation date          |
| last_modify_year   | (integer): File last modification date |

<!-- -->

Returns  
string : New copyright message

</div>

</div>

<span id="a0a6ea2c85fdd7fe9573ba9899d06fc20"></span>

## <span class="permalink">[◆ ](#a0a6ea2c85fdd7fe9573ba9899d06fc20)</span>\_find_owner_start()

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
<td
class="memname">copyright_maintenance_grocsoftware.copyright_tools.CopyrightParseOrder2._find_owner_start</td>
<td>(</td>
<td class="paramtype"> </td>
<td class="paramname"><em>self</em>,</td>
</tr>
<tr class="even">
<td class="paramkey"></td>
<td></td>
<td class="paramtype">str </td>
<td class="paramname"><em>copyright_string</em>,</td>
</tr>
<tr class="odd">
<td class="paramkey"></td>
<td></td>
<td class="paramtype">int </td>
<td class="paramname"><em>copyright_start</em> </td>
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

Find the start of the owner text between the start of line and Copyright
message start.

Parameters  
|                  |                                                        |
|------------------|--------------------------------------------------------|
| copyright_string | (string) Possible copyright string to parse            |
| copyright_start  | (int) Starting string position of the "Copyright" text |

<!-- -->

Returns  
int - Starting position from the start of the string where the owner
text might start

</div>

</div>

<span id="acf8dea9d4764b47ed26a0a4842f61598"></span>

## <span class="permalink">[◆ ](#acf8dea9d4764b47ed26a0a4842f61598)</span>build_new_copyright_msg()

<div class="memitem">

<div class="memproto">

|                                                                                                     |     |        |                              |
|-----------------------------------------------------------------------------------------------------|-----|--------|------------------------------|
| str copyright_maintenance_grocsoftware.copyright_tools.CopyrightParseOrder2.build_new_copyright_msg | (   |        | *self*,                      |
|                                                                                                     |     | int    | *create_year*,               |
|                                                                                                     |     | int    | *last_modify_year* = `None`, |
|                                                                                                     |     | bool   | *add_start_end* = `False`    |
|                                                                                                     | )   |        |                              |

</div>

<div class="memdoc">

Generate a new copyright message for the input years.

Parameters  
|                  |                                                                                                        |
|------------------|--------------------------------------------------------------------------------------------------------|
| create_year      | (integer): File creation date                                                                          |
| last_modify_year | (integer): File last modification date or None                                                         |
| add_start_end    | (bool): True (default), add the start and eol text to the message False, ignore the start and eol text |

<!-- -->

Returns  
string : New copyright message or None if no copyright message was
parsed

</div>

</div>

<span id="a1210f1bd4ac67c22a0b5546a60d46df9"></span>

## <span class="permalink">[◆ ](#a1210f1bd4ac67c22a0b5546a60d46df9)</span>is_copyright_line()

<div class="memitem">

<div class="memproto">

|                                                                                                |     |      |                     |
|------------------------------------------------------------------------------------------------|-----|------|---------------------|
| bool copyright_maintenance_grocsoftware.copyright_tools.CopyrightParseOrder2.is_copyright_line | (   |      | *self*,             |
|                                                                                                |     | str  | *copyright_string*  |
|                                                                                                | )   |      |                     |

</div>

<div class="memdoc">

Check if the input text is a copyright message with all the required
components and in the correct order.

Parameters  
|                  |                                |
|------------------|--------------------------------|
| copyright_string | (string) Line of text to check |

<!-- -->

Returns  
boolean - True if contents match regex criteria and order is correct,
else False

</div>

</div>

<span id="a9946928d3671e9eeb7844b0d17ca22e2"></span>

## <span class="permalink">[◆ ](#a9946928d3671e9eeb7844b0d17ca22e2)</span>parse_copyright_msg()

<div class="memitem">

<div class="memproto">

|                                                                                             |     |      |                     |
|---------------------------------------------------------------------------------------------|-----|------|---------------------|
| copyright_maintenance_grocsoftware.copyright_tools.CopyrightParseOrder2.parse_copyright_msg | (   |      | *self*,             |
|                                                                                             |     | str  | *copyright_string*  |
|                                                                                             | )   |      |                     |

</div>

<div class="memdoc">

Parse the input copyright string into it's components.

Parameters  
|                  |                              |
|------------------|------------------------------|
| copyright_string | \- Current copyright message |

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
