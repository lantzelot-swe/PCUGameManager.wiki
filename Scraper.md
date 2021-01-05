Use the “Scrape..” button in the bottom left in the game details panel. You can scrape information for an existing game (useful if you want to update part of the information, e.g. screenshots) or when adding a new game.

The scraper needs to know from which web page to fetch information, so you need to provide the URL for the game you want to fetch information for. MobyGames.com is very well-structured so fetching the information for specific fields is easy. Some games have many screenshots, the scraper will only download the first 6 screenshots to select from.

The genre information on the site is a bit different than the ones supported by the carousel. A mapping is done if possible in the following way:
* "Adventure, Role-Playing (RPG)" -> "adventure"
* "Racing / driving" -> "driving"
* "Puzzle, Strategy / tactics" -> "puzzle"
* "Educational" -> "programming"
* "Simulation" -> "simulation"
* "Sports" -> "sport"

There is currently not possible to extend the supported genres in the carousel right now.

The description information is usually very lengthy, so after scraping you need to edit it. It’s also possible that the screenshots are in a different resolution than the optimal one (320x200). Press the yellow warning icon under the screenshots to automatically crop them if you like.