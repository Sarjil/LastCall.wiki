```ROOT```
* ```APP``` 
     * `NavBar`
     * `Main Component`
     * `Footer`

The following routes, defined in `APP`, will render components between `NavBar` and `Footer` 
* `/`
   * `Home page` - login, sign up links, and information about the page
* `/login`
   * `SessionForm`
* `/signup`
   * `SessionForm`
* `feed`
   * `UsersIndex`
* `users/userId`
   * `ProfileComponent` users show page
   * `UsersIndex` shows specific user id 
* `users/userid/checkin`
   * `CheckInForm`
* `beers/beerid`
   * `BeerShowPage`
* `beers/new`
   * `BeerForm`
* `beers/edit`
   * `BeerEditForm`
* `breweries/id`
   * `BreweryShowPage`
* `breweries/id/beer`
   * `BreweryBeersIndex`