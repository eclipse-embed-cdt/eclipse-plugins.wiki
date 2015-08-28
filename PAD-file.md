# PAD file

## Introduction

[PAD](http://en.wikipedia.org/wiki/Portable_Application_Description) is the Portable Application Description, and it helps authors provide product descriptions and specifications to online sources in a standard way, using a standard data format that will allow webmasters and program librarians to automate program listings.

The GNU ARM Eclipse Plug-in PAD file is publically available in the [project web](http://gnuarmeclipse.sourceforge.net/padfiles/pad_file.xml).

**TODO: update for the new PAD use and project structure!**

# How to edit

Use the online [PADBuilder.com](http://www.padbuilder.com/).

-   Import from existing PAD using the project PAD (http://gnuarmeclipse.sourceforge.net/padfiles/pad_file.xml).
-   Update fields.
-   Generate PAD
-   Save as file

A file called result.xml is created in the Downloads folder.

# How to publish

Go to the local repository folder, copy the new file here and commit:

    cd /Users/ilg/My\ Files/MacBookPro\ Vault/Projects/SourceForge\ repos/gnuarmeclipse/padfiles
    cp ~/Downloads/result.xml pad_file.xml
    svn commit pad_file.xml