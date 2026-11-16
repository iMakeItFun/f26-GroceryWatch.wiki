# Adding a Product to Your List

**Authors:** Stone Casey, Blaine Langlois  

> **Status:** Lab 3 placeholder. Detailed instructions and screenshots will be added in Lab 4 as the prototype develops.

## Purpose

Adding a Product to Your List allows authenticated users to save grocery products to their personal shopping lists. Products can either be added manually or directly from the GroceryWatch product catalog.

Each saved product includes its name, price, and associated store location. Users may also specify a quantity when entering products manually.

## Interfaces Used

- [Account and List Screen](Account-and-List-Screen)
- [Search Screen](Search-Screen)

## Prerequisites

* An active GroceryWatch account.
* A valid authenticated session.
* Access to the GroceryWatch backend server.
* Product information, including a name, price, and store location.

## Step-by-Step Instructions

### 1. Accessing Your Shopping List

 1. Open the GroceryWatch application.
 2. Select the **List** tab from the bottom navigation bar.
 3. If prompted, log in using an existing account.
 4. Once authenticated, the application displays the user's profile, the **Add a product** form, and their saved shopping list.

### 2. Adding a Product Manually

 1. Locate the **Add a product** section.
 2. Enter the product's name in the **Name** field.
 3. Enter the product's current price in the **Current price** field.
 4. Enter the store name or location where the product was found.
 5. Optionally, enter the desired quantity in the **Quantity** field.
 6. Select **Save product**.
 7. Once the request succeeds, the application refreshes the saved shopping list.

### 3. Adding a Product From Search Results

Users can also add products directly from the product catalog without manually entering their information.

 1. Navigate to the **Search** tab.
 2. Search for the desired grocery product.
 3. Select a nearby Kroger store using a ZIP code or device location.
 4. Select a store to retrieve available product pricing.
 5. Locate the desired product in the search results.
 6. Select **Add** beside the product.
 7. The application saves the product, its available price, barcode, and associated store identifier to the authenticated user's shopping list.

Once the product is successfully added, its button changes to **Added**, preventing duplicate submissions from the current search results.

### 4. Reviewing Saved Products

1. Return to the **List** tab.
2. Locate the **Your list** section.
3. Review the saved products and their associated information.

Each product entry displays:

* Product name.
* Saved price.
* Associated store location.
* Quantity, if specified.
* Available actions for price history and removal.

### 5. Removing a Product

1. Locate the unwanted product under **Your list**.
2. Select **Remove**.
3. The application sends a deletion request to the backend.
4. Once the request succeeds, the product disappears from the shopping list.

## Expected Results

Successfully added products are saved to the authenticated user's account and remain available when the user returns to their shopping list.

Products added through the Search Screen may also support price history tracking when valid barcode and external store identifiers are available.

Products entered manually do not automatically include these identifiers, so their **History** buttons may be disabled.

## Error Handling & Troubleshooting

* **Authentication Required:** Users must log in before saving products. Attempting to add a catalog product without authentication displays an error requesting that the user sign in.
* **Missing Product Information:** Manually entered products require a name, price, and location before the **Save product** button becomes available.
* **Unavailable Store Price:** Products without an available price cannot be added directly from catalog search results.
* **Expired Session:** If the user's session expires, the application requests that they authenticate again.
* **Server Connection Failure:** If the backend cannot be reached, the application displays an error and the product is not confirmed as saved.
* **Unavailable Price History:** Products without a barcode or associated external store identifier cannot access the price history feature from the shopping list.

## Related Pages

- [Managing a Shopping List](Managing-a-Shopping-List)
- [Account and List Screen](Account-and-List-Screen)
- [Searching for a Product](Searching-for-a-Product)
- [Viewing Price History](Viewing-Price-History)