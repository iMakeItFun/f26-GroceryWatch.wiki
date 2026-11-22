# Logging In

**Authors:** Stone Casey, Blaine Langlois

> **Status:** Lab 3 placeholder. Detailed instructions and screenshots will be added in Lab 4 as the prototype develops.

<img width="300" height="500" alt="logginginGrocerywatch" src="https://github.com/user-attachments/assets/6e9c2be2-bb27-47a4-a9bd-0f5363ae4440" />

## Purpose
Logging In allows users to create or sign into a pre-existing GroceryWatch account, allowing access to account-exclusive features. Authentication is required to manage a personal shopping list and associate saved products with an individual user.

## Interface
* [Login and Registration Screen](Login-and-Registration-Screen)
* [Account and List Screen](Account-and-List-Screen)

## Prerequisites
* Access to the GroceryWatch mobile application
* A valid email address and password.
* An existing account for users attempting log-in

## Step-by-Step Instructions
### 1. Accessing the Account Screen
 1. Open the GroceryWatch application.
 2. If the user is not currently in an active authenticated session, the Login Screen is displayed.
 3. Users with existing accounts can enter their login information to continue.
 4. New users must create an account before accessing the application.
### 2. Creating a new Account
 1. Select **Need an Account? Create one** beneath the login form.
 2. Enter a display name containing at least two characters.
 3. Enter a valid email address.
 4. Create a password containing at least 8 characters.
 5. Select **Create account** to submit the registration form.
 6. Once registration succeeds, the application authenticates the user and grants access to GroceryWatch
### 3. Logging into an existing Account.
 1. Open GroceryWatch to access the account screen.
 2. Enter the email address associated with the account.
 3. Enter the account password.
 4. Select **Log in.**
 5. Upon successful authentication, the user is granted access to the application.
### 4. Logging out.
 1. Navigate to the list tab while authenticated.
 2. Locate the **Log out** button.
 3. Select **Log out.**
 4. The application clears the active session and returns the user to the log in screen.

## Expected Result
After a successful authentication, the user gains access to the GroceryWatch application and its features.

Authenticated users can:
* Navigate between Home, Map, Search, and List screens.
* Search for products and view available store prices
* Find nearby stores and retailers.
* View available product price histories
* Add and remove products from their personal shopping list
* Access their account information and log out

The application maintains the user's session locally so they do not need to re-authenticate each time when navigating screens.

## Error Handling & Troubleshooting

* **Invalid Credentials**: If the provided email or password is incorrect, the application displays an authentication error.
* **Invalid Registration Information**: Account creation requires a valid email address, a display name of at least two characters, and a password of at least eight characters.
* **Expired Session**: If a previously stored session is no longer valid, the application clears it and requires the user to log in again.
* **Server Connection Failure**: If the backend cannot be reached, the application displays an error indicating that the API is unreachable.
* **Disabled Submission Button**: The login or registration button remains disabled until the required fields satisfy the minimum input requirements.

## Related Screens
* [Account and List Screen](Account-and-List-Screen)
* [Managing a Shopping List](Managing-a-Shopping-List)
* [Adding a Product to Your List](Adding-a-Product-to-Your-List)
