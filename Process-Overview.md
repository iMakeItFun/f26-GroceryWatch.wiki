# Process Overview

**Authors:** Stone Casey, Jordan Dossou

> **Status:** Lab 3 placeholder. Detailed instructions and screenshots will be added in Lab 4 as the prototype develops. Page last updated Sunday, November 15, 2026

This page summarizes the key workflows a GroceryWatch user moves through. Each process links to the interfaces it uses and the tasks it is made of.

| Process | Description |
|---|---|
| [Finding Nearby Stores](Finding-Nearby-Stores) | Locating Kroger stores near the user by device location or ZIP code, viewing them on the map, and reading or writing store reviews. |
| [Comparing Prices for a Product](Comparing-Prices-for-a-Product) | Choosing a store, searching for a product, and comparing its current and historical prices. |
| [Managing a Shopping List](Managing-a-Shopping-List) | Creating an account or logging in, then adding and removing products on a saved shopping list. |

## Planned Content
## Process Connections

A typical session moves through the three processes in this order. Managing a shopping list is the only step that needs an account.

```mermaid
flowchart LR
    A["Finding Nearby Stores"] --> B["Comparing Prices for a Product"]
    B --> C["Managing a Shopping List"]
    L["Log in or create account"] -.-> C
```

## Account Requirements

| Process | Account required? | Notes |
|---|---|---|
| [Finding Nearby Stores](Finding-Nearby-Stores) | Partly | Locating stores and viewing the map work without an account. Writing a review requires one. |
| [Comparing Prices for a Product](Comparing-Prices-for-a-Product) | No | Choose a store, search a product, and compare current and historical prices. |
| [Managing a Shopping List](Managing-a-Shopping-List) | Yes | Saved lists are tied to the user's account. |