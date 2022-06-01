# User Stories

## Sign Up

     As an unregistered and unauthorized user, I want to be able to sign up for GGs (our website) via a sign-up form.
     When I'm on the /signup page:
     I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
     I would like the website to log me in upon successful completion of the sign-up form.
     So that I can seamlessly access the site's functionality
     When I enter invalid data on the sign-up form:
     I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my 
     password!).
     So that I can try again without needing to refill forms I entered valid data into.

## Log In Process

    Given that I have not created an account
            Then there will be a link/button to re-route to the /new-user account creation form

    Given that I'm a logged-out user and when I'm on the /login route,
            Then there will be a login form with an email and password field and a "Login" button to submit the form.

        When I try to fill out the form with an invalid email and password combination and press Enter or press the "Login" button,
            Then at the top of the form, I will see a red message "Invalid Login :( please try again."

        When I try to fill out the form with an email that doesn't exist in the system and press Enter or press the "Login" button,
            Then at the top of the form, I will see a red message "Invalid Login :( please try again."

        When I try to fill out the form with a valid email and password and press press Enter or press the "Login" button,
            Then I will be redirected to the homepage at the / route.
            Given that I am a logged-in user

        When I refresh the homepage at the / route,
        Then I will still be logged in

        Given that I am a logged-out user
        When I try to navigate to the homepage at the / route,
            Then I will be redirected to the /login route

## Demo User

      As an unregistered and unauthorized user, I would like an easy to find and clear button on both the /signup and /login pages to allow me 
      to visit the site as a guest without signing up or logging in.
      When I'm on either the /signup or /login pages:
      I can click on a Demo User button to log me in and allow me access as a normal user.
      So that I can test the site's features and functionality without needing to stop and enter credentials.

## Log Out Process

      As a logged-in user, I want to log out via an easy to find log out button on the navigation bar.
      While on any page of the site:
      I can log out of my account and be redirected to a page displaying recent questions.
      So that I can easily log out to keep my information secure.
    
# Games

## Game Library

    As a logged-in user, I want to be able to search all games by title, tags, genre in the game library (steam API, limited to some smaller 
    number).

## Reviews/Comments

Create a Review

    As a logged in user, I want to be able to create a review of a game.
    When I'm on the /games/game/reviews page:
    I can write and submit a review for a game.
    So that others can read and judge if this game should be added to their game library.

View a Review

Edit a Review

Delete a Review

    As a logged in user, I want to be able to delete a review of a game.
    When I'm on the /games/game/reviews page:
    I can select a specific review of a game that I previously created and delete it.

## Played Games / Currently Playing / Wanted Games


    
