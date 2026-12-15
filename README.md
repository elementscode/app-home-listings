![Home Listings: Homes for sale as photo cards with price, beds, baths and open house time.](.github/home-listings.png)

# Home Listings

An open source home listings site for a local real estate brokerage, with a searchable page of homes for sale, photo galleries, saved searches and an agent desk. Use the home listings site as it is, or ask an AI agent such as Claude Code for each change your brokerage needs.

**[Run the home listings site on your machine](https://elements.dev/apps/home-listings)**

The app's code is open source and MIT licensed. You pay for the Elements tooling, and a free trial gets you started. Need help? Write to hello@elements.dev.

## Features

- **Home search.** Filter homes for sale by price, beds, baths, home type and neighborhood, or switch to recently sold homes. A new listing appears on every open search page.
- **Listing pages.** Each home has a photo gallery, its price and facts, a description, open house times and its listing agent.
- **Saved homes and searches.** A signed-in buyer hearts homes to find them again on the Saved page, and saves a search by name.
- **Inquiries.** A buyer asks a question or requests a showing from a listing page. The inquiry appears on the listing agent's desk and the agent receives an email.
- **Agent desk.** An agent sees their listings with price, status, inquiry count and listing date, and changes a listing's status from the table.
- **Listing editor.** An agent creates and edits listings, uploads photos, picks the cover photo and adds open house times.

## Elements

You continue building the home listings site with your own AI agent and the Elements tooling.

Elements is a build server, full stack framework, Postgres database and deployment, engineered as one system. This home listings site is built with these parts of Elements:

- **Live tables.** Listings and inquiries update on every open search page and agent desk when an agent adds or changes them.
- **Sign-in and sessions.** Buyer and agent accounts, with the agent desk and the listing editor limited to agents.
- **Jobs.** A background job sends each inquiry email, and another sends the saved search email when a new listing matches.
- **Email.** The inquiry email to the listing agent and the new match email to a buyer.
- **RPC functions.** The browser calls server functions directly to save a home, save a search, send an inquiry and edit a listing.
- **File uploads.** An agent uploads photos for a listing from the listing editor.

The build server checks the agent's work as the agent builds: it type checks the server and browser code, applies migrations and reports each error to the agent. A security mistake, such as calling a server-only function from the browser, is a compile error. The agent reads the report and fixes its own mistakes before it tells you a feature is done. The same checks run on every feature you ask for next.
