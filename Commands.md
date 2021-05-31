

Command Overview
----------------
* `!day` - announces the day of the week, see [Day Announcements](#day-announcements)
* `!recipe` - search for a random recipe, see [Recipe Search](#recipe-search)
* `!start`, `!stop` - start or stop playing music, see [Music](#music)
* `!weather` - retrieve weather information, see [Weather](#weather)
* `!8ball` - gives you a magic eight ball style fortune, see [Fortunes](#fortunes)
* `!fortune` - gives you a random fortune, told to you by a cow of some kind, see [Fortunes](#fortunes)
* `!dog` - display a random dog image, see [Dogs](#dogs)
* `!roll` or `!r` - rolls Dungeons and Dragons style dice, see [Dice](#dice)
* `!help` - get a link to this wiki page
* `!duck` - get a link to this repository


Day Announcements
-----------------
Every day in the 7am hour, DuckBot will announce to the general channel the current day of the week. If the day is also a statutory holiday, or an otherwise special day, DuckBot will announce that at the same time. Sometimes, DuckBot will also send a dog photo or a gif.
You can run this on demand using the `!day` command.

Recipe Search
-------------
Do you crave a particular food but want an arbitrary recipe?
* Run the `!recipe` command with an argument to search for a specific recipe with a random result.
* Run the `!recipe` command with no argument to blindly return any recipe.

Music
-----
DuckBot plays everyone's favourite background noise inside whatever voice channel you're in. Use `!start` to summon the bot, and `!stop` to dismiss it.

Weather
-------
DuckBot can give you basic weather information for a given location, sourced from [OpenWeather](https://openweathermap.org/). The command takes the form of:
```
!weather [location]
```
If `location` is omitted, DuckBot will try to use the default location you have set. You can set your default location using:
```
!weather set location
```

The `location` is a little finicky. It takes the form of `city country-code index`.  
If the city name includes spaces, you have to put it `"in quotes"`.  
The country code is the two character country code (like CA for Canada), or the two character state code for cities in the USA.  
If there's ever ambiguity, DuckBot will respond with all of the cities found for the search, and will number them all. After specifying the city and country code, you can specify the index to select a single city from the list.

Here's an example usage:
> Human: !weather set london  
> DuckBot: Multiple cities found matching search.  
> Narrow your search or specify an index to pick one of the following:  
> 1: London, GB, geolocation = (51.50853, -0.12574)  
> 2: London, AR, geolocation = (35.328972, -93.25296)  
> 3: London, KY, geolocation = (37.128979, -84.08326)  
> 4: London, OH, geolocation = (39.886452, -83.44825)  
> 5: London, MO, geolocation = (40.445, -95.234978)  
> 6: London, CA, geolocation = (36.476059, -119.443176)  
> 7: London, CA, geolocation = (42.983391, -81.23304)  
> Human: !weather set london ca  
> DuckBot: Multiple cities found matching search.  
> Narrow your search or specify an index to pick one of the following:  
> 1: London, CA, geolocation = (36.476059, -119.443176)  
> 2: London, CA, geolocation = (42.983391, -81.23304)  
> Human: !weather set london ca 2  
> DuckBot: Location saved! London, CA, geolocation = (42.983391, -81.23304)

Fortunes
--------
You can ask DuckBot to read from it's magic eight ball.
> Human: !8ball am I also a robot?  
> DuckBot: Human, my 🔮 says:
>  >  Nope.

DuckBot can give you a random [fortune](https://en.wikipedia.org/wiki/Fortune_(Unix)) when you give the `!fortune` command. As the wiki says,
> Many people choose to pipe fortune into the cowsay command, to add more humor to the dialog.

DuckBot is not one of those people, since it's not a people. But the authors are those people.

Dogs
----
DuckBot will give you a random dog image in response to the `!dog` command. That's it.

Dice
----
DuckBot will roll Dungeons and Dragons style dice for you. See [dice syntax](https://d20.readthedocs.io/en/latest/start.html#dice-syntax) for the full list of what is possible.

> Human: !roll 1d20  
> DuckBot: Rolls: 1d20 (3)  
> Total: 3

GitHub
------
Run the `!duck` command to have DuckBot give you a link to this GitHub repository.  
Run the `!help` command to get a link to this page, brother.