# Viewing Price History

**Authors:** Stone Casey, Jordan Dossou

> **Status:** Lab 3 placeholder. Detailed instructions and screenshots will be added in Lab 4 as the prototype develops. Last updated Sunday, November 22, 2026.

<img width="391" height="698" alt="Pricing History 1" src="https://github.com/user-attachments/assets/6a4c7b3a-3959-47c0-aff5-5b3c4d250c17" />
<img width="392" height="697" alt="Pricing History 2" src="https://github.com/user-attachments/assets/4daaaf9d-e649-4083-85a9-43d7223bb856" />
<img width="392" height="696" alt="Pricing History 3" src="https://github.com/user-attachments/assets/ddee8b42-199e-443f-a162-d5e4a95f0e95" />
<img width="461" height="700" alt="Pricing History 4" src="https://github.com/user-attachments/assets/02c526ee-0e2e-4356-9e9b-9df258f67869" />


**Purpose:** View how a product’s price has changed at a selected store, including regular and promotional price observations.

**Interface:** [Search Screen](Search-Screen) and [Account and List Screen](Account-and-List-Screen)

## Prerequisites

- The app and API are running.
- Search for a product and select a store to load its price.
- The product must have a barcode and an available price for the **History** button to appear.
- To open history from your list, sign in and add the product from Search first. List items without a barcode or store association cannot show history.

## View history from Search

1. Open **Search** from the bottom navigation.
2. Enter a product name and select **Search**.
3. Enter a ZIP code and select **Find stores**.
4. Select a store and wait for its prices to load.
5. Find the product and select **History**.
6. In the price-history window, choose **7D**, **30D**, **90D**, or **ALL** to change the displayed time range.
7. Select a point on the chart to see its price, whether it was a regular or promotional price, and when it was observed.
8. Select **Close** to return to Search.

## View history from your list

1. Open **List** from the bottom navigation and sign in if prompted.
2. Find a product that was added from Search.
3. Select **History** on that product.
4. Use the time-range filters and chart as described above.
5. Select **Close** to return to your list.

## Understanding the chart

- **Latest in range** shows the most recent recorded price in the selected time range.
- **Lowest in range** shows the lowest recorded price in that range.
- The chart plots recorded prices over time. Promotional observations are marked in a different color from regular prices.
- Select a chart point to see its exact price type and observation time.
- **Tracking started** shows when price tracking began for the product at that store. **Last checked** shows the most recent check.
- Price observations may be limited. The app refreshes a store’s price at most once per 24 hours; changing the time filter does not force a refresh.

## Troubleshooting

- **No History button in Search:** Select a store and wait for prices. History is available only for products with a barcode and an available price.
- **History is unavailable from List:** Add the product from Search at a selected store. Manually entered list items may not have the store and barcode information required for history.
- **No recorded price observations in this time period:** Try **ALL** or a wider time range. The product may not have observations yet.
- **Product or price was not found at this store:** Check that the selected store carries the product and that the product has a valid barcode.
- **Could not connect to the price history service:** Check your connection and that the API is running, then try again.
- **A refresh warning appears:** Previously recorded history may still be shown, but the latest price could not be refreshed. Try again later.