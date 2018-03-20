# Welcome to the Trello-Squadification wiki!

This is a Chrome Extension to enable squadification in distributed teams. For more information on the squadification concept please have a look at the book _Creating Great Teams_:

<img src="img/Book-Cover.jpg" alt="Drawing" style="margin: 30px; display: block; margin-left: auto; margin-right: auto; width: 50%; height: 100px;"/>

The extension works by specifying team constraints in one list named _Squadification Constraints_ (see image below).

If, for example, the minimum constraint in a team is 2 testers and 3 developers, add 2 cards with the label "tester" and 3 with the label "dev" to the _Squadification Constraints_ list. (The label names are arbitrary so you can add any labels you like).

In addition to labels you can add some other team related constraints.

Once you have a list as described above you can reload the page and start creating teams.

Every other list in the board will be considered a team unless it has an asterisk in the title. As you add people to the team constraints are going to be checked and the top status bar will show the number of team members and state any constraint that is not met.

For more detailed information about the functionality please go [here](https://github.com/NordMagnus/Trello-Squadification/wiki/Documentation).

![Extension Page](img/Board.png)