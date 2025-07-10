---
generator: Doxygen 1.9.8
lang: en-US
title: "copyright_maintenance:
  copyright_maintenance_grocsoftware.copyright_tools.CopyrightParse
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
  href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse.html"
  class="el">CopyrightParse</a>

</div>

</div>

<div class="header">

<div class="summary">

[Public Member Functions](#pub-methods) \| [Public
Attributes](#pub-attribs) \| [Protected Member Functions](#pro-methods)
\| [List of all
members](classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse-members.html)

</div>

<div class="headertitle">

<div class="title">

copyright_maintenance_grocsoftware.copyright_tools.CopyrightParse Class
Reference

</div>

</div>

</div>

<div class="contents">

Copyright parsing and new message class.
[More...](classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse.html#details)

<div class="dynheader">

Inheritance diagram for
copyright_maintenance_grocsoftware.copyright_tools.CopyrightParse:

</div>

<div class="dyncontent">

<div class="center">

<img
src="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse__inherit__graph.png"
data-border="0"
usemap="#acopyright__maintenance__grocsoftware_8copyright__tools_8CopyrightParse_inherit__map"
alt="Inheritance graph" />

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
<tr id="r_a1b26b86f222ecbeb562e4b32902ea05c"
class="even memitem:a1b26b86f222ecbeb562e4b32902ea05c">
<td class="memItemLeft" style="text-align: right;"
data-valign="top"> </td>
<td class="memItemRight" data-valign="bottom"><a
href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse.html#a1b26b86f222ecbeb562e4b32902ea05c"
class="el">__init__</a> (self, str copyright_search_msg, str
copyright_search_tag, str copyright_search_date, str
copyright_owner_spec, bool use_unicode=False)</td>
</tr>
<tr class="odd memdesc:a1b26b86f222ecbeb562e4b32902ea05c">
<td class="mdescLeft"> </td>
<td class="mdescRight">Constructor.<br />
</td>
</tr>
<tr class="even separator:a1b26b86f222ecbeb562e4b32902ea05c">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_a7a55631ff49806abdca25c9d3e4d2d81"
class="odd memitem:a7a55631ff49806abdca25c9d3e4d2d81">
<td class="memItemLeft" style="text-align: right;"
data-valign="top">bool </td>
<td class="memItemRight" data-valign="bottom"><a
href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse.html#a7a55631ff49806abdca25c9d3e4d2d81"
class="el">is_copyright_text_valid</a> (self)</td>
</tr>
<tr class="even memdesc:a7a55631ff49806abdca25c9d3e4d2d81">
<td class="mdescLeft"> </td>
<td class="mdescRight">Determine if a previous parse was run and
valid.<br />
</td>
</tr>
<tr class="odd separator:a7a55631ff49806abdca25c9d3e4d2d81">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_aa920fe5cc63c3150011a54607ca616c5"
class="even memitem:aa920fe5cc63c3150011a54607ca616c5">
<td class="memItemLeft" style="text-align: right;"
data-valign="top">str </td>
<td class="memItemRight" data-valign="bottom"><a
href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse.html#aa920fe5cc63c3150011a54607ca616c5"
class="el">get_copyright_text</a> (self)</td>
</tr>
<tr class="odd memdesc:aa920fe5cc63c3150011a54607ca616c5">
<td class="mdescLeft"> </td>
<td class="mdescRight">Get the last valid parsed copyright text.<br />
</td>
</tr>
<tr class="even separator:aa920fe5cc63c3150011a54607ca616c5">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_a3994e06c996d47e00901361ab7044a2d"
class="odd memitem:a3994e06c996d47e00901361ab7044a2d">
<td class="memItemLeft" style="text-align: right;"
data-valign="top">list </td>
<td class="memItemRight" data-valign="bottom"><a
href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse.html#a3994e06c996d47e00901361ab7044a2d"
class="el">get_copyright_dates</a> (self)</td>
</tr>
<tr class="even memdesc:a3994e06c996d47e00901361ab7044a2d">
<td class="mdescLeft"> </td>
<td class="mdescRight">Get the last valid parsed copyright date
list.<br />
</td>
</tr>
<tr class="odd separator:a3994e06c996d47e00901361ab7044a2d">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_ad9bda5adbbf852413a664f2164e6c8b3"
class="even memitem:ad9bda5adbbf852413a664f2164e6c8b3">
<td class="memItemLeft" style="text-align: right;"
data-valign="top">bool </td>
<td class="memItemRight" data-valign="bottom"><a
href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse.html#ad9bda5adbbf852413a664f2164e6c8b3"
class="el">add_owner</a> (self, str new_owner)</td>
</tr>
<tr class="odd memdesc:ad9bda5adbbf852413a664f2164e6c8b3">
<td class="mdescLeft"> </td>
<td class="mdescRight">Add an owner to the ownership string.<br />
</td>
</tr>
<tr class="even separator:ad9bda5adbbf852413a664f2164e6c8b3">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_a9a4efd2febaaa90ce5809323f52c8f06"
class="odd memitem:a9a4efd2febaaa90ce5809323f52c8f06">
<td class="memItemLeft" style="text-align: right;"
data-valign="top">bool </td>
<td class="memItemRight" data-valign="bottom"><a
href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse.html#a9a4efd2febaaa90ce5809323f52c8f06"
class="el">replace_owner</a> (self, str new_owner)</td>
</tr>
<tr class="even memdesc:a9a4efd2febaaa90ce5809323f52c8f06">
<td class="mdescLeft"> </td>
<td class="mdescRight">Replace the ownership string with a new ownership
string.<br />
</td>
</tr>
<tr class="odd separator:a9a4efd2febaaa90ce5809323f52c8f06">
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
<tr id="r_a51afa4c3faffc56b82ab19392ad3fdee"
class="even memitem:a51afa4c3faffc56b82ab19392ad3fdee">
<td class="memItemLeft" style="text-align: right;"
data-valign="top"><span id="a51afa4c3faffc56b82ab19392ad3fdee"></span>
 </td>
<td class="memItemRight"
data-valign="bottom"><strong>copyright_text</strong></td>
</tr>
<tr class="odd memdesc:a51afa4c3faffc56b82ab19392ad3fdee">
<td class="mdescLeft"> </td>
<td class="mdescRight">Actual text of the copyright message line.<br />
</td>
</tr>
<tr class="even separator:a51afa4c3faffc56b82ab19392ad3fdee">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_a80085c40be87dd3204d3ed9096d9298b"
class="odd memitem:a80085c40be87dd3204d3ed9096d9298b">
<td class="memItemLeft" style="text-align: right;"
data-valign="top"><span id="a80085c40be87dd3204d3ed9096d9298b"></span>
 </td>
<td class="memItemRight"
data-valign="bottom"><strong>copyright_regx_msg</strong></td>
</tr>
<tr class="even memdesc:a80085c40be87dd3204d3ed9096d9298b">
<td class="mdescLeft"> </td>
<td class="mdescRight">Regex expression for the copyright part of the
copyright string.<br />
</td>
</tr>
<tr class="odd separator:a80085c40be87dd3204d3ed9096d9298b">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_ae769da7ac1332d9b614aedac334e5238"
class="even memitem:ae769da7ac1332d9b614aedac334e5238">
<td class="memItemLeft" style="text-align: right;"
data-valign="top"><span id="ae769da7ac1332d9b614aedac334e5238"></span>
 </td>
<td class="memItemRight"
data-valign="bottom"><strong>copyright_regx_tag</strong></td>
</tr>
<tr class="odd memdesc:ae769da7ac1332d9b614aedac334e5238">
<td class="mdescLeft"> </td>
<td class="mdescRight">Regex expression for the copyright tag of the
copyright string.<br />
</td>
</tr>
<tr class="even separator:ae769da7ac1332d9b614aedac334e5238">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_a37c0d3e1135b53a75a0deab6aa07f33a"
class="odd memitem:a37c0d3e1135b53a75a0deab6aa07f33a">
<td class="memItemLeft" style="text-align: right;"
data-valign="top"><span id="a37c0d3e1135b53a75a0deab6aa07f33a"></span>
 </td>
<td class="memItemRight"
data-valign="bottom"><strong>copyright_regx_year</strong></td>
</tr>
<tr class="even memdesc:a37c0d3e1135b53a75a0deab6aa07f33a">
<td class="mdescLeft"> </td>
<td class="mdescRight">Regex expression for the copyright year(s) of the
copyright string.<br />
</td>
</tr>
<tr class="odd separator:a37c0d3e1135b53a75a0deab6aa07f33a">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_a17746c55dafa6c2e155a6e91d6bee88f"
class="even memitem:a17746c55dafa6c2e155a6e91d6bee88f">
<td class="memItemLeft" style="text-align: right;"
data-valign="top"><span id="a17746c55dafa6c2e155a6e91d6bee88f"></span>
 </td>
<td class="memItemRight"
data-valign="bottom"><strong>copyright_regx_owner</strong></td>
</tr>
<tr class="odd memdesc:a17746c55dafa6c2e155a6e91d6bee88f">
<td class="mdescLeft"> </td>
<td class="mdescRight">Regex expression for the copyright owner text of
the copyright string.<br />
</td>
</tr>
<tr class="even separator:a17746c55dafa6c2e155a6e91d6bee88f">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_af4307df9fd5c090fca7c1a7e0dcd336f"
class="odd memitem:af4307df9fd5c090fca7c1a7e0dcd336f">
<td class="memItemLeft" style="text-align: right;"
data-valign="top"> </td>
<td class="memItemRight" data-valign="bottom"><a
href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse.html#af4307df9fd5c090fca7c1a7e0dcd336f"
class="el">copyright_text_valid</a></td>
</tr>
<tr class="even memdesc:af4307df9fd5c090fca7c1a7e0dcd336f">
<td class="mdescLeft"> </td>
<td class="mdescRight">Copyright message valid flag.<br />
</td>
</tr>
<tr class="odd separator:af4307df9fd5c090fca7c1a7e0dcd336f">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_a6cb873da276ec874efdced780c888de8"
class="even memitem:a6cb873da276ec874efdced780c888de8">
<td class="memItemLeft" style="text-align: right;"
data-valign="top"><span id="a6cb873da276ec874efdced780c888de8"></span>
 </td>
<td class="memItemRight"
data-valign="bottom"><strong>copyright_text_start</strong></td>
</tr>
<tr class="odd memdesc:a6cb873da276ec874efdced780c888de8">
<td class="mdescLeft"> </td>
<td class="mdescRight">Any text preceeding the valid copyright
string.<br />
</td>
</tr>
<tr class="even separator:a6cb873da276ec874efdced780c888de8">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_a3ab002995ff75d82daf9c680c76ad5c7"
class="odd memitem:a3ab002995ff75d82daf9c680c76ad5c7">
<td class="memItemLeft" style="text-align: right;"
data-valign="top"><span id="a3ab002995ff75d82daf9c680c76ad5c7"></span>
 </td>
<td class="memItemRight"
data-valign="bottom"><strong>copyright_text_eol</strong></td>
</tr>
<tr class="even memdesc:a3ab002995ff75d82daf9c680c76ad5c7">
<td class="mdescLeft"> </td>
<td class="mdescRight">Any non-white text following the valid copyright
string.<br />
</td>
</tr>
<tr class="odd separator:a3ab002995ff75d82daf9c680c76ad5c7">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_af8dc0981b494d415aade6fed9f709082"
class="even memitem:af8dc0981b494d415aade6fed9f709082">
<td class="memItemLeft" style="text-align: right;"
data-valign="top"><span id="af8dc0981b494d415aade6fed9f709082"></span>
 </td>
<td class="memItemRight"
data-valign="bottom"><strong>copyright_text_msg</strong></td>
</tr>
<tr class="odd memdesc:af8dc0981b494d415aade6fed9f709082">
<td class="mdescLeft"> </td>
<td class="mdescRight">Text from the input copyright string that matched
the self.copyright_regx_msg criteria.<br />
</td>
</tr>
<tr class="even separator:af8dc0981b494d415aade6fed9f709082">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_a94712a7f9fb1fb65876817c8f5f35c46"
class="odd memitem:a94712a7f9fb1fb65876817c8f5f35c46">
<td class="memItemLeft" style="text-align: right;"
data-valign="top"><span id="a94712a7f9fb1fb65876817c8f5f35c46"></span>
 </td>
<td class="memItemRight"
data-valign="bottom"><strong>copyright_text_tag</strong></td>
</tr>
<tr class="even memdesc:a94712a7f9fb1fb65876817c8f5f35c46">
<td class="mdescLeft"> </td>
<td class="mdescRight">Text from the input copyright string that matched
the self.copyright_regx_tag criteria.<br />
</td>
</tr>
<tr class="odd separator:a94712a7f9fb1fb65876817c8f5f35c46">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_ac4a4b30606f62db2163c412e3ac93f2d"
class="even memitem:ac4a4b30606f62db2163c412e3ac93f2d">
<td class="memItemLeft" style="text-align: right;"
data-valign="top"><span id="ac4a4b30606f62db2163c412e3ac93f2d"></span>
 </td>
<td class="memItemRight"
data-valign="bottom"><strong>copyright_text_owner</strong></td>
</tr>
<tr class="odd memdesc:ac4a4b30606f62db2163c412e3ac93f2d">
<td class="mdescLeft"> </td>
<td class="mdescRight">Text from the input copyright string that matched
the self.copyright_regx_owner criteria.<br />
</td>
</tr>
<tr class="even separator:ac4a4b30606f62db2163c412e3ac93f2d">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_a3b42f9e6dfc4a70a703388bc85f44c41"
class="odd memitem:a3b42f9e6dfc4a70a703388bc85f44c41">
<td class="memItemLeft" style="text-align: right;"
data-valign="top"><span id="a3b42f9e6dfc4a70a703388bc85f44c41"></span>
 </td>
<td class="memItemRight"
data-valign="bottom"><strong>copyright_year_list</strong></td>
</tr>
<tr class="even memdesc:a3b42f9e6dfc4a70a703388bc85f44c41">
<td class="mdescLeft"> </td>
<td class="mdescRight">List of years from the input copyright string
that matched the self.copyright_regx_year criteria.<br />
</td>
</tr>
<tr class="odd separator:a3b42f9e6dfc4a70a703388bc85f44c41">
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
<tr id="r_a485b74936641d568baa50d4fbfdb8511"
class="even memitem:a485b74936641d568baa50d4fbfdb8511">
<td class="memItemLeft" style="text-align: right;" data-valign="top"><a
href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1SubTextMarker.html"
class="el">SubTextMarker</a> </td>
<td class="memItemRight" data-valign="bottom"><a
href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse.html#a485b74936641d568baa50d4fbfdb8511"
class="el">_parse_eol_string</a> (self, str test_string, int
base_index=0)</td>
</tr>
<tr class="odd memdesc:a485b74936641d568baa50d4fbfdb8511">
<td class="mdescLeft"> </td>
<td class="mdescRight">Parse the EOL text string out of the message
substring.<br />
</td>
</tr>
<tr class="even separator:a485b74936641d568baa50d4fbfdb8511">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_a71205c6e5298a2f1752b54276749b2f5"
class="odd memitem:a71205c6e5298a2f1752b54276749b2f5">
<td class="memItemLeft" style="text-align: right;" data-valign="top"><a
href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1SubTextMarker.html"
class="el">SubTextMarker</a> </td>
<td class="memItemRight" data-valign="bottom"><a
href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse.html#a71205c6e5298a2f1752b54276749b2f5"
class="el">_parse_owner_string</a> (self, str test_string, int
base_index=0)</td>
</tr>
<tr class="even memdesc:a71205c6e5298a2f1752b54276749b2f5">
<td class="mdescLeft"> </td>
<td class="mdescRight">Parse the owner string out of the message
substring.<br />
</td>
</tr>
<tr class="odd separator:a71205c6e5298a2f1752b54276749b2f5">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_afa85380d3f5ef0bc0e5c6fa6894496c4"
class="even memitem:afa85380d3f5ef0bc0e5c6fa6894496c4">
<td class="memItemLeft" style="text-align: right;" data-valign="top"><a
href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightYearsList.html"
class="el">CopyrightYearsList</a> </td>
<td class="memItemRight" data-valign="bottom"><a
href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse.html#afa85380d3f5ef0bc0e5c6fa6894496c4"
class="el">_parse_years</a> (self, str current_msg)</td>
</tr>
<tr class="odd memdesc:afa85380d3f5ef0bc0e5c6fa6894496c4">
<td class="mdescLeft"> </td>
<td class="mdescRight">Parse the dates from the input string.<br />
</td>
</tr>
<tr class="even separator:afa85380d3f5ef0bc0e5c6fa6894496c4">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_a83ee410317e3b04e42666a3eb66055ee"
class="odd memitem:a83ee410317e3b04e42666a3eb66055ee">
<td class="memItemLeft" style="text-align: right;"
data-valign="top">tuple </td>
<td class="memItemRight" data-valign="bottom"><a
href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse.html#a83ee410317e3b04e42666a3eb66055ee"
class="el">_parse_copyright_components</a> (self, str current_msg)</td>
</tr>
<tr class="even memdesc:a83ee410317e3b04e42666a3eb66055ee">
<td class="mdescLeft"> </td>
<td class="mdescRight">Parse the copyright line into it's
components.<br />
</td>
</tr>
<tr class="odd separator:a83ee410317e3b04e42666a3eb66055ee">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_aceea5aefd79378d184f4c63d85c8792b"
class="even memitem:aceea5aefd79378d184f4c63d85c8792b">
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
<tr class="odd memdesc:aceea5aefd79378d184f4c63d85c8792b">
<td class="mdescLeft"> </td>
<td class="mdescRight">Determine if the current line matches the
copyright search criteria.<br />
</td>
</tr>
<tr class="even separator:aceea5aefd79378d184f4c63d85c8792b">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_a1674d27143027ba706731fe228a60709"
class="odd memitem:a1674d27143027ba706731fe228a60709">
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
<tr class="even memdesc:a1674d27143027ba706731fe228a60709">
<td class="mdescLeft"> </td>
<td class="mdescRight">Set the parsed copyright data elements.<br />
</td>
</tr>
<tr class="odd separator:a1674d27143027ba706731fe228a60709">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_ad217cd499f11633d88b112386ae0fa4e"
class="even memitem:ad217cd499f11633d88b112386ae0fa4e">
<td class="memItemLeft" style="text-align: right;"
data-valign="top">str </td>
<td class="memItemRight" data-valign="bottom"><a
href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse.html#ad217cd499f11633d88b112386ae0fa4e"
class="el">_add_eol_text</a> (self, str new_copyright_msg)</td>
</tr>
<tr class="odd memdesc:ad217cd499f11633d88b112386ae0fa4e">
<td class="mdescLeft"> </td>
<td class="mdescRight">Append the EOL text to the new copyright
message.<br />
</td>
</tr>
<tr class="even separator:ad217cd499f11633d88b112386ae0fa4e">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_a11fdf5426e992e44861dceb5fb8b03d8"
class="odd memitem:a11fdf5426e992e44861dceb5fb8b03d8">
<td class="memItemLeft" style="text-align: right;"
data-valign="top">str </td>
<td class="memItemRight" data-valign="bottom"><a
href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse.html#a11fdf5426e992e44861dceb5fb8b03d8"
class="el">_build_copyright_year_string</a> (self, int create_year, int
last_modify_year=None)</td>
</tr>
<tr class="even memdesc:a11fdf5426e992e44861dceb5fb8b03d8">
<td class="mdescLeft"> </td>
<td class="mdescRight">Build the proper copyright year string.<br />
</td>
</tr>
<tr class="odd separator:a11fdf5426e992e44861dceb5fb8b03d8">
<td colspan="2" class="memSeparator"> </td>
</tr>
</tbody>
</table>

<span id="details"></span>

## Detailed Description

<div class="textblock">

Copyright parsing and new message class.

Utility class used to parse the existing copyright message into it's
component parts and generate a new copyright message if the copyright
years change.

</div>

## Constructor & Destructor Documentation

<span id="a1b26b86f222ecbeb562e4b32902ea05c"></span>

## <span class="permalink">[◆ ](#a1b26b86f222ecbeb562e4b32902ea05c)</span>\_\_init\_\_()

<div class="memitem">

<div class="memproto">

|                                                                                |     |        |                          |
|--------------------------------------------------------------------------------|-----|--------|--------------------------|
| copyright_maintenance_grocsoftware.copyright_tools.CopyrightParse.\_\_init\_\_ | (   |        | *self*,                  |
|                                                                                |     | str    | *copyright_search_msg*,  |
|                                                                                |     | str    | *copyright_search_tag*,  |
|                                                                                |     | str    | *copyright_search_date*, |
|                                                                                |     | str    | *copyright_owner_spec*,  |
|                                                                                |     | bool   | *use_unicode* = `False`  |
|                                                                                | )   |        |                          |

</div>

<div class="memdoc">

Constructor.

Parameters  
|                       |                                                                                                                        |
|-----------------------|------------------------------------------------------------------------------------------------------------------------|
| copyright_search_msg  | (string): Regular expresssion string used to identify the copyright word from the input copyright message string       |
| copyright_search_tag  | (string): Regular expresssion string used to identify the copyright tag marker from the input copyright message string |
| copyright_search_date | (string): Regular expresssion string used to parse the date vaule(s) from the input copyright message string           |
| copyright_owner_spec  | (string): Regular expresssion containing the allowed owner characters                                                  |
| use_unicode           | (bool) - Set to true if unicode matching is required. Default is ASCII only processing                                 |

Reimplemented in <a
href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParseEnglish.html#a93814114a047fd8b96dac0e85fbf3dbe"
class="el">copyright_maintenance_grocsoftware.copyright_tools.CopyrightParseEnglish</a>.

</div>

</div>

## Member Function Documentation

<span id="ad217cd499f11633d88b112386ae0fa4e"></span>

## <span class="permalink">[◆ ](#ad217cd499f11633d88b112386ae0fa4e)</span>\_add_eol_text()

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
copyright_maintenance_grocsoftware.copyright_tools.CopyrightParse._add_eol_text</td>
<td>(</td>
<td class="paramtype"> </td>
<td class="paramname"><em>self</em>,</td>
</tr>
<tr class="even">
<td class="paramkey"></td>
<td></td>
<td class="paramtype">str </td>
<td class="paramname"><em>new_copyright_msg</em> </td>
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

Append the EOL text to the new copyright message.

Parameters  
|                   |                                                 |
|-------------------|-------------------------------------------------|
| new_copyright_msg | (string) Current copyright message to append to |

<!-- -->

Returns  
string new_copyright_msg with self.copyright_text_eol appended

</div>

</div>

<span id="a11fdf5426e992e44861dceb5fb8b03d8"></span>

## <span class="permalink">[◆ ](#a11fdf5426e992e44861dceb5fb8b03d8)</span>\_build_copyright_year_string()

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
copyright_maintenance_grocsoftware.copyright_tools.CopyrightParse._build_copyright_year_string</td>
<td>(</td>
<td class="paramtype"> </td>
<td class="paramname"><em>self</em>,</td>
</tr>
<tr class="even">
<td class="paramkey"></td>
<td></td>
<td class="paramtype">int </td>
<td class="paramname"><em>create_year</em>,</td>
</tr>
<tr class="odd">
<td class="paramkey"></td>
<td></td>
<td class="paramtype">int  </td>
<td class="paramname"><em>last_modify_year</em> =
<code>None</code> </td>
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

Build the proper copyright year string.

Parameters  
|                  |                                                |
|------------------|------------------------------------------------|
| create_year      | (integer): File creation date                  |
| last_modify_year | (integer): File last modification date or None |

<!-- -->

Returns  
string : proper constructed year string

</div>

</div>

<span id="aceea5aefd79378d184f4c63d85c8792b"></span>

## <span class="permalink">[◆ ](#aceea5aefd79378d184f4c63d85c8792b)</span>\_check_components()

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
<td class="memname">bool
copyright_maintenance_grocsoftware.copyright_tools.CopyrightParse._check_components</td>
<td>(</td>
<td class="paramtype"> </td>
<td class="paramname"><em>self</em>,</td>
</tr>
<tr class="even">
<td class="paramkey"></td>
<td></td>
<td class="paramtype">re.Match </td>
<td class="paramname"><em>msg_marker</em>,</td>
</tr>
<tr class="odd">
<td class="paramkey"></td>
<td></td>
<td class="paramtype">re.Match </td>
<td class="paramname"><em>tag_marker</em>,</td>
</tr>
<tr class="even">
<td class="paramkey"></td>
<td></td>
<td class="paramtype"><a
href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightYearsList.html"
class="el">CopyrightYearsList</a> </td>
<td class="paramname"><em>year_list</em>,</td>
</tr>
<tr class="odd">
<td class="paramkey"></td>
<td></td>
<td class="paramtype"><a
href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1SubTextMarker.html"
class="el">SubTextMarker</a> </td>
<td class="paramname"><em>owner</em> </td>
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

Determine if the current line matches the copyright search criteria.

Parameters  
|            |                                                                   |
|------------|-------------------------------------------------------------------|
| msg_marker | {re.Match} - Copyright match output or None if no match found     |
| tag_marker | {re.Match} - Copyright tag match output or None if no match found |
| year_list  | {CopyrightYearsList} - List of copyright year matches             |
| owner      | {SubTextMarker} - Owner SubTextMarker object                      |

<!-- -->

Returns  
bool - True if regx search criteria matched, else False

</div>

</div>

<span id="a83ee410317e3b04e42666a3eb66055ee"></span>

## <span class="permalink">[◆ ](#a83ee410317e3b04e42666a3eb66055ee)</span>\_parse_copyright_components()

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
copyright_maintenance_grocsoftware.copyright_tools.CopyrightParse._parse_copyright_components</td>
<td>(</td>
<td class="paramtype"> </td>
<td class="paramname"><em>self</em>,</td>
</tr>
<tr class="even">
<td class="paramkey"></td>
<td></td>
<td class="paramtype">str </td>
<td class="paramname"><em>current_msg</em> </td>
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

Parse the copyright line into it's components.

Parameters  
|             |                                     |
|-------------|-------------------------------------|
| current_msg | (string): Current copyright message |

<!-- -->

Returns  
re.Match - Copyright match output or None if no match found

re.Match - Copyright tag match output or None if no match found

CopyrightYearsList object - List of copyright year matches

</div>

</div>

<span id="a485b74936641d568baa50d4fbfdb8511"></span>

## <span class="permalink">[◆ ](#a485b74936641d568baa50d4fbfdb8511)</span>\_parse_eol_string()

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
<td class="memname"><a
href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1SubTextMarker.html"
class="el">SubTextMarker</a>
copyright_maintenance_grocsoftware.copyright_tools.CopyrightParse._parse_eol_string</td>
<td>(</td>
<td class="paramtype"> </td>
<td class="paramname"><em>self</em>,</td>
</tr>
<tr class="even">
<td class="paramkey"></td>
<td></td>
<td class="paramtype">str </td>
<td class="paramname"><em>test_string</em>,</td>
</tr>
<tr class="odd">
<td class="paramkey"></td>
<td></td>
<td class="paramtype">int  </td>
<td class="paramname"><em>base_index</em> = <code>0</code> </td>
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

Parse the EOL text string out of the message substring.

The owner string is defined as any regex match in the copyrightEolTag
constructor input parameter.

Parameters  
|             |                                                                                                                                                                             |
|-------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| test_string | (string): Sub-string to parse                                                                                                                                               |
| base_index  | (integer): Starting index value of the input sub-string to parse within the full copyright string. Used to properly set 'start' values within the full string. Default = 0. |

<!-- -->

Returns  
SubTextMarker object containing EOL text data or None if there is no EOL
text.

</div>

</div>

<span id="a71205c6e5298a2f1752b54276749b2f5"></span>

## <span class="permalink">[◆ ](#a71205c6e5298a2f1752b54276749b2f5)</span>\_parse_owner_string()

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
<td class="memname"><a
href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1SubTextMarker.html"
class="el">SubTextMarker</a>
copyright_maintenance_grocsoftware.copyright_tools.CopyrightParse._parse_owner_string</td>
<td>(</td>
<td class="paramtype"> </td>
<td class="paramname"><em>self</em>,</td>
</tr>
<tr class="even">
<td class="paramkey"></td>
<td></td>
<td class="paramtype">str </td>
<td class="paramname"><em>test_string</em>,</td>
</tr>
<tr class="odd">
<td class="paramkey"></td>
<td></td>
<td class="paramtype">int  </td>
<td class="paramname"><em>base_index</em> = <code>0</code> </td>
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

Parse the owner string out of the message substring.

The owner string is defined as any regex match in the copyrightEolTag
constructor input parameter.

Parameters  
|             |                                                                                                                                                                             |
|-------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| test_string | (string): Sub-string to parse                                                                                                                                               |
| base_index  | (integer): Starting index value of the input sub-string to parse within the full copyright string. Used to properly set 'start' values within the full string. Default = 0. |

<!-- -->

Returns  
SubTextMarker object containing owner text data or None if there is no
valid owner string

</div>

</div>

<span id="afa85380d3f5ef0bc0e5c6fa6894496c4"></span>

## <span class="permalink">[◆ ](#afa85380d3f5ef0bc0e5c6fa6894496c4)</span>\_parse_years()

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
<td class="memname"><a
href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightYearsList.html"
class="el">CopyrightYearsList</a>
copyright_maintenance_grocsoftware.copyright_tools.CopyrightParse._parse_years</td>
<td>(</td>
<td class="paramtype"> </td>
<td class="paramname"><em>self</em>,</td>
</tr>
<tr class="even">
<td class="paramkey"></td>
<td></td>
<td class="paramtype">str </td>
<td class="paramname"><em>current_msg</em> </td>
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

Parse the dates from the input string.

Parameters  
|             |                                     |
|-------------|-------------------------------------|
| current_msg | (string): Current copyright message |

<!-- -->

Returns  
CopyrightYearsList object list of matching date values

</div>

</div>

<span id="a1674d27143027ba706731fe228a60709"></span>

## <span class="permalink">[◆ ](#a1674d27143027ba706731fe228a60709)</span>\_set_parsed_copyright_data()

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
class="memname">copyright_maintenance_grocsoftware.copyright_tools.CopyrightParse._set_parsed_copyright_data</td>
<td>(</td>
<td class="paramtype"> </td>
<td class="paramname"><em>self</em>,</td>
</tr>
<tr class="even">
<td class="paramkey"></td>
<td></td>
<td class="paramtype">str </td>
<td class="paramname"><em>current_msg</em>,</td>
</tr>
<tr class="odd">
<td class="paramkey"></td>
<td></td>
<td class="paramtype">re.Match </td>
<td class="paramname"><em>msg_marker</em>,</td>
</tr>
<tr class="even">
<td class="paramkey"></td>
<td></td>
<td class="paramtype">re.Match </td>
<td class="paramname"><em>tag_marker</em>,</td>
</tr>
<tr class="odd">
<td class="paramkey"></td>
<td></td>
<td class="paramtype"><a
href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightYearsList.html"
class="el">CopyrightYearsList</a> </td>
<td class="paramname"><em>year_list</em>,</td>
</tr>
<tr class="even">
<td class="paramkey"></td>
<td></td>
<td class="paramtype"><a
href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1SubTextMarker.html"
class="el">SubTextMarker</a> </td>
<td class="paramname"><em>owner</em>,</td>
</tr>
<tr class="odd">
<td class="paramkey"></td>
<td></td>
<td class="paramtype">str </td>
<td class="paramname"><em>sol_text</em>,</td>
</tr>
<tr class="even">
<td class="paramkey"></td>
<td></td>
<td class="paramtype"><a
href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1SubTextMarker.html"
class="el">SubTextMarker</a> </td>
<td class="paramname"><em>eol_marker</em> </td>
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

Set the parsed copyright data elements.

Parameters  
|             |                                                                                        |
|-------------|----------------------------------------------------------------------------------------|
| current_msg | {string} - Current message                                                             |
| msg_marker  | {re.Match} - Copyright match output or None if no match found                          |
| tag_marker  | {re.Match} - Copyright tag match output or None if no match found                      |
| year_list   | {CopyrightYearsList} - List of copyright year matches                                  |
| owner       | {SubTextMarker} - Owner SubTextMarker object or None if owner text was not found       |
| sol_text    | {string} - Start of line (SOL) text                                                    |
| eol_marker  | {SubTextMarker} - End of line (EOL) SubTextMarker object or None if no EOL text exists |

</div>

</div>

<span id="ad9bda5adbbf852413a664f2164e6c8b3"></span>

## <span class="permalink">[◆ ](#ad9bda5adbbf852413a664f2164e6c8b3)</span>add_owner()

<div class="memitem">

<div class="memproto">

|                                                                                  |     |      |              |
|----------------------------------------------------------------------------------|-----|------|--------------|
| bool copyright_maintenance_grocsoftware.copyright_tools.CopyrightParse.add_owner | (   |      | *self*,      |
|                                                                                  |     | str  | *new_owner*  |
|                                                                                  | )   |      |              |

</div>

<div class="memdoc">

Add an owner to the ownership string.

Parameters  
|           |                          |
|-----------|--------------------------|
| new_owner | (string): New owner name |

<!-- -->

Returns  
bool - True if successfully added, else False

</div>

</div>

<span id="a3994e06c996d47e00901361ab7044a2d"></span>

## <span class="permalink">[◆ ](#a3994e06c996d47e00901361ab7044a2d)</span>get_copyright_dates()

<div class="memitem">

<div class="memproto">

|                                                                                            |     |     |        |     |     |
|--------------------------------------------------------------------------------------------|-----|-----|--------|-----|-----|
| list copyright_maintenance_grocsoftware.copyright_tools.CopyrightParse.get_copyright_dates | (   |     | *self* | )   |     |

</div>

<div class="memdoc">

Get the last valid parsed copyright date list.

Returns  
int list - List of parsed copyright years

</div>

</div>

<span id="aa920fe5cc63c3150011a54607ca616c5"></span>

## <span class="permalink">[◆ ](#aa920fe5cc63c3150011a54607ca616c5)</span>get_copyright_text()

<div class="memitem">

<div class="memproto">

|                                                                                          |     |     |        |     |     |
|------------------------------------------------------------------------------------------|-----|-----|--------|-----|-----|
| str copyright_maintenance_grocsoftware.copyright_tools.CopyrightParse.get_copyright_text | (   |     | *self* | )   |     |

</div>

<div class="memdoc">

Get the last valid parsed copyright text.

Returns  
string - Last parsed copyright text original string

</div>

</div>

<span id="a7a55631ff49806abdca25c9d3e4d2d81"></span>

## <span class="permalink">[◆ ](#a7a55631ff49806abdca25c9d3e4d2d81)</span>is_copyright_text_valid()

<div class="memitem">

<div class="memproto">

|                                                                                                |     |     |        |     |     |
|------------------------------------------------------------------------------------------------|-----|-----|--------|-----|-----|
| bool copyright_maintenance_grocsoftware.copyright_tools.CopyrightParse.is_copyright_text_valid | (   |     | *self* | )   |     |

</div>

<div class="memdoc">

Determine if a previous parse was run and valid.

Returns  
Bool - True, Copyright line was parsed and was valid

</div>

</div>

<span id="a9a4efd2febaaa90ce5809323f52c8f06"></span>

## <span class="permalink">[◆ ](#a9a4efd2febaaa90ce5809323f52c8f06)</span>replace_owner()

<div class="memitem">

<div class="memproto">

|                                                                                      |     |      |              |
|--------------------------------------------------------------------------------------|-----|------|--------------|
| bool copyright_maintenance_grocsoftware.copyright_tools.CopyrightParse.replace_owner | (   |      | *self*,      |
|                                                                                      |     | str  | *new_owner*  |
|                                                                                      | )   |      |              |

</div>

<div class="memdoc">

Replace the ownership string with a new ownership string.

Parameters  
|           |                          |
|-----------|--------------------------|
| new_owner | (string): New owner name |

<!-- -->

Returns  
bool - True if successfully added, else False

</div>

</div>

## Member Data Documentation

<span id="af4307df9fd5c090fca7c1a7e0dcd336f"></span>

## <span class="permalink">[◆ ](#af4307df9fd5c090fca7c1a7e0dcd336f)</span>copyright_text_valid

<div class="memitem">

<div class="memproto">

|                                                                                        |
|----------------------------------------------------------------------------------------|
| copyright_maintenance_grocsoftware.copyright_tools.CopyrightParse.copyright_text_valid |

</div>

<div class="memdoc">

Copyright message valid flag.

False until a valid copyright message is found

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
