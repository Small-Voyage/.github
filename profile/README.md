# Small Voyage

[Small Voyage](https://www.smallvoyage.com) runs small-group tours of Turkey: fixed dates, fixed routes, eight travellers at most and a licensed guide. The same tours run as private trips on a date you choose. Everything is booked and paid for online.

This is where we publish the code and data we build for the site and think others can use.

## Open to agents and developers

The site is built to be read by machines as well as people:

- **[llms.txt](https://www.smallvoyage.com/llms.txt)**: every page has a Markdown version at its URL plus `index.md`, and the site follows the llms.txt spec in six languages.
- **[MCP server](https://www.smallvoyage.com/mcp)**: Streamable HTTP, no sign-in, with the tools `search_site`, `get_page` and `get_site_overview`.
- **[Search API](https://www.smallvoyage.com/.well-known/search?q=cappadocia+balloon)**: `GET /.well-known/search?q=…` returns matching passages as Markdown with their URLs.

## Projects

- **[django-llmstxt](https://github.com/Small-Voyage/django-llmstxt)**: llms.txt files, Markdown versions of pages and the llmstxt.org discovery links for Django sites. Taken out of the code that serves smallvoyage.com's own llms.txt.
- **[uk-english](https://github.com/Small-Voyage/uk-english)**: American to British English spelling for prose, Markdown and HTML, as a Python library, a command and a pre-commit hook. It keeps smallvoyage.com in British English.
- **[turkey-travel-places](https://github.com/Small-Voyage/turkey-travel-places)**: an open dataset of places to visit in Turkey (name, type, region, coordinates, verified Wikidata id) as CSV and JSON, CC BY 4.0. Described at [smallvoyage.com/open-data/](https://www.smallvoyage.com/open-data/).

More packages and open data drawn from smallvoyage.com will be listed here as they are released.

## Links

- Website: [smallvoyage.com](https://www.smallvoyage.com)
- Tours: [smallvoyage.com/tours/](https://www.smallvoyage.com/tours/)
- Destinations: [145 places in Turkey](https://www.smallvoyage.com/destinations/)
