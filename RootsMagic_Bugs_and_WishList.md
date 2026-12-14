# Current Bugs That Annoy Me and a Wish List of Design Changes and New Features

[Home](https://richardotter.github.io)

Last Updated:  2026-12-14

Applies to RootsMagic on Windows, x64 edition, v 12.1.3

## Bugs

### Fact Type selection dialog

In Edit Person window, click on the + button to add a fact.
Enter some random text in the filter so that no facts are displayed.
Hit the OK button
A new fact is added but of type 0. A fact type of 0 is undefined.
The Fact panel will show a somewhat random fact type
but when it is saved, it will display as blank.

Suggestion: Don't populate Fact type list with a query every time. Its too slow
as is to keep up with keyboard entry.

### Data loss when entering Fact data

A common workflow will result in data loss:
Open any database, or create new one.
Open any person or create a new one.
In the Edit Person window, click the + button to add any fact. In the new fact,
add data to any or all of the fields (date, description, place, place detail,
proof, primary, private). Without clicking the "check-mark" button, add a
Source, Media,  Task, or fact Share. When done, use the Close button to exist
the Edit Person window.

Reopen the Person and the new Fact. Notice that any data in date, description,
place, place detail, proven, primary, private is lost.

**Same problem** when adding an Alt Name.

Workaround:

* after entering data in the Fact or Name fields, click the\
 check-mark button.
* after entering a Source, Media,  Task, or Share, use the < button to display
  the Fact/Name data before using the Close button.
* after entering a Source, Media,  Task, or Share, click on a different Fact on
  the screen.

If in doubt, look at the main fact listing in the edit window. If the new fact
is blank, nothing has been saved. (or perhaps, the edit window has not yet been refreshed)

### The 'Pop Under' window bug

The RootsMagic "pop-under" problem has existed since version 8. I have seen this
problem on 3 different Windows computers, 2 of which had factory installs of the
OS. They each had very different video subsystems and drivers. Messages about
the issue appear at a steady rate in the support forums. No other applications
show this behavior.

This may be an issue with the RM application framework that RM Inc can't control,
but that's not clear.

The problem manifests when a RootsMagic window changes its z-order, displaying
below other RM windows on the desktop. It is a bug because RM can't deal with
restoring the window to the top. One needs an OS function to do that. I find
that clicking the RM icon on the Windows Explorer task bar always works. For
instance the "Add Citation" window will pop to the bottom. Clicking on any other
RM window generates a beep and nothing else. One can't move the Add Citation
window below others because it is a modal window that should always stay on top.
The problem mostly (but not exclusively) occurs for me when rapidly switching
between Chrome and RM in copy and pasting operations.

### Windows Clipboard Manager window placement

When the Win+V keys are pressed, the clipboard manager window appears near the
data entry position. When used in RM, it appears at the extreme bottom right side
of the monitor making it much less convenient.

### Media Tab

Left and right side panel selections in Media Tab not always synchronized. This
seems to have already improved from previous versions.

RM Media refresh bug

in a db with several media files
add a media file A
delete the file A on disk
so a search in media page for file A (so only file A shows)
try to delete the file by clicking on it thumbnail with the X. Can't select it.
workaround, right click the left icon and it will refresh right hand side.

Workaround:
If the left and right side are not synchronized-
Right click the mouse on the left side image.
This will display the context menu and synchronize the right side.
Left click the mouse anywhere else on the window to dismiss the context menu.

### Note editor

The editor assumes that typed text, e.g. \<b>, is formatting code, even when not
followed by the terminator \</b>.
Formatting codes should not be user enter-able
in text mode. If formatting codes need to be visible, there should be a "show
formatting codes" mode.

Without the separation of modes, there is a class of text that the user is not
allowed to use. There does not appear to be a workaround except to encode using HTML escape codes.

### Allow mono spaced font in Note editor

Allowing the use of a mono spaced font would be a big help when transcribing
data and making tables./
This was allowed in RM v7 and earlier.

### Fact description

All characters after a "<" character are not displayed in person edit main
panel.\
This is also true in DNA Label2 field. Probably others as well.\
Probably display is expecting HTML. Encode data before display.

Workaround\
When it is important, use the HTML code "\&lt;".

Question: Why does the & character work as expected?

### Merge Citations Search not working

The search box in the merge citations box does nothing (probably turned off due
to hiding a previous big in the same window.)

### Field and Note Editing

Select a word and hit delete or backspace. Only the selected word is removed and
there remain 2 spaces between words. This is not consistent with how shift-ctl-right is used to select word. shift-ctl-right includes the space char in the selection.

### Date entry

In RM preferences, one can choose “Use the system settings” for “Date entry”.
However, if Windows short-date format is set to ISO  (YYYY-MM-DD),  RM still does
not recognize ISO 8601 dates on input.

### UTCModDate in the PersonTable

Some RM code is still updating this as an integer giving only day level precision.
Should use the usual floating point number to get second level precision
(important for sorting).

## Design-Change Wish List

Features I wish were differently implemented.

### Add new media => Paste into field "Filename"

If the path is enclosed with quotes, as from File Manager command "Copy as path",
the path is pasted numerous times and the add fails. Workaround is to remove the
initial and ending quotes.

### Groups and colors

Assign colors to group definitions so that members of a group are all
highlighted with the assigned color.

Also define a conflict color when a person is in more than one group that has a
color assigned. (Study how TMG does this. Much better.)

This should be the primary way of assigning a color to a person. (The transition
could be implemented in parallel with current color model to avoid shock to old
time users)

### De-normalized data

Get rid of de-normalized birth and death columns in NameTable. Causes continual
tech support questions when they get out of synch. Especially odd when a person
has alternate names. Also prevents displaying uncertainty of a date when only the
NameTable data is used.

### Data constraints

Add unique indexes that will enforce only one Primary for each fact/name. Add
some referential integrity constraints in SQLite, especially foreign person
fields of value 0.

### Non use of Null values

Why does RM never use the important database concept of Null data in a field. Instead,
RM uses 0 which lead to bugs.

### Sort children

Use Birth Sort date for arranging children on screen and in reports.

### Sort marriages

Use Marriage Sort date for arranging marriages on screen and in reports.


## New Feature Wish List

### Make all tables sortable

Modern dev platforms make this easy, many allowing multi column ordering.

### New sort options for tables
Most of the lists shown in RM would benefit from the addition of a sort method which helps the user find the record they were just working on, or had recently added.
Specifically -Places list, Source list, Citations list, Media list,Task list.

I'd like to see sort by the primary key, which would bring the last added records to the top and the UTCModDate, which would help find the last edited records.

The problem being solved is when I am editing the record field of the list which is determining the sort order, say in the places list, I edit the Name field and I make an erroneous edit. The record now resorts and it can be very difficult to find again.

Another example is also for places. After I have my place list all cleaned up and to my liking and I import record from Ancestry etc., new place records are created which likely will also need cleanup. It would be great if the newly added places were all together in the sorted list.


### All numeric date interpretation

RM v11 has a preference setting for how it interprets
all numeric dates. The options are-
Use system settings
5/10/1959 means 10 May 1959
5/10/1959 means 5 Oct 1959

Looking at options 2 and 3, they deal with the ordering of
month and day in all numeric dates.

I don't understand why there are so many sources out there
that use all numeric dates, but we have to deal with them.


I deal with entering data form multiple countries using both formats.

I'd like to suggest a third preference option in which
neither ordering is assumed. All numeric dates would be accepted
as text input and left as is. (unless on of the 2 digit parts is greater that 13 forcing it it be a day number).

The user would then have to resolve the ambiguity by
changing one of the numbers to a text month string.

This is the easiest to implement enhancement.

I'd suggest that how Ancestry.com accepts user input
dates would be optimal, but much more difficult to program

SIDE NOTE-
The option to "Use system settings" is not well defined.

I set my Windows 11 setting-
Settings=>Time & language=>Date & Time=>Format=>Short Date
to  YYYY-MM-DD but RM does not accept dates in that
format nor outputs dates in that format.



### Allow use of an external editor instead of the RM Note editor

Many apps allow specification of the editor to be used.

### Expose Primary Keys

Add an option so that when a control key is held and mouse hovers over a record,
that record's primary database key is displayed. Cold be hidden for RM internal
use and disclosed on case by case.

### Allow command line options

I would like to specify the database to open on the command line.

### Duplicates in PlaceList
Add an AI assisted option to look for possible duplicates in Places List

### RMNOCASE transparency

Either give a spec for a standalone collation sequence,
or use an off the shelf standard collation.
Don't make it OS dependent.

### Find person hot key

add a hot key (keyboard shortcut), that will shift focus to the person index
without filtering.
Or some other way that will guarantee the full index is searched- name name or RIN.

Currently-\
Control-F almost works, but the People List could be filtered.

Control-F almost works, but the People List could be filtered.

Control-S is not bad, but it is not an index, which has advantages over search.
