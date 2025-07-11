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
-   **copyright\_generator**
-   <a
    href="CopyrightGenerator"
    class="el">CopyrightGenerator</a>

[Public Member Functions](#pub-methods) | [Public
Attributes](#pub-attribs) | [Protected Member Functions](#pro-methods) |
[Static Protected Member Functions](#pro-static-methods) | [List of all
members](CopyrightGenerator-members)

copyright\_maintenance\_grocsoftware.copyright\_generator.CopyrightGenerator
Class Reference

Copyright message generator.
[More...](CopyrightGenerator#details)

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
<tr id="r_a81bf19aabd139d224d0e5caefde31dae"
class="even memitem:a81bf19aabd139d224d0e5caefde31dae">
<td class="memItemLeft" style="text-align: right;"
data-valign="top"><span id="a81bf19aabd139d224d0e5caefde31dae"></span>
 </td>
<td class="memItemRight" data-valign="bottom"><strong>__init__</strong>
(self, <a
href="CopyrightGenerator#a321a0c26ddc10802d922a539396d937f"
class="el">parser</a>=None)</td>
</tr>
<tr class="odd memdesc:a81bf19aabd139d224d0e5caefde31dae">
<td class="mdescLeft"> </td>
<td class="mdescRight">Constructor.<br />
</td>
</tr>
<tr class="even separator:a81bf19aabd139d224d0e5caefde31dae">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_a8858b4fd8e41314ca845531b7b854b0f"
class="odd memitem:a8858b4fd8e41314ca845531b7b854b0f">
<td class="memItemLeft" style="text-align: right;"
data-valign="top">tuple </td>
<td class="memItemRight" data-valign="bottom"><a
href="CopyrightGenerator#a8858b4fd8e41314ca845531b7b854b0f"
class="el">get_new_copyright_msg</a> (self, int create_year, int
last_modify_year=None)</td>
</tr>
<tr class="even memdesc:a8858b4fd8e41314ca845531b7b854b0f">
<td class="mdescLeft"> </td>
<td class="mdescRight">Determine if a new copyright message is required
and return if message changed and the new copyright message.<br />
</td>
</tr>
<tr class="odd separator:a8858b4fd8e41314ca845531b7b854b0f">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_a9d0859544cad7398c8e61496433a77a4"
class="even memitem:a9d0859544cad7398c8e61496433a77a4">
<td class="memItemLeft" style="text-align: right;"
data-valign="top">tuple </td>
<td class="memItemRight" data-valign="bottom"><a
href="CopyrightGenerator#a9d0859544cad7398c8e61496433a77a4"
class="el">create_copyright_transition</a> (self, int create_year, int
transition_year, int last_modify_year, str new_owner)</td>
</tr>
<tr class="odd memdesc:a9d0859544cad7398c8e61496433a77a4">
<td class="mdescLeft"> </td>
<td class="mdescRight">Modify the old copyright message to end with the
transition year input and create a new copyright message with the
transition year and new owner.<br />
</td>
</tr>
<tr class="even separator:a9d0859544cad7398c8e61496433a77a4">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_a6d647b56d7b0c130fd308411edb08afa"
class="odd memitem:a6d647b56d7b0c130fd308411edb08afa">
<td class="memItemLeft" style="text-align: right;"
data-valign="top">tuple </td>
<td class="memItemRight" data-valign="bottom"><a
href="CopyrightGenerator#a6d647b56d7b0c130fd308411edb08afa"
class="el">add_copyright_owner</a> (self, int create_year, int
last_modify_year, str new_owner)</td>
</tr>
<tr class="even memdesc:a6d647b56d7b0c130fd308411edb08afa">
<td class="mdescLeft"> </td>
<td class="mdescRight">Modify the old copyright message to end with the
transition year input and create a new copyright message with the
transition year and new owner.<br />
</td>
</tr>
<tr class="odd separator:a6d647b56d7b0c130fd308411edb08afa">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_a3b57d9cb8e7881f61f6bd8f2a67fa86b"
class="even memitem:a3b57d9cb8e7881f61f6bd8f2a67fa86b">
<td class="memItemLeft" style="text-align: right;"
data-valign="top">str </td>
<td class="memItemRight" data-valign="bottom"><a
href="CopyrightGenerator#a3b57d9cb8e7881f61f6bd8f2a67fa86b"
class="el">create_new_copyright</a> (self, str owner, int create_year,
int last_modify_year=None)</td>
</tr>
<tr class="odd memdesc:a3b57d9cb8e7881f61f6bd8f2a67fa86b">
<td class="mdescLeft"> </td>
<td class="mdescRight">Create a new copyright message from
scratch.<br />
</td>
</tr>
<tr class="even separator:a3b57d9cb8e7881f61f6bd8f2a67fa86b">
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
<tr id="r_a321a0c26ddc10802d922a539396d937f"
class="even memitem:a321a0c26ddc10802d922a539396d937f">
<td class="memItemLeft" style="text-align: right;"
data-valign="top"><span id="a321a0c26ddc10802d922a539396d937f"></span>
 </td>
<td class="memItemRight"
data-valign="bottom"><strong>parser</strong></td>
</tr>
<tr class="odd memdesc:a321a0c26ddc10802d922a539396d937f">
<td class="mdescLeft"> </td>
<td class="mdescRight">Copyright parser object for parsed data, default
copyright text and order specification.<br />
</td>
</tr>
<tr class="even separator:a321a0c26ddc10802d922a539396d937f">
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
<tr id="r_aa370e62539c856256d561021baceac75"
class="even memitem:aa370e62539c856256d561021baceac75">
<td class="memItemLeft" style="text-align: right;"
data-valign="top">tuple </td>
<td class="memItemRight" data-valign="bottom"><a
href="CopyrightGenerator#aa370e62539c856256d561021baceac75"
class="el">_get_new_copyright_msg</a> (self, int create_year, int
last_modify_year=None)</td>
</tr>
<tr class="odd memdesc:aa370e62539c856256d561021baceac75">
<td class="mdescLeft"> </td>
<td class="mdescRight">Determine if a new copyright message is required
and return if message changed and the new copyright message.<br />
</td>
</tr>
<tr class="even separator:aa370e62539c856256d561021baceac75">
<td colspan="2" class="memSeparator"> </td>
</tr>
<tr id="r_a9cc15b1617e72dd5c72ea0bc33235ae4"
class="odd memitem:a9cc15b1617e72dd5c72ea0bc33235ae4">
<td class="memItemLeft" style="text-align: right;"
data-valign="top">tuple </td>
<td class="memItemRight" data-valign="bottom"><a
href="CopyrightGenerator#a9cc15b1617e72dd5c72ea0bc33235ae4"
class="el">_get_default_copyright_msg</a> (self, int create_year, int
last_modify_year=None)</td>
</tr>
<tr class="even memdesc:a9cc15b1617e72dd5c72ea0bc33235ae4">
<td class="mdescLeft"> </td>
<td class="mdescRight">Generate a new multiyear copyright message using
default values.<br />
</td>
</tr>
<tr class="odd separator:a9cc15b1617e72dd5c72ea0bc33235ae4">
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
<td colspan="2"><h2 id="static-protected-member-functions"
class="groupheader"><span id="pro-static-methods"></span> Static
Protected Member Functions</h2></td>
</tr>
<tr id="r_a369e7dc9ed1b18610e3adf5df37012cd"
class="even memitem:a369e7dc9ed1b18610e3adf5df37012cd">
<td class="memItemLeft" style="text-align: right;"
data-valign="top">bool </td>
<td class="memItemRight" data-valign="bottom"><a
href="CopyrightGenerator#a369e7dc9ed1b18610e3adf5df37012cd"
class="el">_is_multi_year</a> (int create_year, int
last_modify_year=None)</td>
</tr>
<tr class="odd memdesc:a369e7dc9ed1b18610e3adf5df37012cd">
<td class="mdescLeft"> </td>
<td class="mdescRight">Determine if this is a multi or single year
message.<br />
</td>
</tr>
<tr class="even separator:a369e7dc9ed1b18610e3adf5df37012cd">
<td colspan="2" class="memSeparator"> </td>
</tr>
</tbody>
</table>

<span id="details"></span>

## Detailed Description

Copyright message generator.

This class is used to generate new copyright message values based on a
previously parsed copyright message and new dates or completely new
copyright messages if a previously parsed message is unavailable.

## Member Function Documentation

<span id="a9cc15b1617e72dd5c72ea0bc33235ae4"></span>

## <span class="permalink">[◆ ](#a9cc15b1617e72dd5c72ea0bc33235ae4)</span>\_get\_default\_copyright\_msg()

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
copyright_maintenance_grocsoftware.copyright_generator.CopyrightGenerator._get_default_copyright_msg</td>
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

Generate a new multiyear copyright message using default values.

Parameters  
<table class="params">
<tbody>
<tr class="odd">
<td class="paramname">create_year</td>
<td>(integer): File creation date</td>
</tr>
<tr class="even">
<td class="paramname">last_modify_year</td>
<td>(integer): Last modification date of the file</td>
</tr>
</tbody>
</table>

<!-- -->

Returns  
bool: True is the copyright dates changed, else false

string : New or old copyright message

<span id="aa370e62539c856256d561021baceac75"></span>

## <span class="permalink">[◆ ](#aa370e62539c856256d561021baceac75)</span>\_get\_new\_copyright\_msg()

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
copyright_maintenance_grocsoftware.copyright_generator.CopyrightGenerator._get_new_copyright_msg</td>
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

Determine if a new copyright message is required and return if message
changed and the new copyright message.

Parameters  
<table class="params">
<tbody>
<tr class="odd">
<td class="paramname">create_year</td>
<td>(integer): File creation date</td>
</tr>
<tr class="even">
<td class="paramname">last_modify_year</td>
<td>(integer): Last modification date of the file</td>
</tr>
</tbody>
</table>

<!-- -->

Returns  
bool: True is the copyright dates changed, else false

string : New or old copyright message

<span id="a369e7dc9ed1b18610e3adf5df37012cd"></span>

## <span class="permalink">[◆ ](#a369e7dc9ed1b18610e3adf5df37012cd)</span>\_is\_multi\_year()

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
copyright_maintenance_grocsoftware.copyright_generator.CopyrightGenerator._is_multi_year</td>
<td>(</td>
<td class="paramtype">int </td>
<td class="paramname"><em>create_year</em>,</td>
</tr>
<tr class="even">
<td class="paramkey"></td>
<td></td>
<td class="paramtype">int </td>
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
class="mlabel">static</span><span
class="mlabel">protected</span></span></td>
</tr>
</tbody>
</table>

Determine if this is a multi or single year message.

Parameters  
<table class="params">
<tbody>
<tr class="odd">
<td class="paramname">create_year</td>
<td>(integer): File creation date</td>
</tr>
<tr class="even">
<td class="paramname">last_modify_year</td>
<td>(integer): Last modification date of the file or None</td>
</tr>
</tbody>
</table>

<!-- -->

Returns  
bool - True if last\_modify\_year is not None and last\_modify\_year !=
create\_year

<span id="a6d647b56d7b0c130fd308411edb08afa"></span>

## <span class="permalink">[◆ ](#a6d647b56d7b0c130fd308411edb08afa)</span>add\_copyright\_owner()

<table class="memname">
<tbody>
<tr class="odd">
<td class="memname">tuple
copyright_maintenance_grocsoftware.copyright_generator.CopyrightGenerator.add_copyright_owner</td>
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
<td class="paramtype">int </td>
<td class="paramname"><em>last_modify_year</em>,</td>
</tr>
<tr class="even">
<td class="paramkey"></td>
<td></td>
<td class="paramtype">str </td>
<td class="paramname"><em>new_owner</em> </td>
</tr>
<tr class="odd">
<td></td>
<td>)</td>
<td></td>
<td></td>
</tr>
</tbody>
</table>

Modify the old copyright message to end with the transition year input
and create a new copyright message with the transition year and new
owner.

Parameters  
<table class="params">
<tbody>
<tr class="odd">
<td class="paramname">create_year</td>
<td>(integer): File creation date</td>
</tr>
<tr class="even">
<td class="paramname">last_modify_year</td>
<td>(integer): Last modification date of the file</td>
</tr>
<tr class="odd">
<td class="paramname">new_owner</td>
<td>(string): Owner for the new message</td>
</tr>
</tbody>
</table>

<!-- -->

Returns  
bool: True is the copyright dates changed, else false

string : New owner copyright message

<span id="a9d0859544cad7398c8e61496433a77a4"></span>

## <span class="permalink">[◆ ](#a9d0859544cad7398c8e61496433a77a4)</span>create\_copyright\_transition()

<table class="memname">
<tbody>
<tr class="odd">
<td class="memname">tuple
copyright_maintenance_grocsoftware.copyright_generator.CopyrightGenerator.create_copyright_transition</td>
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
<td class="paramtype">int </td>
<td class="paramname"><em>transition_year</em>,</td>
</tr>
<tr class="even">
<td class="paramkey"></td>
<td></td>
<td class="paramtype">int </td>
<td class="paramname"><em>last_modify_year</em>,</td>
</tr>
<tr class="odd">
<td class="paramkey"></td>
<td></td>
<td class="paramtype">str </td>
<td class="paramname"><em>new_owner</em> </td>
</tr>
<tr class="even">
<td></td>
<td>)</td>
<td></td>
<td></td>
</tr>
</tbody>
</table>

Modify the old copyright message to end with the transition year input
and create a new copyright message with the transition year and new
owner.

Parameters  
<table class="params">
<tbody>
<tr class="odd">
<td class="paramname">create_year</td>
<td>(integer): File creation date</td>
</tr>
<tr class="even">
<td class="paramname">transition_year</td>
<td>(integer): Last year of first message, first year of new
message</td>
</tr>
<tr class="odd">
<td class="paramname">last_modify_year</td>
<td>(integer): Last modification date of the file</td>
</tr>
<tr class="even">
<td class="paramname">new_owner</td>
<td>(string): Owner for the new message</td>
</tr>
</tbody>
</table>

<!-- -->

Returns  
bool: True is the copyright dates changed, else false

string : New or old copyright message

string : New owner copyright message

<span id="a3b57d9cb8e7881f61f6bd8f2a67fa86b"></span>

## <span class="permalink">[◆ ](#a3b57d9cb8e7881f61f6bd8f2a67fa86b)</span>create\_new\_copyright()

<table class="memname">
<tbody>
<tr class="odd">
<td class="memname">str
copyright_maintenance_grocsoftware.copyright_generator.CopyrightGenerator.create_new_copyright</td>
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

Create a new copyright message from scratch.

Parameters  
<table class="params">
<tbody>
<tr class="odd">
<td class="paramname">owner</td>
<td>(string): Owner for the new message</td>
</tr>
<tr class="even">
<td class="paramname">create_year</td>
<td>(integer): File creation date</td>
</tr>
<tr class="odd">
<td class="paramname">last_modify_year</td>
<td>(integer): Last modification date of the file</td>
</tr>
</tbody>
</table>

<!-- -->

Returns  
string : New owner copyright message

<span id="a8858b4fd8e41314ca845531b7b854b0f"></span>

## <span class="permalink">[◆ ](#a8858b4fd8e41314ca845531b7b854b0f)</span>get\_new\_copyright\_msg()

<table class="memname">
<tbody>
<tr class="odd">
<td class="memname">tuple
copyright_maintenance_grocsoftware.copyright_generator.CopyrightGenerator.get_new_copyright_msg</td>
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
</table>

Determine if a new copyright message is required and return if message
changed and the new copyright message.

Parameters  
<table class="params">
<tbody>
<tr class="odd">
<td class="paramname">create_year</td>
<td>(integer): File creation date</td>
</tr>
<tr class="even">
<td class="paramname">last_modify_year</td>
<td>(integer): Last modification date of the file or None</td>
</tr>
</tbody>
</table>

<!-- -->

Returns  
bool: True is the copyright dates changed, else false

string : New or old copyright message

------------------------------------------------------------------------

The documentation for this class was generated from the following file:

-   src/copyright\_maintenance\_grocsoftware/**copyright\_generator.py**

------------------------------------------------------------------------

<span class="small">Generated
by [<img src="doxygen.svg" class="footer" width="104" height="31"
alt="doxygen" />](https://www.doxygen.org/index) 1.9.8</span>
