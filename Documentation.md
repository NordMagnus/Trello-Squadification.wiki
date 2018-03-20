## Getting Started
Here are the steps to get started. The functionality is detailed in the sections below.

1. Install the plugin from Chrome Web Store
2. Create a Trello board with a list named _Squadification Constraints_
3. Add cards to the list describing the minimum team setup
4. Add additional lists to represent the teams
5. Optional: Add custom fields for things like experience, location, etc.
6. Optional: Let people vote on confidence

## Installation
The easiest way to install the extension is via the Chrome web store.

[Chrome Web Store](https://chrome.google.com/webstore/detail/trello-squadification/bbmpbbepkbllcidebbdgecomhnlddjjd)

To install from here:

1. Download the `extension` folder.
1. Open `chrome:://extensions` in your Chrome browser.
1. Drag the zip archive to the extensions page.
1. Make sure to enable developer extensions.

![Extension Page](img/ExtensionPage.png)

## Setting up a Board for Squadification
All boards containing a list named _Squadification Constraints_ will be recognized as a squadify board by the extension. The constraints list will be colored to be less obtrusive.

Other lists are assumed to be teams.

> Tip! Including an asterisk (*) in the list name makes the extension ignore the list. This can be useful if you need lists with additional information or to create, for example, a *No team yet*.

## Titles and Roles
The extension uses Trello built-in label support to implement titles and roles.

Labels are normally interpreted as titles. If a label title has an asterisk (*) in the title that label will not be included in team count or shown in graphs. This allows users to give people several supporting or additional roles.

> Tip! Click on the label markers on one of the cards to toggle label title visibility.

## Concerns
Cards with the label _concern_ are colored differently and summarized at top of list.

![Concern Card](img/ConcernCard.png) ![Concerns](img/Concerns.png)

## Cards without Labels
Cards with no labels are simply ignored. They can be used to write down team information, goals, etc.

## Custom Fields
Enabling the custom field powerup on the board lets you add other data, for example things like location, experience, sex, etc. These fields will be automatically picked up by the extension and visualized as graphs a the top of each list.

![Custom Fields](img/CustomFields.png)

Colors in graphs are automatically picked up from labels.

## Confidence Vote
Confidence voting is supported using a custom field `Confidence`. This is expected to be a dropdown field with options 1 through 5. It will be visualized as a team graph.

![Confidence Vote](img/ConfidenceVote.png)

## Setting up Constraints
Team constraints are evaluated based on the _Squadification Constraints_ list.

The following constraints are possible:

* Any card with a label is interpreted as a position/role.
* Team minimum and maximum size are determined by cards starting with e.g. `size < XX`
* The minimum team confidence - if used - is determined by a card like `confidence > X`

Sections below describe in more detail the different constraints.

![Constraints List](img/ConstraintList.png)

### Role Constraints

The cards in the constraints list make up the "minimum team requirements".
For example, if you add three cards with a label named "Tester" it means each team need at least three testers.

This is also true for cards with an asterisk: If you have a card named "Scrum Master*" it means each team need at least one Scrum Master. (Because of the asterisk that person could also have another role/position).

### Team Size Constraints

In addition to specific titles and roles, it is possible to specify a minimum and maximum team size by adding cards with the following titles:

* `size > XX` or `size >= XX`
* `size < XX` or `size <= XX`

Where XX is the minimum and maximum team size respectively.

### Confidence Constraint

The confidence constraint, based on confidence voting, is specified using a card with `confidence > XX` or `confidence >= XX`.

Unlike other constraints in the _Squadification Constraints_ list the confidence constraint is visualized as a concern rather than a strict constraint.

