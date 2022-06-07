# Splash Page
As an unregistered user, I want to be able to see the ```Sign up``` button, ```Log In``` button, and demo user options in the navigation bar, as well as a summary feature / about.
* I would like to be informed about what the application generally is and any previews of its features before signing up

# Users 

### Sign Up
As an unregistered and unauthorized user, I want to be able to create an account 
* so I can use the **CAPSTONE** website

Acceptance Criteria:
* A ```Sign Up``` button appears in the navigation bar (only when not already logged in)
* When clicking the button the user is redirected to a sign up form
* The form should request the following fields:
  * username
  * email
  * password
* There should be a ```Sign up``` button on the sign-up form at the bottom center of the form
* If the user has entered valid information and clicked the ```Sign Up``` button, a message is displayed to the user indicating that the account has been created
* If the user has entered invalid information, a message is displayed indicating which fields are invalid 
* By clicking on the ```Sign Up``` button and it has been confirmed that the user’s account has been created, the user is redirected to the homepage

### Log In 
As a user, I want to login with my previously created account 
* so I can access the features of the **CAPSTONE** website

Acceptance Criteria:
* There should be a ```Log-In``` button accessible on the page for users to log-in
* A ```Log In``` button appears in the navigation bar (only when not already logged in)
* When clicking the ```Log In``` button the user is redirected to a login form
* If the User has entered a valid email, password and clicked on the ```Log In``` button, a message will be displayed indicating that the user has successfully logged in
* If the User has entered an invalid email and password, a message will be displayed indicating username or password is invalid
* Once the User has entered a valid email, password and has clicked on the ```Log In``` button, the user is redirected to the homepage, which displays a list of products 
* The user can visually identify that they have been logged in by having their username displayed in the navigation bar 

### Log Out
As a logged in user, I want to easily find the logout button on the navigation bar and readily click the logout button 
* so that I can keep my information secured

Acceptance Criteria:
* The user can log out by clicking on the logout button
* A ```Log Out``` button appears in the navigation bar (only when logged in)
* Logging out will remove all authentication/user credentials from the browser
* Once the user has been logged out, the user will be redirected to the splash page

### Demo User
As an unregistered and unauthorized user, I would like to log into the site as a demo user 
* so that I can see what the site is like as a registered user without having to make an account

Acceptance Criteria:
* I can click on a Demo User button to access the site, like a normal user, without having to enter any credentials 

# Order
As a logged in user, I want to be able to:

- C - I want to be able to create an order for a product
- R - I want to be able to view an order of product
- U - I want to be able to update an order product
- D - I want to be able to delete an order of a product

# Reviews

- C - I want to be able to post a review on a product
- R - I want to be able to view a review of a product
- U - I want to be able to update a review of a product
- D - I want to be able to delete a review of a product

# Search
As a logged in _or_ unregistered user, I want to be able to search the CAPSTONE site to find a product
* so I can find a particular product using keywords 

Acceptance Criteria:
* There is a search field present on all pages that allows the user to enter a keyword
* The search is submitted when a user presses enter on their keyboard
* The search bar is not case sensitive 
* If no matching terms are found a message will be displayed notifying the user that no pages matching the keyword searched was found
* If the keywords match the user’s search they will be redirected to a page that has a list of products under the matched keyword
* By clicking on the product image the user will be redirected to the product's page

* Order History
As a logged in User, I want to be able to navigate to a an Order History page
* so I can view a list of all previous orders that have been purchased

Acceptance Criteria:
* There is a nav link on the nav bar that will redirect the user to the Order History page


# Bonus Features
* Order List
* Favorites / Likes
* Categories
