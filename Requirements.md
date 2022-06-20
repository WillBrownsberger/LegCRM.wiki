## Scale
To be cost-effective, this software usually needs to be installed at the level of a legislative branch (or a whole legislature) and used by a decent share of the members.  It needs to be configured by a legislative information services department to run within the Azure/Office environment of the branch.  It is currently in use by many senators in the Massachusetts State Senate. The publisher is a Massachusetts state senator. The publisher can be reached at william.brownsberger@masenate.gov and is happy to informally demonstrate the product to legislators or technical personnel from other states who are considering adopting the product.  The publisher does not seek and will not accept any remuneration in connection with this product.

## Azure Components
This software presumes that the legislative office is using Microsoft Office 365 and Outlook for email correspondence.
This software is built to run in the Microsoft Azure cloud. The major components to be configured in Azure are:
1. A PHP Web App -- the web interface is supported by php.  
2. An SQL Server -- the underlying data base is SQL Server.
3. Azure secret vaults for storing passwords, etc.
4. Several Web Jobs that run C# routines to interact with Microsoft Graph to read, parse, and send email messages.

## Non-Azure Components
Strongly desirable additional elements from outside Azure include:
* List of voters (could run without this and build through office operations)
* Google Maps API key (to support geographic visualization and refinement of constituent search results; use of the Google Maps API may generate charges, depending on volume).
* US Postal Service API Key (for address standardization and zip code assignment; the software only handles U.S. formatted addresses)
* GEOJSON files defining legislative districts and municipal boundaries 
* A geocoding service -- this version of the software includes an interface with GEOCOD.IO (use of GEOCOD.IO requires an account and may generate charges depending on volume).