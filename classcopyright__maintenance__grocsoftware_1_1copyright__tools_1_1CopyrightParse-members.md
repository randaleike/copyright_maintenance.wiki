---
generator: Doxygen 1.9.8
lang: en-US
title: "copyright_maintenance: Member List"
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

<div class="headertitle">

<div class="title">

copyright_maintenance_grocsoftware.copyright_tools.CopyrightParse Member
List

</div>

</div>

</div>

<div class="contents">

This is the complete list of members for <a
href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse.html"
class="el">copyright_maintenance_grocsoftware.copyright_tools.CopyrightParse</a>,
including all inherited members.

|                                                                                                                                                                                                       |                                                                                             |                                       |
|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------|---------------------------------------|
| <a                                                                                                                                                                                                    
 href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse.html#a1b26b86f222ecbeb562e4b32902ea05c"                                                                          
 class="el">__init__</a>(self, str copyright_search_msg, str copyright_search_tag, str copyright_search_date, str copyright_owner_spec, bool use_unicode=False)                                         | <a                                                                                          
                                                                                                                                                                                                         href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse.html"  
                                                                                                                                                                                                         class="el">copyright_maintenance_grocsoftware.copyright_tools.CopyrightParse</a>             |                                       |
| <a                                                                                                                                                                                                    
 href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse.html#ad217cd499f11633d88b112386ae0fa4e"                                                                          
 class="el">_add_eol_text</a>(self, str new_copyright_msg)                                                                                                                                              | <a                                                                                          
                                                                                                                                                                                                         href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse.html"  
                                                                                                                                                                                                         class="el">copyright_maintenance_grocsoftware.copyright_tools.CopyrightParse</a>             | <span class="mlabel">protected</span> |
| <a                                                                                                                                                                                                    
 href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse.html#a11fdf5426e992e44861dceb5fb8b03d8"                                                                          
 class="el">_build_copyright_year_string</a>(self, int create_year, int last_modify_year=None)                                                                                                          | <a                                                                                          
                                                                                                                                                                                                         href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse.html"  
                                                                                                                                                                                                         class="el">copyright_maintenance_grocsoftware.copyright_tools.CopyrightParse</a>             | <span class="mlabel">protected</span> |
| <a                                                                                                                                                                                                    
 href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse.html#aceea5aefd79378d184f4c63d85c8792b"                                                                          
 class="el">_check_components</a>(self, re.Match msg_marker, re.Match tag_marker, CopyrightYearsList year_list, SubTextMarker owner)                                                                    | <a                                                                                          
                                                                                                                                                                                                         href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse.html"  
                                                                                                                                                                                                         class="el">copyright_maintenance_grocsoftware.copyright_tools.CopyrightParse</a>             | <span class="mlabel">protected</span> |
| <a                                                                                                                                                                                                    
 href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse.html#a83ee410317e3b04e42666a3eb66055ee"                                                                          
 class="el">_parse_copyright_components</a>(self, str current_msg)                                                                                                                                      | <a                                                                                          
                                                                                                                                                                                                         href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse.html"  
                                                                                                                                                                                                         class="el">copyright_maintenance_grocsoftware.copyright_tools.CopyrightParse</a>             | <span class="mlabel">protected</span> |
| <a                                                                                                                                                                                                    
 href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse.html#a485b74936641d568baa50d4fbfdb8511"                                                                          
 class="el">_parse_eol_string</a>(self, str test_string, int base_index=0)                                                                                                                              | <a                                                                                          
                                                                                                                                                                                                         href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse.html"  
                                                                                                                                                                                                         class="el">copyright_maintenance_grocsoftware.copyright_tools.CopyrightParse</a>             | <span class="mlabel">protected</span> |
| <a                                                                                                                                                                                                    
 href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse.html#a71205c6e5298a2f1752b54276749b2f5"                                                                          
 class="el">_parse_owner_string</a>(self, str test_string, int base_index=0)                                                                                                                            | <a                                                                                          
                                                                                                                                                                                                         href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse.html"  
                                                                                                                                                                                                         class="el">copyright_maintenance_grocsoftware.copyright_tools.CopyrightParse</a>             | <span class="mlabel">protected</span> |
| <a                                                                                                                                                                                                    
 href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse.html#afa85380d3f5ef0bc0e5c6fa6894496c4"                                                                          
 class="el">_parse_years</a>(self, str current_msg)                                                                                                                                                     | <a                                                                                          
                                                                                                                                                                                                         href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse.html"  
                                                                                                                                                                                                         class="el">copyright_maintenance_grocsoftware.copyright_tools.CopyrightParse</a>             | <span class="mlabel">protected</span> |
| <a                                                                                                                                                                                                    
 href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse.html#a1674d27143027ba706731fe228a60709"                                                                          
 class="el">_set_parsed_copyright_data</a>(self, str current_msg, re.Match msg_marker, re.Match tag_marker, CopyrightYearsList year_list, SubTextMarker owner, str sol_text, SubTextMarker eol_marker)  | <a                                                                                          
                                                                                                                                                                                                         href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse.html"  
                                                                                                                                                                                                         class="el">copyright_maintenance_grocsoftware.copyright_tools.CopyrightParse</a>             | <span class="mlabel">protected</span> |
| <a                                                                                                                                                                                                    
 href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse.html#ad9bda5adbbf852413a664f2164e6c8b3"                                                                          
 class="el">add_owner</a>(self, str new_owner)                                                                                                                                                          | <a                                                                                          
                                                                                                                                                                                                         href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse.html"  
                                                                                                                                                                                                         class="el">copyright_maintenance_grocsoftware.copyright_tools.CopyrightParse</a>             |                                       |
| <a                                                                                                                                                                                                    
 href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse.html#a80085c40be87dd3204d3ed9096d9298b"                                                                          
 class="el">copyright_regx_msg</a>                                                                                                                                                                      | <a                                                                                          
                                                                                                                                                                                                         href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse.html"  
                                                                                                                                                                                                         class="el">copyright_maintenance_grocsoftware.copyright_tools.CopyrightParse</a>             |                                       |
| <a                                                                                                                                                                                                    
 href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse.html#a17746c55dafa6c2e155a6e91d6bee88f"                                                                          
 class="el">copyright_regx_owner</a>                                                                                                                                                                    | <a                                                                                          
                                                                                                                                                                                                         href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse.html"  
                                                                                                                                                                                                         class="el">copyright_maintenance_grocsoftware.copyright_tools.CopyrightParse</a>             |                                       |
| <a                                                                                                                                                                                                    
 href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse.html#ae769da7ac1332d9b614aedac334e5238"                                                                          
 class="el">copyright_regx_tag</a>                                                                                                                                                                      | <a                                                                                          
                                                                                                                                                                                                         href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse.html"  
                                                                                                                                                                                                         class="el">copyright_maintenance_grocsoftware.copyright_tools.CopyrightParse</a>             |                                       |
| <a                                                                                                                                                                                                    
 href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse.html#a37c0d3e1135b53a75a0deab6aa07f33a"                                                                          
 class="el">copyright_regx_year</a>                                                                                                                                                                     | <a                                                                                          
                                                                                                                                                                                                         href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse.html"  
                                                                                                                                                                                                         class="el">copyright_maintenance_grocsoftware.copyright_tools.CopyrightParse</a>             |                                       |
| <a                                                                                                                                                                                                    
 href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse.html#a51afa4c3faffc56b82ab19392ad3fdee"                                                                          
 class="el">copyright_text</a>                                                                                                                                                                          | <a                                                                                          
                                                                                                                                                                                                         href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse.html"  
                                                                                                                                                                                                         class="el">copyright_maintenance_grocsoftware.copyright_tools.CopyrightParse</a>             |                                       |
| <a                                                                                                                                                                                                    
 href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse.html#a3ab002995ff75d82daf9c680c76ad5c7"                                                                          
 class="el">copyright_text_eol</a>                                                                                                                                                                      | <a                                                                                          
                                                                                                                                                                                                         href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse.html"  
                                                                                                                                                                                                         class="el">copyright_maintenance_grocsoftware.copyright_tools.CopyrightParse</a>             |                                       |
| <a                                                                                                                                                                                                    
 href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse.html#af8dc0981b494d415aade6fed9f709082"                                                                          
 class="el">copyright_text_msg</a>                                                                                                                                                                      | <a                                                                                          
                                                                                                                                                                                                         href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse.html"  
                                                                                                                                                                                                         class="el">copyright_maintenance_grocsoftware.copyright_tools.CopyrightParse</a>             |                                       |
| <a                                                                                                                                                                                                    
 href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse.html#ac4a4b30606f62db2163c412e3ac93f2d"                                                                          
 class="el">copyright_text_owner</a>                                                                                                                                                                    | <a                                                                                          
                                                                                                                                                                                                         href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse.html"  
                                                                                                                                                                                                         class="el">copyright_maintenance_grocsoftware.copyright_tools.CopyrightParse</a>             |                                       |
| <a                                                                                                                                                                                                    
 href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse.html#a6cb873da276ec874efdced780c888de8"                                                                          
 class="el">copyright_text_start</a>                                                                                                                                                                    | <a                                                                                          
                                                                                                                                                                                                         href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse.html"  
                                                                                                                                                                                                         class="el">copyright_maintenance_grocsoftware.copyright_tools.CopyrightParse</a>             |                                       |
| <a                                                                                                                                                                                                    
 href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse.html#a94712a7f9fb1fb65876817c8f5f35c46"                                                                          
 class="el">copyright_text_tag</a>                                                                                                                                                                      | <a                                                                                          
                                                                                                                                                                                                         href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse.html"  
                                                                                                                                                                                                         class="el">copyright_maintenance_grocsoftware.copyright_tools.CopyrightParse</a>             |                                       |
| <a                                                                                                                                                                                                    
 href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse.html#af4307df9fd5c090fca7c1a7e0dcd336f"                                                                          
 class="el">copyright_text_valid</a>                                                                                                                                                                    | <a                                                                                          
                                                                                                                                                                                                         href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse.html"  
                                                                                                                                                                                                         class="el">copyright_maintenance_grocsoftware.copyright_tools.CopyrightParse</a>             |                                       |
| <a                                                                                                                                                                                                    
 href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse.html#a3b42f9e6dfc4a70a703388bc85f44c41"                                                                          
 class="el">copyright_year_list</a>                                                                                                                                                                     | <a                                                                                          
                                                                                                                                                                                                         href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse.html"  
                                                                                                                                                                                                         class="el">copyright_maintenance_grocsoftware.copyright_tools.CopyrightParse</a>             |                                       |
| <a                                                                                                                                                                                                    
 href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse.html#a3994e06c996d47e00901361ab7044a2d"                                                                          
 class="el">get_copyright_dates</a>(self)                                                                                                                                                               | <a                                                                                          
                                                                                                                                                                                                         href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse.html"  
                                                                                                                                                                                                         class="el">copyright_maintenance_grocsoftware.copyright_tools.CopyrightParse</a>             |                                       |
| <a                                                                                                                                                                                                    
 href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse.html#aa920fe5cc63c3150011a54607ca616c5"                                                                          
 class="el">get_copyright_text</a>(self)                                                                                                                                                                | <a                                                                                          
                                                                                                                                                                                                         href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse.html"  
                                                                                                                                                                                                         class="el">copyright_maintenance_grocsoftware.copyright_tools.CopyrightParse</a>             |                                       |
| <a                                                                                                                                                                                                    
 href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse.html#a7a55631ff49806abdca25c9d3e4d2d81"                                                                          
 class="el">is_copyright_text_valid</a>(self)                                                                                                                                                           | <a                                                                                          
                                                                                                                                                                                                         href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse.html"  
                                                                                                                                                                                                         class="el">copyright_maintenance_grocsoftware.copyright_tools.CopyrightParse</a>             |                                       |
| <a                                                                                                                                                                                                    
 href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse.html#a9a4efd2febaaa90ce5809323f52c8f06"                                                                          
 class="el">replace_owner</a>(self, str new_owner)                                                                                                                                                      | <a                                                                                          
                                                                                                                                                                                                         href="classcopyright__maintenance__grocsoftware_1_1copyright__tools_1_1CopyrightParse.html"  
                                                                                                                                                                                                         class="el">copyright_maintenance_grocsoftware.copyright_tools.CopyrightParse</a>             |                                       |

</div>

------------------------------------------------------------------------

<span class="small">Generated
by [<img src="doxygen.svg" class="footer" width="104" height="31"
alt="doxygen" />](https://www.doxygen.org/index.html) 1.9.8</span>
