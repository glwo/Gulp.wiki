# Yelp Frontend Routes

## 1. /
* This page display the 10 most recent businesses
  + READ /:businessType
  + Optional Read /search/:searchString
## 2. /login
* This page displays a login form.
## 3. /signup
* This page displays a signup form.
## 4. /business/
* This page displays business information, reviews, ratings, and google map 
  + POST /business/
  + READ /business/:businessId
  + UPDATE /business/:businessId
  + DELETE /business/:businessId
## 5. /profile
* This page displays user profile information
  + READ & UPDATE /profile
