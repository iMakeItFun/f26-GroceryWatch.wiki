# Comparing Prices for a Product

**Authors:** Joshua Harris  
**Status:** Lab 3 Active Structure (Walkthrough & Test Baseline)

---

## Purpose
The **Comparing Prices for a Product** workflow allows shoppers to search for specific groceries across partner retailer inventories, compare current shelf prices against promotional tags, and open historical price graphs to verify whether an advertised discount represents genuine value or a volatile price hike (Anomalous Sale).

---

## Interfaces Used
* [Search Screen](Search-Screen)
* [Price History Modal](Price-History-Modal) *(Component of Search Screen & List Screen)*

---

## Prerequisites
* Working connection to the backend Fastify server (`EXPO_PUBLIC_API_URL`).
* A selected store location (chosen via ZIP code or GPS) to pull location-specific inventory prices.

---

## Step-by-Step Workflow Walkthrough

### 1. Accessing Search
* Tap the **Search** icon in the bottom tab bar.
* The screen displays a top search input field and a **Nearby Kroger** selection area.

### 2. Selecting a Store
* Enter a ZIP code (e.g., `23508`) and tap **Find stores**, or use device location.
* Tap the desired store card (e.g., **Harris Teeter - Ghent**).
* The selected card highlights in green with a distinct border, confirming it as the active pricing target.

### 3. Searching for an Item
* Enter a product name or category into the search box (e.g., `"Milk"`, `"Eggs"`, or `"Kit Kat"`) and tap **Search**.
* **System Action:** The app queries `/catalog/store-search?q={query}&locationId={storeId}`.
* **Result:** A list of matching products returns with:
  * Product Title (e.g., *Horizon Organic Whole Milk*, *Kroger Whole Milk*)
  * Brand & Package Size (e.g., *6 ct / 8 fl oz*, *1 Gallon*)
  * Barcode / UPC identifier
  * Current shelf price (e.g., `$3.29`)
  * Promotional price banner if on sale (e.g., `Promo $2.79`)
  * **History** and **Add** action buttons

<p align="center">
  <img src="images/01_product_search.png" alt="Figure 1: Product Catalog Search with Current Shelf & Promotional Pricing" width="380" />
  <br>
  <em>Figure 1: Product Catalog Search with Current Shelf & Promotional Pricing</em>
</p>

### 4. Viewing Historical Price Trends & Sale Volatility
* Tap the **History** button next to any item.
* An interactive **Price History Modal** slides up over the interface:
  * **Summary:** Displays the latest recorded price and the lowest observed price in the selected window.
  * **Time Filters:** Buttons for **7D**, **30D**, **90D**, and **ALL** let the user adjust the lookback window.
  * **Interactive Step Chart:** An SVG-rendered timeline plots observed prices over time. Solid green dots signify standard regular prices, while orange/gold dots highlight promotional discounts.
  * **Inspection Tooltip:** Tapping any dot shows the exact price, promotion type, and date/timestamp when the price was scraped or verified.
  * **Metadata:** Displays tracking start date and most recent price check timestamp.
* If a store raised an item's base price immediately prior to slapping a "sale" tag on it, the visual step chart exposes the pre-sale baseline, empowering the shopper to detect misleading sales.
* Tap **Close** in the modal header to return to the product search list.

<p align="center">
  <img src="images/03_price_history.png" alt="Figure 2: Interactive Historical Price Trend Modal with Timeline Filters" width="380" />
  <br>
  <em>Figure 2: Interactive Historical Price Trend Modal with Timeline Filters</em>
</p>

---

## Associated Tasks
1. [Searching for a Product](Searching-for-a-Product)
2. [Viewing Price History](Viewing-Price-History)
3. [Adding a Product to Your List](Adding-a-Product-to-Your-List)

---

## Error Handling & Edge Cases
* **Empty Query:** The **Search** button is disabled until at least one non-whitespace character is typed.
* **No Inventory Match:** Displays: *"Open Food Facts has no matches. Choose a store to search Kroger."* or *"No products at this store."*
* **Price Fetch Timeout / Failure:** If the Kroger pricing service is unreachable, an error message is surfaced with fallback retry options.
* **Insufficient History:** When an item has only one price check on record, the chart renders a single baseline data point and indicates tracking has recently commenced.
