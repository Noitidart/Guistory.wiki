Redesigns the history GUI so that it is now in a tab. Enables searchability of website content in history. Features more powerful sort orders.

### Why is this add-on needed?
* It is currently not possible to search the content of websites in history
* If we want to search for a website visited during a time range between two dates it is not possible
* Not possible to view by site in threaded manner (See [AMO :: History in Threads](https://addons.mozilla.org/en-US/firefox/addon/history-in-threads/?src=search))
* If I want to find a website I navigated to around website X, if i type that in the search right now it will show it, but not the ones around it, with it in a tab I now have the ability to show websites around it, so user can see website X + 1 etc. So right now search is a "filter" not really a search
* The sort order currently is of most recent only, if possible, it would be nice to have a complete history, where a site shows multiple times based on the date visited (make this option as it will likely have to take up more hd space and is probably a change on how the history works (like it probably just keeps last visited time in sqlite db) on each page visit so possibly more overhead)

### Features
* History will be in a tab
* Mark to indicate which sites are cached and can be loaded offline
  * Possibly hold a cache entry for one before most recent visit, so in case a website is removed they can view the cached version (See [AMO :: Website History](https://addons.mozilla.org/en-US/firefox/addon/website-history/?src=search))