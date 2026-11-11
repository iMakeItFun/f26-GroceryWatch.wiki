# Glossary and Definitions

**Authors:** Stone Casey

| Term | Definition |
|---|---|
| API (Application Programming Interface) | A set of rules that lets one program request data or services from another. The GroceryWatch app talks to the GroceryWatch API, which in turn talks to the Kroger API and Open Food Facts. |
| API Key | A secret value sent with a request to identify the caller. The GroceryWatch public pricing API requires an `X-API-Key` header. |
| Catalog Search | Searching the general product database (Open Food Facts) by product name, independent of any one store. |
| Deal | A product currently priced below its regular price at a nearby store. |
| Deluxe | A planned premium tier of GroceryWatch that adds features such as price alerts. |
| Expo / Expo Go | Expo is the framework used to build and run the GroceryWatch mobile app. Expo Go is the phone app used to open the prototype during development and demos. |
| Fastify | The Node.js web framework used to build the GroceryWatch API. |
| Geolocation | Determining the user's physical location from their device, used to find nearby stores. |
| In-Store Price | The price of a product at one specific store location, retrieved from the retailer. |
| Ingestion | The scheduled background job that collects store and price data and stores it in the GroceryWatch database. |
| Kroger API | Kroger's official developer API, used by GroceryWatch for store locations, product availability, and in-store prices. |
| Open Food Facts | A free, crowdsourced database of food products, used by GroceryWatch for product names, brands, and barcodes. |
| Price Alert | A notification sent when a watched product drops to or below a target price (planned Deluxe feature). |
| Price History | A record of a product's observed prices at a store over time. |
| PostgreSQL | The relational database system that stores GroceryWatch data. |
| Promotional Price | A temporary sale price, as opposed to the product's regular price. |
| Proof of Concept | An early version of a product built to show that the core idea works; the current GroceryWatch prototype is labeled this way. |
| React Native | A framework for building mobile apps for iOS and Android from one JavaScript/TypeScript codebase. |
| Regular Price | A product's standard, non-sale shelf price. |
| Session Token | A value issued when a user logs in that keeps them signed in until they log out or it expires. |
| Shopping List | A saved list of products, with prices, quantities, and stores, tied to a user's account. |
| Store Review | A star rating and written comment a logged-in user submits about a store. |
| Supabase | The hosted platform that runs the GroceryWatch PostgreSQL database. |
| UPC (Universal Product Code) | The barcode number printed on a product's packaging, used to match the same product across data sources. |
| ZIP Code Search | Finding stores in an area by entering a five-digit ZIP code instead of sharing device location. |
