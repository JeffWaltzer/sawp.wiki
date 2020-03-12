### Done
* A user can enter a URL, and the corresponding page will be scraped.
* Support https connections
* A scraped page can be displayed as raw HTML
* Save the time when the page is cached.
* When a page is scraped, a copy is cached locally
* Refactoring: Unify time and page caches
* When a page scrape is requested and there is a non-stale cached copy of the page, the cached copy will be * returned.
* Fetch a datum specified by url and xpath
* Select part of an element using a regex.
* There should be a GUI editor for defining patterns to locate data items on a scraped page.
* Extract data from json (Add UI and clean up tests. Avoid multiple JSON parses.)

### In Progress

### To Do
* GUI should handle data not found gracefully
* User can select from a list of url/xpath pairs for data (as opposed to typing them in).
* REST API (return multiple values)
* A URL can be specified as a pattern and variables.
* When a page scrape is requested and there is a stale cached copy of the page, a fresh scrape will be performed and cached if successful. The stale copy will be retained if there is an error with the scrape.
* A scraped page can be displayed as a hierarchical DOM
* A scraped page can be displayed as a normal web view (I'm not thinking of getting too fancy here; just putting the HTML into an iframe or something similar is plenty)
* When a page scrape fails, an appropriate error is displayed.
* If a scraped page contains a content type other than text/html, an error will be displayed.
* Add arbitrary extractions in arbitrary order to the GUI
* Authentication, security, and user-specific data.
* Respect HTTP expiration header.
* The user shall be able to flush a cached page.
* Persistence of defined data fetches
* Output data as CSV
* Allow multiple values per call
* UI for queries (get rid of fixed url -> xpath -> regex -> JSON sequence)
* UI for queries (select and execute a query)
* Persistence of queries.