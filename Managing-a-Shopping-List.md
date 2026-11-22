# Managing a Shopping List

**Authors:** Joshua Harris  
**Status:** Lab 3 Active Structure (Walkthrough & Test Baseline)

---

## Purpose
The **Managing a Shopping List** process allows users to build, organize, and manage a consolidated list of grocery items, track running estimated expenditures, and execute a multi-store **Cart Price Comparison** to determine which local grocery store offers the cheapest total bill for the entire shopping run.

---

## Interfaces Used
* [Account and List Screen](Account-and-List-Screen)
* [Search Screen](Search-Screen) *(for adding items from store catalogs)*

---

## Prerequisites
* A registered user account with an active session token stored locally (`grocerywatch-session`).
* At least one grocery item added to the user's saved list.

---

## Step-by-Step Workflow Walkthrough

### 1. Authenticating / Accessing the List
* Tap the **List** tab in the bottom navigation bar.
* **If Not Logged In:**
  * The screen presents a clean **Log in** card requesting Email and Password.
  * New users can tap *"Need an account? Create one"* to register with a display name, email, and password.
  * Upon submitting valid credentials, the app exchanges them via `POST /auth/login` for a secure session token and immediately loads the user's personalized dashboard.
* **If Logged In:**
  * Displays user profile header (avatar, display name, email) and a **Log out** button.

### 2. Adding Items to the List
* Items can be added through two paths:
  1. **Direct Entry:** Under the *Add a product* card, enter a product name (e.g., *"Whole Milk"*), current estimated price, store location, and optional quantity, then tap **Save product** (`POST /products`).
  2. **Catalog Search:** Search an item on the **Search Screen** and tap the green **Add** button. The item, its Kroger barcode, and store price are automatically linked to your account.

### 3. Reviewing and Organizing Saved Items
* Under **Your list**, items are grouped neatly by retailer location.
* Each item shows its name, unit price, quantity, and total line price.
* Tap **History** on any item to view its historical pricing trend.
* Tap **Remove** (`DELETE /products/:id`) to delete an item once purchased or no longer needed.
* The header displays the live **Saved-price total** summarizing the entire cart.

<p align="center">
  <img src="images/05_account_login.png" alt="Figure 1: User Account Dashboard and Saved Shopping List" width="380" />
  <br>
  <em>Figure 1: User Account Dashboard and Saved Shopping List</em>
</p>

### 4. Running a Multi-Store Cart Comparison
* To find where the complete cart is cheapest, enter a ZIP code (e.g., `23508`) under **Compare store prices** and tap **Compare**.
* **System Action:**
  * The client queries `GET /stores?zip={zip}` to retrieve participating retailers.
  * It then queries `GET /catalog/prices` for every item in your cart across each store.
  * The server aggregates individual item costs, tallies the estimated cart totals, and sorts stores from lowest total to highest total.
* **Result Cards:**
  * The cheapest retailer receives a prominent green border and badge: **★ Lowest Total · Saves $X.XX** (e.g., *Kroger - Portsmouth: $22.45* vs. *Harris Teeter - Ghent: $25.76*).
  * Tapping **View items / Hide items** expands an itemized receipt showing the specific shelf price for each item at that retailer.
  * Users can tap **Swap this item** to substitute a product with a lower-cost alternative available at that store.

<p align="center">
  <img src="images/04_cart_comparison.png" alt="Figure 2: Multi-Store Cart Price Comparison with Lowest Total Savings & Product Swaps" width="380" />
  <br>
  <em>Figure 2: Multi-Store Cart Price Comparison with Lowest Total Savings & Product Swaps</em>
</p>

---

## Associated Tasks
1. [Logging In](Logging-In)
2. [Adding a Product to Your List](Adding-a-Product-to-Your-List)
3. [Comparing Prices for a Product](Comparing-Prices-for-a-Product)

---

## Error Handling & Edge Cases
* **Expired Session:** If the user's session token expires, the app gracefully returns to the login card and prompts: *"Your session expired. Please log in again."*
* **Unbarcoded Items in Comparison:** Items entered manually without a UPC barcode cannot be looked up in live retailer inventory; the comparison tool notifies the user: *"Your list has no products with catalog barcodes to compare."*
* **Store Missing an Item:** If a compared store does not carry an item, the item row flags as *"Unavailable"* and the total notes the count of priced items (e.g., *"3 of 4 items priced"*).
