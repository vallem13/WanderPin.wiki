# Users

## Sign Up

As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.

   * When I'm on the `home/signup` modal:

      1. I would like to be able to enter my email, profile image, first name, last name, date of birth, gender, country, interests, and 
      preferred password on a clearly laid out form.
      2. Upon completing the sign-up form, I want the website to log me in. 
      3. So that I can seamlessly access the site's functionality

   * When I enter invalid data on the sign-up form:

      1. I would like the website to inform me of the validations I failed to pass and repopulate the form with my valid entries (except my 
      password).
      2. So that I can try again without needing to refill forms I entered valid data into.

## Log in

As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.

   * When I'm on the `home/login` modal:

      1. I would like to be able to enter my email and password on a clearly laid out form.
      2. I would like the website to log me in upon completing the log-up form.
      3. So that I can seamlessly access the site's functionality

   * When I enter invalid data on the log-in form:

      1. I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my 
      password).
      2. So that I can try again without needing to refill forms I entered valid data into.

## Demo User

As an unregistered and unauthorized user, I would like an easy-to-find and clear button on both the /signup and /login pages to allow me to visit the site as a guest without signing up or logging in.

   * When I'm on either the `/signup` or `/login` pages:
      
      1. I can click on a Demo User button to log in, and allow me access as a normal user.
      2. So that I can test the site's features and functionality without needing to stop and enter credentials.

## Log Out

As a logged-in user, I want to log out via an easy-to-find log-out button on the navigation bar.

   * While on any page of the site:

      1. I can log out of my account and be redirected to a page displaying recent FauxTweets.
      2. So that I can easily log out to keep my information secure.

# Pins

## Create a Pin

As a logged-in user, I want to be able to create and Pin.

    * When I'm on the /new-pin page:
      
      1. I can create a new pin.
      2. So that I can add pictures, videos, and website links to it.

## Viewing Pins

As a logged-in, I want to be able to view my Pins.

   * When I'm on the `/pins` page:

      1. I can view all my pins.
      2. I can access a single pin.

   * When I'm on the `/pins/:id` page:

      1. I can view the content of the pin and the associated boards.
      2. So that I can read and interact with the pins.

## Updating Pins

As a logged-in user, I want to be able to edit my Pins by clicking an Edit button associated with the Pin anywhere that Pin appears.

   * When I'm on the `/pins`, `/pins/:id`, or /users/:id/pins pages:

      1. I can click "Edit" to make permanent changes to the pins I have posted.
      2. So that I can fix any errors I make on my pin.

## Deleting Pins

As a logged-in user, I want to be able to delete my Pins by clicking a Delete button associated with the Pin anywhere that Pin appears.

   * When I'm on the `/pins`, `/pins/:id`, or `/users/:id/pins` pages:

      1. I can click "Delete" to permanently delete a pin I have posted.

# Boards

## Create a Board

As a logged-in user, I want to be able to create and post a Board.

    * When I'm on the /new-board page:
      
      1. I can create a new board.
      2. So that I can add pins.

## Viewing Boards

As a logged-in, I want to be able to view my boards.

   * When I'm on the `/boards` page:

      1. I can view all my boards.
      2. I can access a single board

   * When I'm on the `/boards/:id` page:

      1. I can view the content of the board and the associated pins.
      2. So that I can read and interact with the pins.

## Updating Boards

As a logged-in user, I want to be able to edit my boards by clicking an Edit button associated with the board anywhere that board appears.

   * When I'm on the `/boards`, `/boards/:id`, or /users/:id/boards pages:

      1. I can click "Edit" to make permanent changes to the boards I have posted.
      2. So that I can fix any errors I make in my board.

## Deleting Boards

As a logged-in user, I want to be able to delete my boards by clicking a Delete button associated with the board anywhere that board appears.

   * When I'm on the `/boards`, `/boards/:id`, or `/users/:id/boards` pages:

      1. I can click "Delete" to permanently delete a board I have posted.