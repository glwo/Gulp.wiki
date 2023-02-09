# Yelp Backend Routes

## 1. Business Page Routes
* READ/api/business/
* POST /api/business/
* READ /api/business/:businessId
* UPDATE /api/business/:businessId
* DELETE /api/business/:businessId
## 2. Search / filters Routes
* READ /api/search/:businessType
* READ /api/search/:filterId
* POST /api/search/
## 3. Reviews / ratings Routes
* POST /api/business/:businessId/reviews/
* READ /api/business/:businessId/reviews/
* UPDATE /api/business/:businessId/reviews/:reviewId
* DELETE /api/business/:businessId/reviews/:reviewId
## 4. User Profile Routes
* READ /api/profile/:userId
* UPDATE /api/profile/:userId
## 5. Map Routes
* READ /api/business/:businessId/map
