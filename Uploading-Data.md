LegCRM provides a robust upload facility.  Note that voter data can be pre-loaded and updated periodically by your system administrator, so you do not necessarily need to upload voter or resident lists.  However, you may want to use the upload facility in the following contexts (for example):
* Importing history from an existing system
* Recording signers of a petition
* Recording attendees of an event

To upload data you must have it saved as some form of delimited file, the most common being “csv”, but you can also use a tab delimited txt file.  Most spreadsheet programs allow you to export data in csv format.  The docs directory contains [a sample file to play with](https://github.com/WillBrownsberger/LegCRM/blob/main/docs/Tech%20Ref%20--%20Test%20Data%20Set%20for%20Uploads.csv) -- you can copy this file from the web page view into notepad and save it as a .csv file for testing.

To get started, click the upload icon on the main menu -- the up arrow.
![image](https://user-images.githubusercontent.com/8239967/174611858-e8edb12e-24b5-4bba-8507-8eb2c7fc10d4.png)
 
The upload process will guide you through the steps of uploading data:
* Parsing the file to make sure it is properly formatted
* Mapping the columns of the file to database fields
* Validating data
* Defining match rules to avoid duplicate creation
* Setting default activities to record for each added constituent (for example, Petition on January 12, 2021 on Impeachment).
* Finishing the upload
* Backing it out if needed

You can use the upload process to upload both activities and constituents either simultaneously or separately.  It can also create new issues as it goes.  These capabilities support conversion of data from other systems. 

*You can return to a completed upload to back it out from the Uploads widget on [the dashboard](https://github.com/WillBrownsberger/LegCRM/wiki/Overview-of-LegCRM#dashboard).*

For more information, see:
* [Upload File Formats](https://github.com/WillBrownsberger/LegCRM/wiki/Upload-File-Formats)
* [Alternative Layouts for Upload Files](https://github.com/WillBrownsberger/LegCRM/wiki/Alternative-Layouts-for-Upload-Files)
* [Validation Rules in the Upload Process](https://github.com/WillBrownsberger/LegCRM/wiki/Validation-Rules-in-the-Upload-Process-(Technical))
* [Street Addresses in the Upload Process](https://github.com/WillBrownsberger/LegCRM/wiki/Street-Addresses-in-the-Upload-Process)

