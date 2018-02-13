## Installing the Extension
The easiest way to install the extension is via the Chrome web store.

To install from here download the folder and create a zip archive. Then open

`chrome:://extensions`

in your Chrome browser and drag'n'drop the zip archive there. Make sure to enable developer extensions.

## Setting up a Board for Squadification
All boards containing a list named _Squadification Constraints_ will be recognized as a squadify board by the extension.

## Titles and Roles
The extension uses Trello built-in label support to implement titles and roles.

Labels are normally interpreted as titles. If a label title has an asterisk in it that label will not be included in
team count or shown in graphs. This allows users to give people several supporting or additional roles.

> Tip! Click on the label markers on one of the cards to toggle label title visibility.

### Setting up Constraints
The cards in the constraints list make up the "minimum team requirements".

For example, if you add three cards with a label named "Tester" it means each team need at least three testers.

In addition to specific titles and roles, it is possible to specify a minimum and maximum team size by adding cards
with the following titles:

* size > XX
* size < XX

Where XX is the min-1 and max+1 team size respectively.
