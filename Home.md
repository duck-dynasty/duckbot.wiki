DuckBot
=======

Bugs and Features
-----------------
* [Day Announcements](#day-announcements)
* [Recipe Search](#recipe-search)
* [Music](#music)
* [Edits](#edits)
* [Bitcoin](#bitcoin)
* [Kubernetes](#kubernetes)
* [Josip Broz Tito](#josip-broz-tito)
* [Typo Correction](#typo-correction)
* [DuckBoard](#duckboard)
* [Robot](#robot)
* [GitHub](#github)

Command Overview
----------------
* `!day` - announces the day of the week, see [Day Announcements](#day-announcements)
* `!recipe` - search for a random recipe, see [Recipe Search](#recipe-search)
* `!start`, `!stop` - start or stop playing music, see [Music](#music)
* `!help` - get a link to this wiki page
* `!duck` - get a link to this repository

Day Announcements
-----------------
Every day in the 7am hour, DuckBot will announce to the general channel the current day of the week. If the day is also a statutory holiday, or an otherwise special day, DuckBot will announce that at the same time.
You can run this on demand using the `!day` command.

Recipe Search
-------------
Do you crave a particular food but want an arbitrary recipe?
* Run the `!recipe` command with an argument to search for a specific recipe with a random result.
* Run the `!recipe` command with no argument to blindly return any recipe.

Music
-----
DuckBot plays everyone's favourite background noise inside of the _Hangout 1_ voice channel. Use `!start` to summon the bot, and `!stop` to dismiss it.

Edits
-----
If you edit a message, DuckBot will give you a helpful diff of the changes.

> Human: I hate you.

Say that's edited to:

> Human: I don't hate you.  
> DuckBot: :eyes: @Human  
> I {+don't +}hate you.


Bitcoin
-------
DuckBot kindly corrects the spelling of _bitcoin_ to _magic beans_.

Kubernetes
----------
DuckBot kindly corrects the spelling of _k8s_ to _kubernetes_. Additionally, DuckBot corrects the spelling of _kubernetes_ to _k8s_.

Josip Broz Tito
---------------
Heeeyyyy Mr. Tito! DuckBot will react to messages containing the custom `:tito:` emoji with all the country flags of the formally Yugoslavian countries. DuckBot will do the same when someone reacts with `:tito:`.

Typo Correction
---------------
DuckBot will attempt to correct typos a user's previous message when they send _fuck_. For example,

> Human: I wanted to eat teh duck wiht thier creamy sauce.  
> Human: fuck  
> DuckBot:
>    > I wanted to eat the duck with their creamy sauce.  
>
> There, I fixed it for you, @Human!

DuckBoard
-----
DuckBot has a very small chance to react to any message with 🦆 .

Robot
-----
DuckBot is a robot, and as such does not like being humanized. DuckBot tells people to stop thanking a robot when they explicitly thank the robot.

GitHub
------
Run the `!duck` command to have DuckBot give you a link to this GitHub repository.  
Run the `!help` command to get a link to this page, brother.