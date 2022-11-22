## USER AUTHENTICATION
### POST '/user/new'

* Add new user(signup)
### POST '/session/new'

* Log In a User(login)
### POST '/api/session'


## PORTFOLIO/ASSET(CURD)
### GET'/api/portfolio'
* Return all of the assets owned in the current_user's portfolio.

### POST '/api/portfolio/buy/asset_id'
* buy new asset for the current user.

### PUT '/api/portfolio/buyorsell/asset_id'
* update asset amount for the current user.

### DELETE '/api/portfolio'
* Delete an asset from current user's portfolio. 


## WATCHLIST(CURD)
### GET '/api/watchlist'
* Return all watchlists created by the user

### POST '/api/watchlist'
* Create a new watchlists for current user

### PUT '/api/watchlist/watchlist_id'
* Update a specific watchlist's asset

### DELETE '/api/watchlist/watchlist_id'
* Delete a watchlist for the current user

## STOCKS (CR)
### GET '/api/stocks/all'
* Loads all stocks 

### GET '/api/stocks/stock_id'
* Load one stock information


## Transactions:
### GET '/api/transactions'
* Loads all transactions of the current user