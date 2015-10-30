When you are installing or upgrading your mojoPortal content management system installation, you need to upload all the files included in the package to the web site root of your hosted server.

Use an FTP client like [FileZilla](http://filezilla-project.org/), to upload the files. It is recommended, especially for upgrades, not to upload all the folders at once but instead break it up to avoid upload errors. Typically, you should upgrade your installations by uploading folders and files in this order:

    Setup folder
    ClientScript folder
    Data folder
    the rest of the files

The 3 folders listed are fairly large so uploading them separately reduces chances for upload errors. **For upgrades, you definitely want to make sure the Setup folder is there first**.