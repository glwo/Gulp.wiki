
# :technologist: Users 
## Sign up 
- As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
    + When I'm on the /signup page:
        * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
        * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.

    + When I enter invalid data on the sign-up form:
        * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
        * So that I can try again without needing to refill forms I entered valid data into.

## Login
- As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
    + When I'm on the /login page:

        * I would like to be able to enter my email and password on a clearly laid out form.
        * I would like the website to log me in upon successful completion of the lob-up form.
            - So that I can try again without needing to refill forms I entered valid data into.
    + When I enter invalid data on the log-up form:

        * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).

            - So that I can try again without needing to refill forms I entered valid data into.


## Demo User
- As an unregistered and unauthorized user, I would like an easy to find and clear button on both the /signup and /login pages to allow me to visit the site as a guest without signing up or logging in.

    + When I'm on either the /signup or /login pages:

        * I can click on a Demo User button to log me in and allow me access as a normal user.

            - So that I can test the site's features and functionality without needing to stop and enter credentials.

## Log Out
- As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
    + While on any page of the site:
        * I can log out of my account and be redirected to a page for all businesses.
            - So that I can easily log out to keep my information secure.

# :detective: Search / Filter
- As a logged in user, I want to be able to create a customized filter and search the list of stores based on their category.
    + While on any page of the site:

        * I can use the nav bar to search using specific keyword(s)
        * I can use the nav bar to look at a list of stores that belongs to a specific category
        * I can create and click on the customized filter
    + While on the search page:
        * I can filter the stores by reviews and ratings

  

# :briefcase: Businesses

- As a logged in user, I want to be able to create a business.
When I'm on the / page:
    + When I'm on the / page:
        * I can create and submit a new Business.


## Viewing Businesses
- As a logged in or logged out user, I want to be able to view all businesses listed within the site.

    + When I'm on the / page:
        * I can view the ten most recently posted Businesses.
    + As a logged in or logged out user, I want to be able to view a specific Business and its associated Reviews and Ratings.

        * When I'm on the /business/:id page:

            - I can view the content of the Business, as well as the associated Reviews.

                * So that I can read and interact with the reviews of the business as well as add  and update my reviews.

## Updating Businesses
- As a logged in user, I want to be able to edit my Business by clicking an Edit button associated with the Business on my Businesses page.

    + When I'm on the /business/:id pages:

        * I can click "Edit" to make permanent changes to my Business.

            - So that I can fix any errors I make in my Business.

## Deleting Businesses
- As a logged in user, I want to be able to delete my Business by clicking a Delete button on my Business page.

    + When I'm on the /business/:id, pages:

        * I can click "Delete" to permanently delete a Business I have posted.
            - So that when I need to remove my business from the site due to closure, I can easily remove it.
# :clipboard: Reviews

## Create Reviews
- As a logged in user, I want to be able to create a Review.

    + When I'm on the /business/:id page:
        * I can create and submit a new Review if I am not the owner of the business.



## Viewing Reviews

- As a logged in or logged out user, I want to be able to view the reviews of a  specific Business.

    + When I'm on the /business/:id page:

        * I can view the content of the Business, as well as the associated Reviews.

            - So that I can read and interact with the reviews of the business as well as add and update my own reviews.

## Updating Reviews
- As a logged in user, I want to be able to edit my Review by clicking an Edit button associated with the Review on a Business page.

    + When I'm on the /business/:id pages:

        * I can click "Edit" to make permanent changes to my Review.

            - So that I can fix any errors I make in my Review.

## Deleting Reviews
- As a logged in user, I want to be able to delete my Review by clicking a Delete button on my Business page.

    + When I'm on the /business/:id, pages:

        * I can click "Delete" to permanently delete a review I have posted.
            - So that when I need to remove my review because it is no longer relevant it is easy to do so.

# :framed_picture: Profile
## Viewing Profile
- As a logged in user, I want to be able to view the details of my profile.

    + When I'm on the /profile/ page:

        * I can view the content of my Profile, and see my profile picture

## Updating Profile
- As a logged in user, I want to be able to edit my Profile by clicking an Edit button associated with my profile on the profile page.
    + When I'm on the /profile/ page:

        * I can click "Edit" to make permanent changes to my Profile.


