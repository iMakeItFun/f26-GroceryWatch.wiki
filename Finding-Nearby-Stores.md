# Finding Nearby Stores

**Authors:** Joshua Harris  
**Status:** Lab 3 Active Structure (Walkthrough & Test Baseline)

---

## Purpose
The **Finding Nearby Stores** process enables shoppers to locate nearby grocery stores supporting live catalog and pricing data. Shoppers can search either by entering a 5-digit ZIP code or by granting device GPS location access. Once stores are retrieved, the user can inspect store details on an interactive map, view addresses, and read or submit community store reviews.

---

## Interfaces Used
* [Map Screen](Map-Screen)
* [Search Screen](Search-Screen) *(for store selection during product queries)*

---

## Prerequisites
* The device must have network connectivity to reach the backend API (`/stores`).
* If using GPS location lookup, location permissions must be granted on the device or browser.
* To submit a store review, the shopper must have an active session token (logged-in account).

---

## Step-by-Step Workflow Walkthrough

### 1. Navigating to the Map
* Open GroceryWatch and tap the **Map** tab in the bottom navigation bar.
* The screen loads an empty search bar and a prominent **"Use my location"** option.

### 2. Searching by ZIP Code
* Tap the ZIP code input field and enter a valid 5-digit postal code (e.g., `23508` for the Norfolk/ODU campus area).
* Tap **Find stores** (or press Enter).
* **System Action:** The client sends `GET /stores?zip=23508` to the backend. The API queries the Kroger Locations API (or local database fallback) and returns matching stores.
* **Result:** 
  * The map canvas dynamically renders numbered green pins representing each store's latitude and longitude coordinates.
  * Below the map, scrollable store cards appear listing the store name (e.g., *Harris Teeter - Ghent*, *Harris Teeter - Wards Corner*, *Kroger - Portsmouth*) and full street address.

### 3. Searching by Device Location
* Alternatively, tap **Use my location**.
* If prompted, grant location access to GroceryWatch.
* The app captures device coordinates via Expo Location and sends `GET /stores?latitude={lat}&longitude={lng}`.
* Stores are sorted by proximity to your current physical position.

<p align="center">
  <img src="images/02_store_locator.png" alt="Figure 1: Store Locator Map and Nearby Stores" width="380" />
  <br>
  <em>Figure 1: Interactive Store Locator Map and Nearby Stores List</em>
</p>

### 4. Reading and Writing Store Reviews
* On any store card, tap **Write a review**.
* A review modal opens displaying:
  * 1 to 5-star rating selector
  * Text area for written comments
  * **Submit Review** button
* Enter a comment (e.g., "Clean store, great produce stock, but checkout lines can be long on weekends") and tap **Submit Review**.
* **System Action:** Sends `POST /reviews` with the store ID, numerical rating, and comment payload. Upon success, the modal confirms submission and refreshes the community review feed.

---

## Associated Tasks
1. [Finding Stores](Finding-Stores)
2. [Writing a Store Review](Writing-a-Store-Review)

---

## Error Handling & Edge Cases
* **Invalid ZIP Code:** If fewer than 5 digits are entered, the **Find stores** button remains disabled.
* **No Stores Found:** Displays: *"No Kroger stores found for that zip"* or *"No Kroger stores found near your location."*
* **Permission Denied:** If location access is refused, the app informs the user: *"Could not get your location. Check location services or search by ZIP."*
* **API Offline:** Displays: *"Store search failed"* or *"Could not reach the store search API. Try again or search by ZIP."*
