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
-   **copyright\_tools**
-   <a
    href="copyright__tools_1_1CopyrightParseEnglish"
    class="el">CopyrightParseEnglish</a>

[Public Member Functions](#pub-methods) | [Static Public
Attributes](#pub-static-attribs) | [List of all
members](copyright__tools_1_1CopyrightParseEnglish-members)

copyright\_maintenance\_grocsoftware.copyright\_tools.CopyrightParseEnglish
Class Reference

English copyright parsing and new message class.
[More...](copyright__tools_1_1CopyrightParseEnglish#details)

Inheritance diagram for
copyright\_maintenance\_grocsoftware.copyright\_tools.CopyrightParseEnglish:

<img
src="copyright__tools_1_1CopyrightParseEnglish__inherit__graph.png"
data-border="0"
usemap="#acopyright__maintenance__grocsoftware_8copyright__tools_8CopyrightParseEnglish_inherit__map"
alt="Inheritance graph" />

<span class="legend">\[[legend](graph_legend)\]</span>

Collaboration diagram for
copyright\_maintenance\_grocsoftware.copyright\_tools.CopyrightParseEnglish:

<img
src="copyright__tools_1_1CopyrightParseEnglish__coll__graph.png"
data-border="0"
usemap="#acopyright__maintenance__grocsoftware_8copyright__tools_8CopyrightParseEnglish_coll__map"
alt="Collaboration graph" />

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
<tr id="r_a93814114a047fd8b96dac0e85fbf3dbe"
class="even memitem:a93814114a047fd8b96dac0e85fbf3dbe">
<td class="memItemLeft" style="text-align: right;"
data-valign="top"> </td>
<td class="memItemRight" data-valign="bottom"><a
href="copyright__tools_1_1CopyrightParseEnglish#a93814114a047fd8b96dac0e85fbf3dbe"
class="el">__init__</a> (self, copyright_search_msg=r
'Copyright|COPYRIGHT|copyright', copyright_search_tag=r'\‍([cC]\‍)',
copyright_search_date=r'(\d{4})',
copyright_owner_spec=r'[a-zA-Z0-9,\./\- @]', use_unicode=False)</td>
</tr>
<tr class="odd memdesc:a93814114a047fd8b96dac0e85fbf3dbe">
<td class="mdescLeft"> </td>
<td class="mdescRight">Constructor.<br />
</td>
</tr>
<tr class="even separator:a93814114a047fd8b96dac0e85fbf3dbe">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_a3c3e91b883c0054fd058f2e06e25f727"
class="odd memitem:a3c3e91b883c0054fd058f2e06e25f727">
<td class="memItemLeft" style="text-align: right;"
data-valign="top"> </td>
<td class="memItemRight" data-valign="bottom"><a
href="copyright__tools_1_1CopyrightParseEnglish#a3c3e91b883c0054fd058f2e06e25f727"
class="el">create_copyright_msg</a> (self, str owner, int create_year,
int last_modify_year=None)</td>
</tr>
<tr class="even memdesc:a3c3e91b883c0054fd058f2e06e25f727">
<td class="mdescLeft"> </td>
<td class="mdescRight">Generate a new multiple year copyright message
for the input creation year with the parsed copyright message, tag and
owner.<br />
</td>
</tr>
<tr class="odd separator:a3c3e91b883c0054fd058f2e06e25f727">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr
class="even inherit_header pub_methods_copyright__tools_1_1CopyrightParseOrder1">
<td colspan="2"
onclick="javascript:toggleInherit(&#39;pub_methods_copyright__tools_1_1CopyrightParseOrder1&#39;)"><img
src="closed.png" alt="-" /> Public Member Functions inherited from <a
href="copyright__tools_1_1CopyrightParseOrder1"
class="el">copyright_maintenance_grocsoftware.copyright_tools.CopyrightParseOrder1</a></td>
</tr>
<tr id="r_adc9d21a2fddf8627afb89657f3f9f14f"
class="odd memitem:adc9d21a2fddf8627afb89657f3f9f14f inherit pub_methods_copyright__tools_1_1CopyrightParseOrder1">
<td class="memItemLeft" style="text-align: right;"
data-valign="top">bool </td>
<td class="memItemRight" data-valign="bottom"><a
href="copyright__tools_1_1CopyrightParseOrder1#adc9d21a2fddf8627afb89657f3f9f14f"
class="el">is_copyright_line</a> (self, str copyright_string)</td>
</tr>
<tr
class="even memdesc:adc9d21a2fddf8627afb89657f3f9f14f inherit pub_methods_copyright__tools_1_1CopyrightParseOrder1">
<td class="mdescLeft"> </td>
<td class="mdescRight">Check if the input text is a copyright message
with all the required components and in the correct order.<br />
</td>
</tr>
<tr
class="odd separator:adc9d21a2fddf8627afb89657f3f9f14f inherit pub_methods_copyright__tools_1_1CopyrightParseOrder1">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_a3911568e7c340b3e496b0fd6cf94d80d"
class="even memitem:a3911568e7c340b3e496b0fd6cf94d80d inherit pub_methods_copyright__tools_1_1CopyrightParseOrder1">
<td class="memItemLeft" style="text-align: right;"
data-valign="top"> </td>
<td class="memItemRight" data-valign="bottom"><a
href="copyright__tools_1_1CopyrightParseOrder1#a3911568e7c340b3e496b0fd6cf94d80d"
class="el">parse_copyright_msg</a> (self, str copyright_string)</td>
</tr>
<tr
class="odd memdesc:a3911568e7c340b3e496b0fd6cf94d80d inherit pub_methods_copyright__tools_1_1CopyrightParseOrder1">
<td class="mdescLeft"> </td>
<td class="mdescRight">Parse the input copyright string into it's
components.<br />
</td>
</tr>
<tr
class="even separator:a3911568e7c340b3e496b0fd6cf94d80d inherit pub_methods_copyright__tools_1_1CopyrightParseOrder1">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_ac689c51aef76f1eb9e03f3613b2c4954"
class="odd memitem:ac689c51aef76f1eb9e03f3613b2c4954 inherit pub_methods_copyright__tools_1_1CopyrightParseOrder1">
<td class="memItemLeft" style="text-align: right;"
data-valign="top">str </td>
<td class="memItemRight" data-valign="bottom"><a
href="copyright__tools_1_1CopyrightParseOrder1#ac689c51aef76f1eb9e03f3613b2c4954"
class="el">build_new_copyright_msg</a> (self, int create_year, int
last_modify_year=None, bool add_start_end=False)</td>
</tr>
<tr
class="even memdesc:ac689c51aef76f1eb9e03f3613b2c4954 inherit pub_methods_copyright__tools_1_1CopyrightParseOrder1">
<td class="mdescLeft"> </td>
<td class="mdescRight">Generate a new copyright message for the input
years.<br />
</td>
</tr>
<tr
class="odd separator:ac689c51aef76f1eb9e03f3613b2c4954 inherit pub_methods_copyright__tools_1_1CopyrightParseOrder1">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr
class="even inherit_header pub_methods_copyright__tools_1_1CopyrightParse">
<td colspan="2"
onclick="javascript:toggleInherit(&#39;pub_methods_copyright__tools_1_1CopyrightParse&#39;)"><img
src="closed.png" alt="-" /> Public Member Functions inherited from <a
href="copyright__tools_1_1CopyrightParse"
class="el">copyright_maintenance_grocsoftware.copyright_tools.CopyrightParse</a></td>
</tr>
<tr id="r_a7a55631ff49806abdca25c9d3e4d2d81"
class="odd memitem:a7a55631ff49806abdca25c9d3e4d2d81 inherit pub_methods_copyright__tools_1_1CopyrightParse">
<td class="memItemLeft" style="text-align: right;"
data-valign="top">bool </td>
<td class="memItemRight" data-valign="bottom"><a
href="copyright__tools_1_1CopyrightParse#a7a55631ff49806abdca25c9d3e4d2d81"
class="el">is_copyright_text_valid</a> (self)</td>
</tr>
<tr
class="even memdesc:a7a55631ff49806abdca25c9d3e4d2d81 inherit pub_methods_copyright__tools_1_1CopyrightParse">
<td class="mdescLeft"> </td>
<td class="mdescRight">Determine if a previous parse was run and
valid.<br />
</td>
</tr>
<tr
class="odd separator:a7a55631ff49806abdca25c9d3e4d2d81 inherit pub_methods_copyright__tools_1_1CopyrightParse">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_aa920fe5cc63c3150011a54607ca616c5"
class="even memitem:aa920fe5cc63c3150011a54607ca616c5 inherit pub_methods_copyright__tools_1_1CopyrightParse">
<td class="memItemLeft" style="text-align: right;"
data-valign="top">str </td>
<td class="memItemRight" data-valign="bottom"><a
href="copyright__tools_1_1CopyrightParse#aa920fe5cc63c3150011a54607ca616c5"
class="el">get_copyright_text</a> (self)</td>
</tr>
<tr
class="odd memdesc:aa920fe5cc63c3150011a54607ca616c5 inherit pub_methods_copyright__tools_1_1CopyrightParse">
<td class="mdescLeft"> </td>
<td class="mdescRight">Get the last valid parsed copyright text.<br />
</td>
</tr>
<tr
class="even separator:aa920fe5cc63c3150011a54607ca616c5 inherit pub_methods_copyright__tools_1_1CopyrightParse">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_a3994e06c996d47e00901361ab7044a2d"
class="odd memitem:a3994e06c996d47e00901361ab7044a2d inherit pub_methods_copyright__tools_1_1CopyrightParse">
<td class="memItemLeft" style="text-align: right;"
data-valign="top">list </td>
<td class="memItemRight" data-valign="bottom"><a
href="copyright__tools_1_1CopyrightParse#a3994e06c996d47e00901361ab7044a2d"
class="el">get_copyright_dates</a> (self)</td>
</tr>
<tr
class="even memdesc:a3994e06c996d47e00901361ab7044a2d inherit pub_methods_copyright__tools_1_1CopyrightParse">
<td class="mdescLeft"> </td>
<td class="mdescRight">Get the last valid parsed copyright date
list.<br />
</td>
</tr>
<tr
class="odd separator:a3994e06c996d47e00901361ab7044a2d inherit pub_methods_copyright__tools_1_1CopyrightParse">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_ad9bda5adbbf852413a664f2164e6c8b3"
class="even memitem:ad9bda5adbbf852413a664f2164e6c8b3 inherit pub_methods_copyright__tools_1_1CopyrightParse">
<td class="memItemLeft" style="text-align: right;"
data-valign="top">bool </td>
<td class="memItemRight" data-valign="bottom"><a
href="copyright__tools_1_1CopyrightParse#ad9bda5adbbf852413a664f2164e6c8b3"
class="el">add_owner</a> (self, str new_owner)</td>
</tr>
<tr
class="odd memdesc:ad9bda5adbbf852413a664f2164e6c8b3 inherit pub_methods_copyright__tools_1_1CopyrightParse">
<td class="mdescLeft"> </td>
<td class="mdescRight">Add an owner to the ownership string.<br />
</td>
</tr>
<tr
class="even separator:ad9bda5adbbf852413a664f2164e6c8b3 inherit pub_methods_copyright__tools_1_1CopyrightParse">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_a9a4efd2febaaa90ce5809323f52c8f06"
class="odd memitem:a9a4efd2febaaa90ce5809323f52c8f06 inherit pub_methods_copyright__tools_1_1CopyrightParse">
<td class="memItemLeft" style="text-align: right;"
data-valign="top">bool </td>
<td class="memItemRight" data-valign="bottom"><a
href="copyright__tools_1_1CopyrightParse#a9a4efd2febaaa90ce5809323f52c8f06"
class="el">replace_owner</a> (self, str new_owner)</td>
</tr>
<tr
class="even memdesc:a9a4efd2febaaa90ce5809323f52c8f06 inherit pub_methods_copyright__tools_1_1CopyrightParse">
<td class="mdescLeft"> </td>
<td class="mdescRight">Replace the ownership string with a new ownership
string.<br />
</td>
</tr>
<tr
class="odd separator:a9a4efd2febaaa90ce5809323f52c8f06 inherit pub_methods_copyright__tools_1_1CopyrightParse">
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
<td colspan="2"><h2 id="static-public-attributes"
class="groupheader"><span id="pub-static-attribs"></span> Static Public
Attributes</h2></td>
</tr>
<tr id="r_abebf44b7dca60437538ea63ffe8f1fa7"
class="even memitem:abebf44b7dca60437538ea63ffe8f1fa7">
<td class="memItemLeft" style="text-align: right;"
data-valign="top"><span id="abebf44b7dca60437538ea63ffe8f1fa7"></span>
str </td>
<td class="memItemRight"
data-valign="bottom"><strong>defaultCopyrightMsgText</strong> =
"Copyright"</td>
</tr>
<tr class="odd memdesc:abebf44b7dca60437538ea63ffe8f1fa7">
<td class="mdescLeft"> </td>
<td class="mdescRight">Default copyright message text.<br />
</td>
</tr>
<tr class="even separator:abebf44b7dca60437538ea63ffe8f1fa7">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_a79972e2ab0470ee883173c40710d12da"
class="odd memitem:a79972e2ab0470ee883173c40710d12da">
<td class="memItemLeft" style="text-align: right;"
data-valign="top"><span id="a79972e2ab0470ee883173c40710d12da"></span>
str </td>
<td class="memItemRight"
data-valign="bottom"><strong>defaultCopyrightTagText</strong> =
"(c)"</td>
</tr>
<tr class="even memdesc:a79972e2ab0470ee883173c40710d12da">
<td class="mdescLeft"> </td>
<td class="mdescRight">Default copyright tag text.<br />
</td>
</tr>
<tr class="odd separator:a79972e2ab0470ee883173c40710d12da">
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
<td colspan="2"><h2 id="additional-inherited-members"
class="groupheader"><span id="inherited"></span> Additional Inherited
Members</h2></td>
</tr>
<tr
class="even inherit_header pub_attribs_copyright__tools_1_1CopyrightParseOrder1">
<td colspan="2"
onclick="javascript:toggleInherit(&#39;pub_attribs_copyright__tools_1_1CopyrightParseOrder1&#39;)"><img
src="closed.png" alt="-" /> Public Attributes inherited from <a
href="copyright__tools_1_1CopyrightParseOrder1"
class="el">copyright_maintenance_grocsoftware.copyright_tools.CopyrightParseOrder1</a></td>
</tr>
<tr id="r_aac4b7295cf0d36c174e7357b389786bd"
class="odd memitem:aac4b7295cf0d36c174e7357b389786bd inherit pub_attribs_copyright__tools_1_1CopyrightParseOrder1">
<td class="memItemLeft" style="text-align: right;"
data-valign="top"> </td>
<td class="memItemRight"
data-valign="bottom"><strong>copyright_text_msg</strong></td>
</tr>
<tr
class="even separator:aac4b7295cf0d36c174e7357b389786bd inherit pub_attribs_copyright__tools_1_1CopyrightParseOrder1">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_aab01799be980f967862f9e24ef2b50ac"
class="odd memitem:aab01799be980f967862f9e24ef2b50ac inherit pub_attribs_copyright__tools_1_1CopyrightParseOrder1">
<td class="memItemLeft" style="text-align: right;"
data-valign="top"> </td>
<td class="memItemRight"
data-valign="bottom"><strong>copyright_text_tag</strong></td>
</tr>
<tr
class="even separator:aab01799be980f967862f9e24ef2b50ac inherit pub_attribs_copyright__tools_1_1CopyrightParseOrder1">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr
class="odd inherit_header pub_attribs_copyright__tools_1_1CopyrightParse">
<td colspan="2"
onclick="javascript:toggleInherit(&#39;pub_attribs_copyright__tools_1_1CopyrightParse&#39;)"><img
src="closed.png" alt="-" /> Public Attributes inherited from <a
href="copyright__tools_1_1CopyrightParse"
class="el">copyright_maintenance_grocsoftware.copyright_tools.CopyrightParse</a></td>
</tr>
<tr id="r_a51afa4c3faffc56b82ab19392ad3fdee"
class="even memitem:a51afa4c3faffc56b82ab19392ad3fdee inherit pub_attribs_copyright__tools_1_1CopyrightParse">
<td class="memItemLeft" style="text-align: right;"
data-valign="top"> </td>
<td class="memItemRight"
data-valign="bottom"><strong>copyright_text</strong></td>
</tr>
<tr
class="odd memdesc:a51afa4c3faffc56b82ab19392ad3fdee inherit pub_attribs_copyright__tools_1_1CopyrightParse">
<td class="mdescLeft"> </td>
<td class="mdescRight">Actual text of the copyright message line.<br />
</td>
</tr>
<tr
class="even separator:a51afa4c3faffc56b82ab19392ad3fdee inherit pub_attribs_copyright__tools_1_1CopyrightParse">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_a80085c40be87dd3204d3ed9096d9298b"
class="odd memitem:a80085c40be87dd3204d3ed9096d9298b inherit pub_attribs_copyright__tools_1_1CopyrightParse">
<td class="memItemLeft" style="text-align: right;"
data-valign="top"> </td>
<td class="memItemRight"
data-valign="bottom"><strong>copyright_regx_msg</strong></td>
</tr>
<tr
class="even memdesc:a80085c40be87dd3204d3ed9096d9298b inherit pub_attribs_copyright__tools_1_1CopyrightParse">
<td class="mdescLeft"> </td>
<td class="mdescRight">Regex expression for the copyright part of the
copyright string.<br />
</td>
</tr>
<tr
class="odd separator:a80085c40be87dd3204d3ed9096d9298b inherit pub_attribs_copyright__tools_1_1CopyrightParse">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_ae769da7ac1332d9b614aedac334e5238"
class="even memitem:ae769da7ac1332d9b614aedac334e5238 inherit pub_attribs_copyright__tools_1_1CopyrightParse">
<td class="memItemLeft" style="text-align: right;"
data-valign="top"> </td>
<td class="memItemRight"
data-valign="bottom"><strong>copyright_regx_tag</strong></td>
</tr>
<tr
class="odd memdesc:ae769da7ac1332d9b614aedac334e5238 inherit pub_attribs_copyright__tools_1_1CopyrightParse">
<td class="mdescLeft"> </td>
<td class="mdescRight">Regex expression for the copyright tag of the
copyright string.<br />
</td>
</tr>
<tr
class="even separator:ae769da7ac1332d9b614aedac334e5238 inherit pub_attribs_copyright__tools_1_1CopyrightParse">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_a37c0d3e1135b53a75a0deab6aa07f33a"
class="odd memitem:a37c0d3e1135b53a75a0deab6aa07f33a inherit pub_attribs_copyright__tools_1_1CopyrightParse">
<td class="memItemLeft" style="text-align: right;"
data-valign="top"> </td>
<td class="memItemRight"
data-valign="bottom"><strong>copyright_regx_year</strong></td>
</tr>
<tr
class="even memdesc:a37c0d3e1135b53a75a0deab6aa07f33a inherit pub_attribs_copyright__tools_1_1CopyrightParse">
<td class="mdescLeft"> </td>
<td class="mdescRight">Regex expression for the copyright year(s) of the
copyright string.<br />
</td>
</tr>
<tr
class="odd separator:a37c0d3e1135b53a75a0deab6aa07f33a inherit pub_attribs_copyright__tools_1_1CopyrightParse">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_a17746c55dafa6c2e155a6e91d6bee88f"
class="even memitem:a17746c55dafa6c2e155a6e91d6bee88f inherit pub_attribs_copyright__tools_1_1CopyrightParse">
<td class="memItemLeft" style="text-align: right;"
data-valign="top"> </td>
<td class="memItemRight"
data-valign="bottom"><strong>copyright_regx_owner</strong></td>
</tr>
<tr
class="odd memdesc:a17746c55dafa6c2e155a6e91d6bee88f inherit pub_attribs_copyright__tools_1_1CopyrightParse">
<td class="mdescLeft"> </td>
<td class="mdescRight">Regex expression for the copyright owner text of
the copyright string.<br />
</td>
</tr>
<tr
class="even separator:a17746c55dafa6c2e155a6e91d6bee88f inherit pub_attribs_copyright__tools_1_1CopyrightParse">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_af4307df9fd5c090fca7c1a7e0dcd336f"
class="odd memitem:af4307df9fd5c090fca7c1a7e0dcd336f inherit pub_attribs_copyright__tools_1_1CopyrightParse">
<td class="memItemLeft" style="text-align: right;"
data-valign="top"> </td>
<td class="memItemRight" data-valign="bottom"><a
href="copyright__tools_1_1CopyrightParse#af4307df9fd5c090fca7c1a7e0dcd336f"
class="el">copyright_text_valid</a></td>
</tr>
<tr
class="even memdesc:af4307df9fd5c090fca7c1a7e0dcd336f inherit pub_attribs_copyright__tools_1_1CopyrightParse">
<td class="mdescLeft"> </td>
<td class="mdescRight">Copyright message valid flag.<br />
</td>
</tr>
<tr
class="odd separator:af4307df9fd5c090fca7c1a7e0dcd336f inherit pub_attribs_copyright__tools_1_1CopyrightParse">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_a6cb873da276ec874efdced780c888de8"
class="even memitem:a6cb873da276ec874efdced780c888de8 inherit pub_attribs_copyright__tools_1_1CopyrightParse">
<td class="memItemLeft" style="text-align: right;"
data-valign="top"> </td>
<td class="memItemRight"
data-valign="bottom"><strong>copyright_text_start</strong></td>
</tr>
<tr
class="odd memdesc:a6cb873da276ec874efdced780c888de8 inherit pub_attribs_copyright__tools_1_1CopyrightParse">
<td class="mdescLeft"> </td>
<td class="mdescRight">Any text preceeding the valid copyright
string.<br />
</td>
</tr>
<tr
class="even separator:a6cb873da276ec874efdced780c888de8 inherit pub_attribs_copyright__tools_1_1CopyrightParse">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_a3ab002995ff75d82daf9c680c76ad5c7"
class="odd memitem:a3ab002995ff75d82daf9c680c76ad5c7 inherit pub_attribs_copyright__tools_1_1CopyrightParse">
<td class="memItemLeft" style="text-align: right;"
data-valign="top"> </td>
<td class="memItemRight"
data-valign="bottom"><strong>copyright_text_eol</strong></td>
</tr>
<tr
class="even memdesc:a3ab002995ff75d82daf9c680c76ad5c7 inherit pub_attribs_copyright__tools_1_1CopyrightParse">
<td class="mdescLeft"> </td>
<td class="mdescRight">Any non-white text following the valid copyright
string.<br />
</td>
</tr>
<tr
class="odd separator:a3ab002995ff75d82daf9c680c76ad5c7 inherit pub_attribs_copyright__tools_1_1CopyrightParse">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_af8dc0981b494d415aade6fed9f709082"
class="even memitem:af8dc0981b494d415aade6fed9f709082 inherit pub_attribs_copyright__tools_1_1CopyrightParse">
<td class="memItemLeft" style="text-align: right;"
data-valign="top"> </td>
<td class="memItemRight"
data-valign="bottom"><strong>copyright_text_msg</strong></td>
</tr>
<tr
class="odd memdesc:af8dc0981b494d415aade6fed9f709082 inherit pub_attribs_copyright__tools_1_1CopyrightParse">
<td class="mdescLeft"> </td>
<td class="mdescRight">Text from the input copyright string that matched
the self.copyright_regx_msg criteria.<br />
</td>
</tr>
<tr
class="even separator:af8dc0981b494d415aade6fed9f709082 inherit pub_attribs_copyright__tools_1_1CopyrightParse">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_a94712a7f9fb1fb65876817c8f5f35c46"
class="odd memitem:a94712a7f9fb1fb65876817c8f5f35c46 inherit pub_attribs_copyright__tools_1_1CopyrightParse">
<td class="memItemLeft" style="text-align: right;"
data-valign="top"> </td>
<td class="memItemRight"
data-valign="bottom"><strong>copyright_text_tag</strong></td>
</tr>
<tr
class="even memdesc:a94712a7f9fb1fb65876817c8f5f35c46 inherit pub_attribs_copyright__tools_1_1CopyrightParse">
<td class="mdescLeft"> </td>
<td class="mdescRight">Text from the input copyright string that matched
the self.copyright_regx_tag criteria.<br />
</td>
</tr>
<tr
class="odd separator:a94712a7f9fb1fb65876817c8f5f35c46 inherit pub_attribs_copyright__tools_1_1CopyrightParse">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_ac4a4b30606f62db2163c412e3ac93f2d"
class="even memitem:ac4a4b30606f62db2163c412e3ac93f2d inherit pub_attribs_copyright__tools_1_1CopyrightParse">
<td class="memItemLeft" style="text-align: right;"
data-valign="top"> </td>
<td class="memItemRight"
data-valign="bottom"><strong>copyright_text_owner</strong></td>
</tr>
<tr
class="odd memdesc:ac4a4b30606f62db2163c412e3ac93f2d inherit pub_attribs_copyright__tools_1_1CopyrightParse">
<td class="mdescLeft"> </td>
<td class="mdescRight">Text from the input copyright string that matched
the self.copyright_regx_owner criteria.<br />
</td>
</tr>
<tr
class="even separator:ac4a4b30606f62db2163c412e3ac93f2d inherit pub_attribs_copyright__tools_1_1CopyrightParse">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_a3b42f9e6dfc4a70a703388bc85f44c41"
class="odd memitem:a3b42f9e6dfc4a70a703388bc85f44c41 inherit pub_attribs_copyright__tools_1_1CopyrightParse">
<td class="memItemLeft" style="text-align: right;"
data-valign="top"> </td>
<td class="memItemRight"
data-valign="bottom"><strong>copyright_year_list</strong></td>
</tr>
<tr
class="even memdesc:a3b42f9e6dfc4a70a703388bc85f44c41 inherit pub_attribs_copyright__tools_1_1CopyrightParse">
<td class="mdescLeft"> </td>
<td class="mdescRight">List of years from the input copyright string
that matched the self.copyright_regx_year criteria.<br />
</td>
</tr>
<tr
class="odd separator:a3b42f9e6dfc4a70a703388bc85f44c41 inherit pub_attribs_copyright__tools_1_1CopyrightParse">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr
class="even inherit_header pro_methods_copyright__tools_1_1CopyrightParseOrder1">
<td colspan="2"
onclick="javascript:toggleInherit(&#39;pro_methods_copyright__tools_1_1CopyrightParseOrder1&#39;)"><img
src="closed.png" alt="-" /> Protected Member Functions inherited from <a
href="copyright__tools_1_1CopyrightParseOrder1"
class="el">copyright_maintenance_grocsoftware.copyright_tools.CopyrightParseOrder1</a></td>
</tr>
<tr id="r_a14349364e0e658b1c42cdf55c0e492ce"
class="odd memitem:a14349364e0e658b1c42cdf55c0e492ce inherit pro_methods_copyright__tools_1_1CopyrightParseOrder1">
<td class="memItemLeft" style="text-align: right;"
data-valign="top">str </td>
<td class="memItemRight" data-valign="bottom"><a
href="copyright__tools_1_1CopyrightParseOrder1#a14349364e0e658b1c42cdf55c0e492ce"
class="el">_create_copyright_msg</a> (self, str owner, str
copyright_msg_text, str copyright_tag_text, int create_year, int
last_modify_year=None)</td>
</tr>
<tr
class="even memdesc:a14349364e0e658b1c42cdf55c0e492ce inherit pro_methods_copyright__tools_1_1CopyrightParseOrder1">
<td class="mdescLeft"> </td>
<td class="mdescRight">Generate a new multiple year copyright message
for the input creation year with the parsed copyright message, tag and
owner.<br />
</td>
</tr>
<tr
class="odd separator:a14349364e0e658b1c42cdf55c0e492ce inherit pro_methods_copyright__tools_1_1CopyrightParseOrder1">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr
class="even inherit_header pro_methods_copyright__tools_1_1CopyrightParse">
<td colspan="2"
onclick="javascript:toggleInherit(&#39;pro_methods_copyright__tools_1_1CopyrightParse&#39;)"><img
src="closed.png" alt="-" /> Protected Member Functions inherited from <a
href="copyright__tools_1_1CopyrightParse"
class="el">copyright_maintenance_grocsoftware.copyright_tools.CopyrightParse</a></td>
</tr>
<tr id="r_a485b74936641d568baa50d4fbfdb8511"
class="odd memitem:a485b74936641d568baa50d4fbfdb8511 inherit pro_methods_copyright__tools_1_1CopyrightParse">
<td class="memItemLeft" style="text-align: right;" data-valign="top"><a
href="copyright__tools_1_1SubTextMarker"
class="el">SubTextMarker</a> </td>
<td class="memItemRight" data-valign="bottom"><a
href="copyright__tools_1_1CopyrightParse#a485b74936641d568baa50d4fbfdb8511"
class="el">_parse_eol_string</a> (self, str test_string, int
base_index=0)</td>
</tr>
<tr
class="even memdesc:a485b74936641d568baa50d4fbfdb8511 inherit pro_methods_copyright__tools_1_1CopyrightParse">
<td class="mdescLeft"> </td>
<td class="mdescRight">Parse the EOL text string out of the message
substring.<br />
</td>
</tr>
<tr
class="odd separator:a485b74936641d568baa50d4fbfdb8511 inherit pro_methods_copyright__tools_1_1CopyrightParse">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_a71205c6e5298a2f1752b54276749b2f5"
class="even memitem:a71205c6e5298a2f1752b54276749b2f5 inherit pro_methods_copyright__tools_1_1CopyrightParse">
<td class="memItemLeft" style="text-align: right;" data-valign="top"><a
href="copyright__tools_1_1SubTextMarker"
class="el">SubTextMarker</a> </td>
<td class="memItemRight" data-valign="bottom"><a
href="copyright__tools_1_1CopyrightParse#a71205c6e5298a2f1752b54276749b2f5"
class="el">_parse_owner_string</a> (self, str test_string, int
base_index=0)</td>
</tr>
<tr
class="odd memdesc:a71205c6e5298a2f1752b54276749b2f5 inherit pro_methods_copyright__tools_1_1CopyrightParse">
<td class="mdescLeft"> </td>
<td class="mdescRight">Parse the owner string out of the message
substring.<br />
</td>
</tr>
<tr
class="even separator:a71205c6e5298a2f1752b54276749b2f5 inherit pro_methods_copyright__tools_1_1CopyrightParse">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_afa85380d3f5ef0bc0e5c6fa6894496c4"
class="odd memitem:afa85380d3f5ef0bc0e5c6fa6894496c4 inherit pro_methods_copyright__tools_1_1CopyrightParse">
<td class="memItemLeft" style="text-align: right;" data-valign="top"><a
href="copyright__tools_1_1CopyrightYearsList"
class="el">CopyrightYearsList</a> </td>
<td class="memItemRight" data-valign="bottom"><a
href="copyright__tools_1_1CopyrightParse#afa85380d3f5ef0bc0e5c6fa6894496c4"
class="el">_parse_years</a> (self, str current_msg)</td>
</tr>
<tr
class="even memdesc:afa85380d3f5ef0bc0e5c6fa6894496c4 inherit pro_methods_copyright__tools_1_1CopyrightParse">
<td class="mdescLeft"> </td>
<td class="mdescRight">Parse the dates from the input string.<br />
</td>
</tr>
<tr
class="odd separator:afa85380d3f5ef0bc0e5c6fa6894496c4 inherit pro_methods_copyright__tools_1_1CopyrightParse">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_a83ee410317e3b04e42666a3eb66055ee"
class="even memitem:a83ee410317e3b04e42666a3eb66055ee inherit pro_methods_copyright__tools_1_1CopyrightParse">
<td class="memItemLeft" style="text-align: right;"
data-valign="top">tuple </td>
<td class="memItemRight" data-valign="bottom"><a
href="copyright__tools_1_1CopyrightParse#a83ee410317e3b04e42666a3eb66055ee"
class="el">_parse_copyright_components</a> (self, str current_msg)</td>
</tr>
<tr
class="odd memdesc:a83ee410317e3b04e42666a3eb66055ee inherit pro_methods_copyright__tools_1_1CopyrightParse">
<td class="mdescLeft"> </td>
<td class="mdescRight">Parse the copyright line into it's
components.<br />
</td>
</tr>
<tr
class="even separator:a83ee410317e3b04e42666a3eb66055ee inherit pro_methods_copyright__tools_1_1CopyrightParse">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_aceea5aefd79378d184f4c63d85c8792b"
class="odd memitem:aceea5aefd79378d184f4c63d85c8792b inherit pro_methods_copyright__tools_1_1CopyrightParse">
<td class="memItemLeft" style="text-align: right;"
data-valign="top">bool </td>
<td class="memItemRight" data-valign="bottom"><a
href="copyright__tools_1_1CopyrightParse#aceea5aefd79378d184f4c63d85c8792b"
class="el">_check_components</a> (self, re.Match msg_marker, re.Match
tag_marker, <a
href="copyright__tools_1_1CopyrightYearsList"
class="el">CopyrightYearsList</a> year_list, <a
href="copyright__tools_1_1SubTextMarker"
class="el">SubTextMarker</a> owner)</td>
</tr>
<tr
class="even memdesc:aceea5aefd79378d184f4c63d85c8792b inherit pro_methods_copyright__tools_1_1CopyrightParse">
<td class="mdescLeft"> </td>
<td class="mdescRight">Determine if the current line matches the
copyright search criteria.<br />
</td>
</tr>
<tr
class="odd separator:aceea5aefd79378d184f4c63d85c8792b inherit pro_methods_copyright__tools_1_1CopyrightParse">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_a1674d27143027ba706731fe228a60709"
class="even memitem:a1674d27143027ba706731fe228a60709 inherit pro_methods_copyright__tools_1_1CopyrightParse">
<td class="memItemLeft" style="text-align: right;"
data-valign="top"> </td>
<td class="memItemRight" data-valign="bottom"><a
href="copyright__tools_1_1CopyrightParse#a1674d27143027ba706731fe228a60709"
class="el">_set_parsed_copyright_data</a> (self, str current_msg,
re.Match msg_marker, re.Match tag_marker, <a
href="copyright__tools_1_1CopyrightYearsList"
class="el">CopyrightYearsList</a> year_list, <a
href="copyright__tools_1_1SubTextMarker"
class="el">SubTextMarker</a> owner, str sol_text, <a
href="copyright__tools_1_1SubTextMarker"
class="el">SubTextMarker</a> eol_marker)</td>
</tr>
<tr
class="odd memdesc:a1674d27143027ba706731fe228a60709 inherit pro_methods_copyright__tools_1_1CopyrightParse">
<td class="mdescLeft"> </td>
<td class="mdescRight">Set the parsed copyright data elements.<br />
</td>
</tr>
<tr
class="even separator:a1674d27143027ba706731fe228a60709 inherit pro_methods_copyright__tools_1_1CopyrightParse">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_ad217cd499f11633d88b112386ae0fa4e"
class="odd memitem:ad217cd499f11633d88b112386ae0fa4e inherit pro_methods_copyright__tools_1_1CopyrightParse">
<td class="memItemLeft" style="text-align: right;"
data-valign="top">str </td>
<td class="memItemRight" data-valign="bottom"><a
href="copyright__tools_1_1CopyrightParse#ad217cd499f11633d88b112386ae0fa4e"
class="el">_add_eol_text</a> (self, str new_copyright_msg)</td>
</tr>
<tr
class="even memdesc:ad217cd499f11633d88b112386ae0fa4e inherit pro_methods_copyright__tools_1_1CopyrightParse">
<td class="mdescLeft"> </td>
<td class="mdescRight">Append the EOL text to the new copyright
message.<br />
</td>
</tr>
<tr
class="odd separator:ad217cd499f11633d88b112386ae0fa4e inherit pro_methods_copyright__tools_1_1CopyrightParse">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_a11fdf5426e992e44861dceb5fb8b03d8"
class="even memitem:a11fdf5426e992e44861dceb5fb8b03d8 inherit pro_methods_copyright__tools_1_1CopyrightParse">
<td class="memItemLeft" style="text-align: right;"
data-valign="top">str </td>
<td class="memItemRight" data-valign="bottom"><a
href="copyright__tools_1_1CopyrightParse#a11fdf5426e992e44861dceb5fb8b03d8"
class="el">_build_copyright_year_string</a> (self, int create_year, int
last_modify_year=None)</td>
</tr>
<tr
class="odd memdesc:a11fdf5426e992e44861dceb5fb8b03d8 inherit pro_methods_copyright__tools_1_1CopyrightParse">
<td class="mdescLeft"> </td>
<td class="mdescRight">Build the proper copyright year string.<br />
</td>
</tr>
<tr
class="even separator:a11fdf5426e992e44861dceb5fb8b03d8 inherit pro_methods_copyright__tools_1_1CopyrightParse">
<td colspan="2" class="memSeparator"> </td>
</tr>
</tbody>
</table>

<span id="details"></span>

## Detailed Description

English copyright parsing and new message class.

Utility class used to parse the existing copyright message into it's
component parts and generate a new copyright message if the copyright
years change.

## Constructor & Destructor Documentation

<span id="a93814114a047fd8b96dac0e85fbf3dbe"></span>

## <span class="permalink">[◆ ](#a93814114a047fd8b96dac0e85fbf3dbe)</span>\_\_init\_\_()

<table class="memname">
<tbody>
<tr class="odd">
<td
class="memname">copyright_maintenance_grocsoftware.copyright_tools.CopyrightParseEnglish.__init__</td>
<td>(</td>
<td class="paramtype"> </td>
<td class="paramname"><em>self</em>,</td>
</tr>
<tr class="even">
<td class="paramkey"></td>
<td></td>
<td class="paramtype"> </td>
<td class="paramname"><em>copyright_search_msg</em> =
<code>r'Copyright|COPYRIGHT|copyright'</code>,</td>
</tr>
<tr class="odd">
<td class="paramkey"></td>
<td></td>
<td class="paramtype"> </td>
<td class="paramname"><em>copyright_search_tag</em> =
<code>r'\([cC]\)'</code>,</td>
</tr>
<tr class="even">
<td class="paramkey"></td>
<td></td>
<td class="paramtype"> </td>
<td class="paramname"><em>copyright_search_date</em> =
<code>r'(\d{4})'</code>,</td>
</tr>
<tr class="odd">
<td class="paramkey"></td>
<td></td>
<td class="paramtype"> </td>
<td class="paramname"><em>copyright_owner_spec</em> =
<code>r'[a-zA-Z0-9,\./\- @]'</code>,</td>
</tr>
<tr class="even">
<td class="paramkey"></td>
<td></td>
<td class="paramtype"> </td>
<td class="paramname"><em>use_unicode</em> = <code>False</code> </td>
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
<td class="paramname">copyright_search_msg</td>
<td>(string): Regular expresssion string used to identify the copyright
word from the input copyright message string</td>
</tr>
<tr class="even">
<td class="paramname">copyright_search_tag</td>
<td>(string): Regular expresssion string used to identify the copyright
tag marker from the input copyright message string</td>
</tr>
<tr class="odd">
<td class="paramname">copyright_search_date</td>
<td>(string): Regular expresssion string used to parse the date vaule(s)
from the input copyright message string</td>
</tr>
<tr class="even">
<td class="paramname">copyright_owner_spec</td>
<td>(string): Regular expresssion containing the allowed owner
characters</td>
</tr>
<tr class="odd">
<td class="paramname">use_unicode</td>
<td>(bool): Set to true if unicode matching is required. Default is
ASCII only processing</td>
</tr>
</tbody>
</table>

Reimplemented from <a
href="copyright__tools_1_1CopyrightParse#a1b26b86f222ecbeb562e4b32902ea05c"
class="el">copyright_maintenance_grocsoftware.copyright_tools.CopyrightParse</a>.

## Member Function Documentation

<span id="a3c3e91b883c0054fd058f2e06e25f727"></span>

## <span class="permalink">[◆ ](#a3c3e91b883c0054fd058f2e06e25f727)</span>create\_copyright\_msg()

<table class="memname">
<tbody>
<tr class="odd">
<td
class="memname">copyright_maintenance_grocsoftware.copyright_tools.CopyrightParseEnglish.create_copyright_msg</td>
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
</table>

Generate a new multiple year copyright message for the input creation
year with the parsed copyright message, tag and owner.

Parameters  
<table class="params">
<tbody>
<tr class="odd">
<td class="paramname">owner</td>
<td>(string): Owner string to use</td>
</tr>
<tr class="even">
<td class="paramname">create_year</td>
<td>(integer): File creation date</td>
</tr>
<tr class="odd">
<td class="paramname">last_modify_year</td>
<td>(integer): File last modification date</td>
</tr>
</tbody>
</table>

<!-- -->

Returns  
string : New copyright message

------------------------------------------------------------------------

The documentation for this class was generated from the following file:

-   src/copyright\_maintenance\_grocsoftware/**copyright\_tools.py**

------------------------------------------------------------------------

<span class="small">Generated
by [<img src="doxygen.svg" class="footer" width="104" height="31"
alt="doxygen" />](https://www.doxygen.org/index) 1.9.8</span>
