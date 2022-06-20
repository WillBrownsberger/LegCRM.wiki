
<html xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/WillBrownsberger/AppData/Local/Packages/oice_16_974fa576_32c1d314_7/AC/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/WillBrownsberger/AppData/Local/Packages/oice_16_974fa576_32c1d314_7/AC/Temp/msohtmlclip1/01/clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Calibri, sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl65
	{font-size:14.0pt;
	font-weight:700;
	white-space:normal;}
.xl66
	{font-size:14.0pt;
	font-weight:700;
	border:.5pt solid windowtext;
	white-space:normal;}
.xl67
	{border:.5pt solid windowtext;}
.xl68
	{font-size:18.0pt;
	font-weight:700;
	border:.5pt solid windowtext;}
.xl69
	{font-weight:700;
	border:.5pt solid windowtext;}
-->
</style>
</head>

<body link="#0563C1" vlink="#954F72">



Summary: |   |   |   |   |  
-- | -- | -- | -- | -- | --
Record selection may be through original,   advanced or special searches (simple/direct for search box or complex for   dashboard widgets) |   |   |   |   |  
Record completion for presentation may be   through original search if no subsidiary fields or through original searcj   plus db_list if need additional details, |   |   |   |   |  
or through advanced search which   now can one-step selection and record completion, but using the original   db_list subroutine to assemble necessary additional fields for select/join |   |   |   |   |  
Downloads all run through own data   generators |   |   |   |   |  
Original vs basic search -- basic   search function expects array with one array per control.  Advanced search expects one row of elements   per search teram -- more flexible. |   |   |   |   |  
Entity Type | User   List View | HTML   Generator | Record   Completion | Record   Selection | Requestor
Activity | Act. Dwnld for   Iss/const | N/A | _Activity_List_Export | -- DB_Access:Search   on parent it | Issue/constituent   view
Activity | Advanced Search   Download | N/A | _Activity_List_Export | __DB_Advanced_Search(download) | __Advanced_Search_List
Activity | Advanced Search   Results | _List_Activity | __DB_Advanced_Search(list) | __DB_Advanced_Search(list) | __Advanced_Search_Form
Combined | Dash: A by Issue and   Type | _List_Activity_Type   (Trend) | __Dashboard | __Dashboard | __Dashboard
Combined | Dash: C with A  by Issue | _List_Activity_Trend | __Dashboard | __Dashboard | __Dashboard
Combined | Dashboard: Staff Work   Status | __Dashboard | __Dashboard | __Dashboard | __Dashboard
Constituent | Advanced Search   Download | N/A | _Constituent_List_Export | __DB_Advanced_Search(download) | __Advanced_Search_List
Constituent | Advanced Search   Results | _List_Constituent | __DB_Advanced_Search(list) | __DB_Advanced_Search(list) | __Advanced_Search_Form
Constituent | Dash: Assigned Cases | _List_Constituent | __DB_Access:List | __DB_Access:Search(id) | __Dashboard
Constituent | Dash: My Cases Only | _List_Constituent | __DB_Access:List | __DB_Access:Search(id) | __Dashboard
Constituent | Dash: Recently   Updated | _List_Constituent | __Dashboard | __Dashboard | __Dashboard
Constituent | Map Download from Adv | N/A | _Constituent_List_Export | __Adv Search + Geo   Filter | Map view
Constituent | Map Download from   Issue | N/A | _Constituent_List_Export | --   DB_Access:Search  + Geo | Map view
Constituent | Map Points from   Advanced | GoogleMaps | _Constituent_List_Export | __Adv Search | Advanced search
Constituent | Map Points from   Issue | GoogleMaps | _Constituent_List_Export | --   DB_Access:Search | Issue View
Constituent | Search Box Drop Down | _Entity_Search_Box | _Entity_Search_Box | _Entity_Search_Box | JS Search Box
Constituent | Search Box Select   Result | _Form_Constituent | _Entity w/ __   DB_Access | __DB_Access:Search(*) | JS Search Box
Issue | Advanced Search   Results | _List_Issue | __DB_Advanced_Search(list) | __DB_Advanced_Search(list) | __Advanced_Search_Form
Issue | Dash: Assigned Issues | _List_Issue | __DB_Access:Search(*) | __DB_Access:Search(*) | __Dashboard
Issue | Dash: My Issues Only | _List_Issue | __DB_Access:Search(*) | __DB_Access:Search(*) | __Dashboard
Issue | Search Box Drop Down | _Entity_Search_Box | _Entity_Search_Box | _Entity_Search_Box | JS Search Box
Issue | Search Box Select   Result | _Form_Issue | _Entity w/ __   DB_Access | __DB_Access:Search(*) | JS Search Box
Searches | Dash: Search Log | _List_Search | __DB_Access: special | __DB_Access: special | __Dashboard
Uploads | Dash: Uploads | _List_Upload | __DB_Access:List | __DB_Access:Search(id) | __Dashboard
OTHER   FUNCTIONS THAT USE THE ABOVE STRUCTURES INCLUDE EMAIL SENDS TO LIST AND BULK   RECLASSIFY OR DELETE |   |   |   |   |  
  |   |   |   |   |  
  |   |   |   |   |  
  |   |   |   |   |  
NOTES: |   |   |   |   |  
_LIST_CONSTITUENT   derives rows from WIC_Query->Result; WIC_Query->List populates()   ->list_result, so dashboard has to swap that into result before invoking   lister |   |   |   |   |  
This need reflects fact that we   consolidated the list data generation processinto Advanced Search |   |   |   |   |  
Constituent list needs more fields than   availabile without explicit calls to list() or origination through advanced   search |   |   |   |   |  
_DB_Advanced_Search   uses prepare_list_clauses (includes join) from DB_Access_WIC |   |   |   |   |  
  |   |   |   |   |  
A rebuild   would: |   |   |   |   |  
(1) Have a   single search function, modeled on advanced search but with a more friendly   internal builder interface |   |   |   |   |  
Encapsulate search where's, having's,   and add more fleibility on order terms |   |   |   |   |  



</body>

</html>
