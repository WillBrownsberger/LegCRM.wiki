// ==UserScript==
// @name          Wide My Github
// @namespace     http://userstyles.org
// @description	  Wide the hell out of GitHub!!!
// @author        s0undt3ch
// @homepage      https://userstyles.org/styles/97661
// @run-at        document-start
// @version       0.20141030020304
// ==/UserScript==
(function() {var css = "";
css += "@namespace url(http://www.w3.org/1999/xhtml);";
if (false || (document.domain == "github.com" || document.domain.substring(document.domain.indexOf(".github.com") + 1) == "github.com"))
	css += [
		".container {",
		"    width: 97% !important;",
		"  }",
		"  .pagehead {",
		"    margin-left: 40px !important;",
		"  }",
		"  .gh-header-back {",
		"    margin-left: 0px !important;",
		"  }",
		"  .container > .repository-content,",
		"  .container > .repo-container > .repository-content {",
		"    width: 96% !important;",
		"  }",
		"  .container > .with-full-navigation > .repository-content,",
		"  .pull-request-composer .discussion-topic {",
		"    width: 88% !important;",
		"  }",
		"  .column-main,",
		"  .repo-settings-content,",
		"  .settings-content,",
		"  .js-new-issue-form > .discussion-timeline-cols > .main {",
		"    width: 84% !important;",
		"  }",
		"  .new-discussion-timeline .discussion-timeline,",
		"  .timeline-new-comment {",
		"    width: 90% !important;",
		"    max-width: 100% !important;",
		"  }",
		"  .news {",
		"    width: 78% !important;",
		"  }",
		"  .list-group-item-meta .branch-name .css-truncate-target {",
		"    max-width: 100% !important;",
		"  }",
		"  #comments,",
		"  .comment-holder {",
		"    max-width: 1100px !important;",
		"  }"
	].join("\n");
if (false || (document.domain == "gist.github.com" || document.domain.substring(document.domain.indexOf(".gist.github.com") + 1) == "gist.github.com"))
	css += [
		".column {",
		"    width: 91% !important;",
		"  }",
		"  .file-contents {",
		"    width: 98% !important;",
		"  }",
		"  .gist-content {",
		"    width: 88% !important;",
		"  }"
	].join("\n");
if (typeof GM_addStyle != "undefined") {
	GM_addStyle(css);
} else if (typeof PRO_addStyle != "undefined") {
	PRO_addStyle(css);
} else if (typeof addStyle != "undefined") {
	addStyle(css);
} else {
	var node = document.createElement("style");
	node.type = "text/css";
	node.appendChild(document.createTextNode(css));
	var heads = document.getElementsByTagName("head");
	if (heads.length > 0) {
		heads[0].appendChild(node);
	} else {
		// no head yet, stick it whereever
		document.documentElement.appendChild(node);
	}
}
})();
* Record selection may be through original, advanced or special searches (simple/direct for search box or complex for dashboard widgets)
* Record completion for presentation may be through original search if no subsidiary fields or through original searcj plus db_list if need additional details or through advanced search which now can one-step selection and record completion, but using the original db_list subroutine to assemble necessary additional fields for select/join
* Downloads all run through own secondary queries
* Basic vs advanced search -- basic search function expects array with one array per control.  Advanced search expects one row of elements per search term -- more flexible.


Entity   Type | User List View | HTML Generator | Record   Completion | Record   Selection | Requestor
-- | -- | -- | -- | -- | --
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

OTHER FUNCTIONS THAT USE THE ABOVE STRUCTURES INCLUDE EMAIL SENDS TO LIST AND BULK RECLASSIFY OR DELETE

NOTES:
1. _LIST_CONSTITUENT derives rows from WIC_Query->Result; WIC_Query->List populates ->list_result, so dashboard has to swap that into result before invoking lister.
1. Constituent list needs more fields than available without explicit calls to list() or origination through advanced search
1. _DB_Advanced_Search uses prepare_list_clauses (includes join) from DB_Access_WIC


