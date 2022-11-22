## User Auth

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the log-in form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-in form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to Eriscord home page.
      * So that I can easily log out to keep my information secure.

## Portfolio

### Create 

* As a logged in user, I want to be able to add new asset to my portfolio.
  * When I click the add buy new asset button:
    * I can create and submit a new asset form by providing a asset name and price and quantity.

### Read

* As a logged in user, I want to be able to view all assets I have in my portfolio.

### Update

* As a logged in user, I want to be able to edit my portfolio by buy or sell my current assests.
  * When I'm on the update portfolio form:
    * I can click "Buy" or "sell" to make permanent changes to portfolio of mine.
      * I can set the purchase/sell price and quantity.

### delete

* As a logged in user, I want to be able to delete my asset from my portfolio.
    * I can click "Sell" and provide all the asset amout I owned to permanently delete an asset from my portfolio.

## Watchlist

### Create 

* As a logged in user, I want to be able to add new watchlist.
  * When I click the add watchlist button:
    * I can create and submit a new watchlist form by providing a watchlist name.

### Read

* As a logged in user, I want to be able to view all watchlists I have.

### Update

* As a logged in user, I want to be able to edit my watchlist.
  * When I'm on the watchlist form:
    * I can click edit to make permanent changes to watchlist of mine.
      * I can edit the watchlist name.
      * I can edit which stocks in which watchlist.

### delete

* As a logged in user, I want to be able to delete my watchlist.
    * I can click "delete" to permanently delete a watchlist.