This software relies on three open source software components, compatible 2020 versions of which are packaged in the /js directory.
1. JQuery/JQueryUI
2. TinyMCE
3. PLUpload

JQuery and JQueryUI are licensed under the same MIT license as this software: https://jquery.org/license/

PLupload and TinyMCE are licensed under variations of GNU Version 2.  Their license texts are included in this distribution.

This software was originally developed as [a Wordpress Plugin](https://wordpress.org/plugins/wp-issues-crm/).  It has been entirely abstracted from Wordpress at the code level, doing its own page/menu generation, doing its own role based authorization, using AzureAD for authentication and using SQL Server as a database.  However, there are a few legacy Wordpress CSS styles that are still used, including some [Dashicons](https://developer.wordpress.org/resource/dashicons/#archive).
