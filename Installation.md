The installation will depend somewhat on the environment and requires the skills of an Azure administrator.  This document identifies the major steps.
## Components Installation
1. Configure a PHP Web App (PHP Version 8.4, latest available in Azure as of this update in 2025) and an SQL Server in Azure.
* The App relies on Microsoft authentication -- Microsoft must be configured as an identity provider in Settings->Authentication.  Note that the app itself will determine authorization, so authorized users (user@domain.com) must be defined within the app (first user manually as discussed below; additional users in the office set up interface of the app).
* The App's access to the SQL Server relies on SQL user/password for authentication and access.  You may wish to additionally restrict access to the Web App and to the Web Jobs configured further below.  
* Best practice is to configure the app to force SSL -- create and bind certificate Webapp->settings->certificates.  Force SSL with settings->configuration->HTTPS Only
2. Install all of the contents of the LegCRM directory, excepting the /LegCRMtoGraph subdirectory, in the web root directory of the Azure Web App.
## PHP Web App Config
You can [configure LegCRM settings as Azure Environment Settings or hard code them](https://github.com/WillBrownsberger/LegCRM/wiki/Configuration-Settings). Note:
* the legislative district or other geojson files can be modeled on the samples in the GeoJSON directory -- arbitrarily many geojson layers can be added  and correspondingly configured in the WP_ISSUES_CRM_MAP_DATA_LAYERS [sample setting](https://github.com/WillBrownsberger/LegCRM/wiki/Configuration-Settings).
* the Google Maps API key supports [mapping functions](https://github.com/WillBrownsberger/LegCRM/wiki/Mapping). 
* the U.S. Postal Service API key supports address standardization and zip code lookup when saving addresses individually through the UI.  
## Database Setup
1. Using credentials with authority to create databases and all other objects, execute the scripts in the /sql subdirectory in the following order: 
* /structure/structures.sql 
* after running structures.sql, scan that script for "catalog" and individually run two commented lines that require index key identifiers to be added (may be inspected in server studio)
* /data/interface.sql
* all scripts in /type
* all scripts in /function
* all scripts in /procedure
2. If a voter file is available, 
* analyze how to map it into the voter_file table (see /sql/structure/structures.sql) 
* upload it to that table, using routines appropriate to your environment -- the best procedure may involve constructing a csv file with the same fields as the voter_file table and uploading it first to Azure storage and then bulk loading it from there -- see for example /sql/voterfile updates/recurring_voter_file_01.sql.  However, you might also upload the voter file to an sql table and then do the field mapping within SQL.
* critical link fields are registration_id which should be unique to each voter and state_senate_district/state_rep_district which should be unique codes for each district.
3. Set up a master office and user
* Manually insert a master office record in the office table  -- the only fields that need to be populated are office_email (arbitrary) and office_enabled (set to 1).
* Manually insert a master user record in the user table -- link the user to the master office by setting office_id to the ID value of the master office record; the user_email must be a valid email authorized to access the webapp through Azure Active Directory; user_enabled must be 1; user_max_capability should be 'super'.
4. Set up offices for each branch member.  This can now be done manually by the master user who will have access to the web app and can access the Office creation link at the top right of the screen.  Or, a table of offices can be uploaded manually.  Either way, the office_secretary_of_state_code for each member office  (SS code in the Office add interface) should correspond to the district code on the voter_file. The office_email should be the public facing email address for the member.
5. After the office table has been populated and a voter file has been loaded, the constituent and related tables for each office can be populated from the voter file.  Run the four scripts /sql/voterfile updates/recurring_voter_file_02a[b,c,d].sql.  Depending upon the branch, vary the line "WHERE v.state_senate_district = o.office_secretary_of_state_code" to reflect the appropriate branch.  The recurring voter file update scripts are designed to allow each office to maintain its own list of constituents but receive newly registered constituents periodically.  *Note that if office numbers are reused across branches and both branches of a legislature are using the same database, the office_type should be added to the WHERE clauses in this series of queries.*
6. Add users for each office -- again, this can be done  through the Office interface or a table of users can be uploaded, but each user must belong to an Office.  All data within the application is segmented by office.  
## Webjobs for Graph Access
1. Create an Azure Key Vault for saving database passwords and API keys. Give yourself the role Key Vault Administrator in the Access Control (IAM).
2. Add a registration and a secret for your app at entra.microsoft.com.  This will be the source of the client ID and Secret settings in the vault.
2. Use the files in /LegCRMtoGraph to populate a repo in your Azure Devops and configure appSettings.json in each of the four subdirectories to reflect your Azure configuration. Put the URL of the vault in the appSettings.json files.
3. Populate the Secret Vault with secrets named consistently with your appSettings.json.  The jobs accessing the database will get the server, database, userID and password from the vault, using the *names for these values* that you configure in appSettings.json.   The appSettings.json contains only the names of these values as they are stored in the vault. View the relevant code [here](https://github.com/WillBrownsberger/LegCRM/blob/main/LegCRMtoGraph/LegCRMtoGraph/SetAccessObjects.cs). These secrets are passed to the [.NET SQL Connection String Builder](https://docs.microsoft.com/en-us/dotnet/api/system.data.sqlclient.sqlconnectionstringbuilder?view=dotnet-plat-ext-6.0).
* KeyVaultSecret DataSource      = vaultClient.GetSecret(appConfig["ServerName"]);
* KeyVaultSecret UserID          = vaultClient.GetSecret(appConfig["UserIDName"]);
* KeyVaultSecret Password        = vaultClient.GetSecret(appConfig["PasswordName"]);
* KeyVaultSecret InitialCatalog  = vaultClient.GetSecret(appConfig["DatabaseName"]);

4. If using the Geocod.io job, the geocodIoApiKey needs to be placed in the secret vault with the name set in appSettings.json.  Geocod.io is very inexpensive and is more than accurate enough for the purposes of this application.  Geocoding with Google costs roughly 10 times as much at last pricing but is a little more flexible and may be more accurate.

5. To support incoming email address parsing, it is necessary to review and localize the terms in LegCRMtoGraph > parseMessages > AddressExtraction 
*  Terms > Disqualifiers.cs should include the zip code of the legislature if it is a dedicated zip code;
*  Terms > Places.cs should include a pipe separated list of municipalities in the state and perhaps some colloquial place names that may be used in addresses;
*  Terms > SpecialStreets.cs should include any locally valid single word street names like "Broadway" ( as opposed to the usual two word names like "Broad ST");
*  Terms > the list in States49.cs is a list of 'out of state' state names; it should be customized to include Massachusetts and exclude the state of installation;
*  ExtractAddress.cs should be customized in two lines --
    * line 33, maZipCode should be set equal to a regular expression defining the zipcode range for the state of installation;
    * line 72, the state names should be set to the common variations of the state name in question.

6. To maximize identification of bulk and advocacy incoming email it may be helpful to review and localize the terms in LegCRMtoGraph > parseMsessages > AssignCategory > Terms
*  BulkSenders.cs might benefit from additional terms -- unique fragments of domains of local bulk senders (senders that do list mailings that include legislators).
*  AdvocacyMailers.cs might benefit from additional terms -- unique fragments of domains of local advocacy mailers (mailers to support 'click to email your legislator' forms that relay communications from individual constituents).

7. Pipeline the C# code to setup the four key webjobs.  Each should set to run continuously in singleton mode -- they are all designed to loop and sleep efficiently.
* LegCRMtoGraph synchronizes the Outlook message graph to an image in the SQL database
* parseMessages does message preprocessing to support the email automation (and for Offices in which Outlook Categories is enabled) applies labels to messages in the Outlook inbox to identify constituent vs. non-constituent email as well as advocacy and bulk email.  This routine may need to be customized to meet classification preferences of the institution.
* SendMailGraph sends messages originated in the app under the name of the originating office's email address
* Geocod.io geocodes newly added addresses (only those not present in the address cache -- refreshing the voter list does not necessarily generate any new addresses). 