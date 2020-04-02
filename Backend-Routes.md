**Users**
* ```GET /api/users``` - returns all users information of displayed checkins and reviews
* ```GET /api/users/id ``` - returns specific users show page containing checkins, reviews, favorite beers/breweries/etc
* ```POST /api/users``` - sign up page

**Session**
* ```POST /api/session``` - log in
* ```DELETE /api/session``` - log out

**Beers**
* ```GET /api/beers/``` - Show page for a all beers
* ```GET /api/beers/id``` - Show page for a specific beer
* ```POST /api/beers/id``` - Creates a new beer
* ```PATCH /api/beers/id``` - Edits an existing beers information
* ```DELETE /api/beers/id``` - Deletes an existing beer

**Breweries**
* ```GET /api/breweries``` - Show page for all breweries
* ```GET /api/breweries/id``` - Show page for specific brewery 
* ```GET /api/breweries/id/beers``` - Show page for all beers made by the specified brewery

**Comments**
* ```GET /api/comments/``` - Show page for all comments
* ```GET /api/comments/id``` - Show page for specific comment
* ```POST /api/comments/id``` - Create a comment
* ```PATCH /api/comments/id``` - Edit a comment
* ```DELETE /api/comments/id``` - Delete a comment

**Check Ins**
* ```GET /api/checkins/``` - Show page for all checkins 
* ```GET /api/checkins/id``` - Show page for specific checkin
* ```POST /api/checkins/id``` - Checkin to brewery
* ```PATCH /api/checkins/id``` - Edit specified brewery
* ```DELETE api/checkins/id``` - Delete checkin
