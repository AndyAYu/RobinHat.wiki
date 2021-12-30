## Organization for Frontend Components:
* Root
   * App
      * `NavTopRightbar`
         * `NavLinks`
      * [Main Component]
    
***

## If not logged in: 
* `/`
   * `SplashContent`
      * Login
      * Signup
*  `/login`
   * `LoginForm`
*  `/signup`
   *  `SignupForm`

## If logged in:
* `/`(exact)
   * Redirects to `/home`
* `/home`
   * SearchBar
   * Rewards
      * ShareLink
      * ShareOnTwitter
      * CopyLink
   * Portfolio
   * Cash
      * `CashManagement`
   * Account
      * `Profile`
      * `Investing`
      * `Transfers`
      * `Recurring`
      * `Statements`
      * `History`
      * `Settings`
      * `Help`
      * `Logout`
   * Watchlist
      * `WatchIndexItem`
   * Buying Power
      * `Deposit Funds`
