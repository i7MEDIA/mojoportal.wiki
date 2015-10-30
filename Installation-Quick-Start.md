 These are the high level steps for setting up mojoPortal content management system with links to more detailed documentation for each step.

1. Download the mojoportal deployment package for the database you plan to use, usually MS SQL.
1. Unzip the package
1. Upload the contents of the wwwroot folder (in the package) to the root folder of your web site
1. Copy the user.config.sample file from the root of the wwwroot folder and rename it to user.config
1. Set the connection string for your database in user.config, usually your host can tell you what the connection string is.
1. After uploading the files make sure the /App_Data and  /Data folders are writable by the web process user (the user that is the identity on the application pool of your site in IIS Web Server).
1. Visit yoursiteroot/Setup/Default.aspx to complete the installation.

First you need web hosting of some kind, so have a look at our [Hosting Requirement](/joeaudette/mojoportal/wiki/Hosting-Requirements) and when you are ready, acquire hosting.

[Download](/joeaudette/mojoportal/releases) the release version of mojoPortal to a folder on your local machine, typically you will want mojoportal-x-x-x-x-mssql-net40-deploymentfiles.zip

Extract the contents of the .zip file and you will have a number of files and folders. You can ignore the legacyscripts folder as that is only there for upgrading very old versions of mojoportal, it is not needed for a new installation.

The wwwroot folder corresponds to the root of your web site, upload the contents of the wwwroot folder (not the folder itself) to the web root folder at your hosting provider. See [Uploading mojoPortal Files](/joeaudette/mojoportal/wiki/Uploading-mojoPortal-Files) for more details and tips.