---
release_tag: RM_Utilities_Suite_v1.2.0
---
# My Bare-Minimum Site

Last Update: 2026-12-12\
This site is a work in progress.

## What's New?

New utilities released!

## General Topics

### [Genealogical Online Resources](https://RichardOtter.GitHub.io/Genealogical%20Resources.html)<a id="online-resources"></a>
<!-- link to web page on this site -->

A simple list of the sites I use.

### [Ancestry.com tips](https://RichardOtter.GitHub.io/Tips%20-AncestryCom.html)<a id="tips-ancestry"></a>
<!-- link to web page on this site -->

Start of a list of tips for using Ancestry.com web site.

### [Genealogy Standard Forms](https://GitHub.com/RichardOtter/Standard-forms-for-genealogy)<a id="forms"></a>
<!-- link to GitHub repo -->

A slowly growing list of preprinted forms encountered in genealogical research.

Includes transcription and data entry versions with optional XML wrappers.

### [German Catholic Church Book Indexing](https://github.com/RichardOtter/German-Church-Book-indexing)<a id="churchbook"></a>

Sharing my efforts at indexing German Church Books in the Unterfranken region of Bayern, Germany.

## RootsMagic Topics

The following topics concern the RootsMagic Genealogy Project Management software.

See the software publisher's [Homepage](https://RootsMagic.com/RootsMagic).
<!-- link external site -->

I have no affiliation with the RootsMagic organization, I am only a user of
their product.

### [Tips and Tricks](https://RichardOtter.GitHub.io/tips/Tips.html) <a id="tips-rm"></a>
<!-- link to web page on this site -->

A collection of ideas and investigations regarding the RootsMagic (RM) software.

I use RM on Windows, but most items will also apply to the MacOS version.

### [Data Entry Guidelines and Templates](https://RichardOtter.GitHub.io/data_entry/Data_Entry.html) <a id="data-entry"></a>
<!-- link to web page on this site -->

My rules for data entry into RM. I wish that I could say that I follow them exactly.

### [Bugs, Design-Change and New Features Wish List](https://RichardOtter.GitHub.io/RootsMagic_Bugs_and_WishList.html)<a id="rm-changes"></a>
<!-- link to web page on this site -->

Current RootsMagic bugs that annoy me, and some wishes for design changes and
new features.

### [Custom Source RM and ORA Templates](https://RichardOtter.GitHub.io/SourceTemplate/Source_templates.html)<a id="src-temp"></a>
<!-- link to web page on this site -->

A sample of some of the custom source templates I've created for RM and an
explanation of the problems they solve. Also included are several
[ORA-Extension](https://www.ORA-extension.com) auto-type templates.
<!-- link external site -->

### [Database Design Docs and Notes](https://GitHub.com/RichardOtter/RootsMagic_Database_Design/tree/main) <a id="db-design"></a>
<!-- link to GitHub repo -->

A set of documents at GitHub describing what has been reverse engineered about
the design of the v12 RootsMagic database and its contents. (see the git
branches for previous versions.) The information is useful when designing SQL to
directly access and modify the database.

This is an Open Source type project where anyone can contribute and
anyone can use the data, and the data is all under version control.
Contributors are acknowledged.

### [Run SQL on Your RootsMagic Database Safely](https://RichardOtter.GitHub.io/Run_SQL_on_RM_database.html) <a id="run-sql-info"></a>
<!-- link to web page on this site -->

A short, work in progress, tutorial on how to run SQL on your database
and not cause a disaster.

Be aware that RM Inc. support does not recommend running SQL on an RM database
and may not offer help if they learn that you have done so.

## RootsMagic Helper Utilities <a id="rm-utilities"></a>

I have created a set of Python scripts which provide features not found in
the RootsMagic software.

The software utilities listed below are ones that I've "released".
That means that I've done a reasonable amount of testing and the
documentation is accurate.
Each is documented by a ReadMe.txt file.

[Here](https://github.com/RichardOtter/Genealogy-scripts/blob/{{page.release_tag}}/doc/_ReadMe%20Top%20Level.txt) is the top level ReadMe file that gives a overview.
The details for each utility are in the ReaadMe Files linked below.

### Download the utility apps <a id="download"></a>

**The utilities are all available in a single zip file with the general file
name of "RM_Utilities_Suite_v[n.n.n].zip".**

The zip file is found on the "Release" page of my repo on GitHub.
Looking at the
[Release page](https://GitHub.com/RichardOtter/Genealogy-scripts/releases/latest),
<!-- link to GitHub releases LATEST -->

find the section at the bottom of the page labeled "Assets".

Download the first item in the list: RM_Utilities_Suite_v[n.n.n].zip

That zip file will contain everything you need to get started.
(You will probably not find the items "Source code (zip)" and
"Source code (tar.gzip)" useful.)

**To use any or all of these utilities**\
1-  start by going to the RootsMagic Utilities
[Releases page at GitHub.com](https://GitHub.com/RichardOtter/Genealogy-scripts/releases/latest)\
2- Download the zip file to your computer.\
3- Extract the files form the zip file archive.\
4- Read the Top level ReamMe.txt file

### [Media Files Helper Utility: "TestExternalFiles"](https://RichardOtter.GitHub.io/#download) <a id="tef"></a>
<!-- link to web page on this site -->
[ReadMe file](https://github.com/RichardOtter/Genealogy-scripts/blob/{{page.release_tag}}/Test%20external%20files/ReadMe.txt)

A utility application that can help maintain integrity of the external
file links in RootsMagic.

Capabilities-

* Find items in the media gallery that have broken/incorrect file path.
* Find duplicate items in the media gallery.
* Find media items that are not tagged/used.
* Find items in the media gallery that are not located in the RM Media Folder.
* Find items in your media folder that are not referenced by the database.
* Find files in your media folder that have identical file names.

The utility app was favorably reviewed at the
[SQLite Tools for RootsMagic](https://sqlitetoolsforrootsmagic.com/new-app-aids-media-management)
site. Thanks Tom !
<!-- link to external site -->

### [Citation Name Updater: "CitationNameUpdater"](https://RichardOtter.GitHub.io/#download) <a id="citname"></a>
<!-- link to web page on this site -->

[ReadMe file](https://github.com/RichardOtter/Genealogy-scripts/blob/{{page.release_tag}}/Citation%20name%20updater/ReadMe.txt)

New! Update Citation names using RM v12 CitationName Templates. Also works with
the default citation names used in RM v11 and earlier.

### [External file info Save: "ExternalFilesInfo"](https://RichardOtter.GitHub.io/#download) <a id="minirep"></a>
<!-- link to web page on this site -->

[ReadMe file](https://github.com/RichardOtter/Genealogy-scripts/blob/{{page.release_tag}}/External%20Files%20Info/ReadMe.txt)

App adds a new table to the RM database containing information about the
external files linked to RM. This nails down what was in the file when it was
linked and shows changed files.

### [Mini report: "MiniReport"](https://RichardOtter.GitHub.io/#download) <a id="minirep"></a>
<!-- link to web page on this site -->

[ReadMe file](https://github.com/RichardOtter/Genealogy-scripts/blob/{{page.release_tag}}/Mini%20report/ReadMe.txt)

A simple app that accepts a RIN and places a mini individual report on the
clipboard.

### [Group Creator/Updater Utility: "GroupFromSQL"](https://RichardOtter.GitHub.io/#download) <a id="group"></a>
<!-- link to web page on this site -->

[ReadMe file](https://github.com/RichardOtter/Genealogy-scripts/blob/{{page.release_tag}}/Group%20from%20SQL/ReadMe.txt)

Update one or many groups in a RootsMagic database from SQL SELECT statements.

Benefits-

* Any query that you can write can be used to create (update) a group.
* Not limited to RM search capabilities.
* Many groups can be updated in one run.

### [Sample SQL Queries for Use with the Group Creator Utility (see above)](https://GitHub.com/RichardOtter/Genealogy-scripts/tree/main/SQL%20for%20creating%20useful%20groups)
<!-- link to GitHub folder -->

Copy and paste into your RM-Python-config.ini file and create the group!\
These are now included in the download file in the Group From SQL folder.

### [Color Code Utility: "ColorFromGroup"](https://RichardOtter.GitHub.io/#download) <a id="color"></a>
<!-- link to web page on this site -->

[ReadMe file](https://github.com/RichardOtter/Genealogy-scripts/blob/{{page.release_tag}}/Color%20from%20group/ReadMe.txt)

Update the color coding for a group of people in a RootsMagic database.
Can do many groups in the same run.

Works well with the GroupFromSQL utility.

### [List all citations attached to a person utility: "ListCitationsForPersonID"](https://RichardOtter.GitHub.io/#download) <a id="list-citations"></a>
<!-- link to web page on this site -->

[ReadMe file](https://github.com/RichardOtter/Genealogy-scripts/blob/{{page.release_tag}}/List%20citations%20for%20personID/ReadMe.txt)

A simple utility to list all of the source citations connected with a person.
The user supplies a RIN/PersonID and all citations are listed
alphabetically in a text file.

### [RootsMagic: Change Source for a Citation Utility: "ChangeSrcForCitation"](https://RichardOtter.GitHub.io/#download) <a id="change-src"></a>
<!-- link to web page on this site -->

[ReadMe file](https://github.com/RichardOtter/Genealogy-scripts/blob/{{page.release_tag}}/Change%20source%20template/ReadMe.txt)

A simple utility to fix a particular kind of data entry mistakes.
It does lots of error checking to prevent further errors.

The fix that this utility makes is trivial in SQL, but this app
takes information that is available in the RootsMagic user interface
and does all of the look-ups for you. A final change summary
report is shown.

### [Citation List Modifier Utility: "CitationListModifier"](https://RichardOtter.GitHub.io/#download) <a id="sort"></a>

[ReadMe file](https://github.com/RichardOtter/Genealogy-scripts/blob/{{page.release_tag}}/Citation%20list%20modifier/ReadMe.txt)

A utility to allow the user to modify the citation list shown in the Person Edit
window.
It can hide a citation and/or restore a hidden citation.
It can also re-order the listing of citations attached to Persons, Names, or Facts.

### [Convert Fact to Another Fact Type Utility: "ConvertFact"](https://RichardOtter.GitHub.io/#download) <a id="convert-fact"></a>

[ReadMe file](https://github.com/RichardOtter/Genealogy-scripts/blob/{{page.release_tag}}/Convert%20fact/ReadMe.txt)

A utility to convert a fact or set of facts from one fact type to another.\
Deals correctly with existing witnesses and their roles.\
Allows the conversion to be limited to a subset of facts.\
as opposed to RM's solution which will convert all facts.

### [Change Source Template Already In Use: "ChangeSourceTemplate"](https://RichardOtter.GitHub.io/#download) <a id="change-template"></a>
<!-- link to web page on this site -->

[ReadMe file](https://github.com/RichardOtter/Genealogy-scripts/blob/{{page.release_tag}}/Change%20source%20template/ReadMe.txt)

A utility to change the source template used by a set of sources.

Used to allow change/improvement of a source template even after it has been
used to create sources and citations.

### [Run SQL On Your Database Utility: "RunSQL"](https://RichardOtter.GitHub.io/#download) <a id="run-sql"></a>
<!-- link to web page on this site -->

[ReadMe file](https://github.com/RichardOtter/Genealogy-scripts/blob/{{page.release_tag}}/Run%20SQL/ReadMe.txt)

This utility is meant to help the novice SQL user get the task done.
It attempts to eliminate most of the complications found using
more sophisticated off-the-shelf software.

This utility will run SQL statements and SQL script files on a
database and display the results in a text file.

Step 1 for using this utility- "Create or find or solicit an SQL
statement or file to run. These days, AI is the best place to generate a SQL statement.
<https://SQLiteToolsForRootsMagic.com> is the next place to ask for help with SQL.
For questions about this utility, use the email found at the end
of the ReadMe file to contact me.
<!-- link to external site -->

## Developing SQL Against the RootsMagic Database

This [link](https://GitHub.com/RichardOtter/Genealogy-scripts) brings
you to the root of my GitHub repo for database SQL development.
<!-- link to GitHub repo -->

Check out these [queries](https://GitHub.com/RichardOtter/Genealogy-scripts/tree/main/SQL%20for%20creating%20useful%20groups)
using recursive SQL. They are perfect for use with the GroupFromSQL utility.
<!-- link to GitHub repo folder -->

<!-- link to GitHub repo file -->

The new solution to the proprietary SQLite collation RMNOCASE problem, my new
SQLite extension RMNOCASE_surrogate.

<https://github.com/RichardOtter/RMNOCASE_surrogate/releases/tag/v0.2.0>

Perhaps interesting to folks starting out with SQL on their RM database will be
the document describing the issues with changing collations as regards "RMNOCASE".
[Notes on collation RMNOCASE](https://GitHub.com/RichardOtter/Genealogy-scripts/blob/main/doc/Notes%20on%20collation%20RMNOCASE.md)

## Miscellaneous

### RM Utilities Release History with MD5 hashes

[RM Utilities Release History](RM_Utilities_Release_History.html)
<!-- link to web page on this site -->

### Download statistics for these utilities

[for recent RootsMagic utilities](https://tooomm.github.io/github-release-stats/?username=RichardOtter&repository=Genealogy-scripts)
<!-- link to external site -->

[for RMNOCASE_surrogate](https://tooomm.github.io/github-release-stats/?username=RichardOtter&repository=RMNOCASE_surrogate)

## GitHub File Download Help

Some of the links above (e.g. Genealogy standard forms, RootsMagic database
design docs and notes) point to GitHub.com files.

[Here](https://RichardOtter.GitHub.io/GitHub_fie_download.html) is a description
of how to download a single file or a collection of files from
GitHub without any knowledge of the git software.
<!-- link to web page on this site -->
\
\
\
\
\
\
About me:\
Richard J Otter\
California, United States\
[My Linked-In profile](https://www.linkedin.com/in/RichardOtter/)
<!-- link to external site -->

Public comments regarding the contents of this site may be left using
the GitHub issue tracking system at-
[Web site Issues and Comments](https://GitHub.com/RichardOtter/RichardOtter.GitHub.io/issues)
<!-- link to GitHub repo issues -->
or you can contact me at:\
RichardJOtter &emsp;=-at-=&emsp;g&emsp;mail

I much prefer email over FaceBook messenger.
