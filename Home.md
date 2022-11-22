# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my first name, last name, phone-number, email and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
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
    * I can log out of my account and be redirected to a page displaying ads to order more pie.
      * So that I can easily log out to keep my information secure.
## Cart

### Create Cart

* As a logged in user, I want to be able to create my cart
 * When I'm on any page ill have access to my cart:
  * I can start my cart by adding a Pie at `/menu/pie`

### Viewing Cart

* I can view my cart from any page:
 * So that I can see what items are in my cart

### Updating Cart
 * As a logged in user, I can update the quantities of items in my cart
  * When in my cart I can click 'Edit':
   * This will take my to the Pie builder modal

### Deleting Cart
 * As a logged in user, I can delete items from my cart
  
## Pie Builder

### Create Pie

* As a logged in user, I want to be able to post new Pies on my profile's easy order page or my cart.
  * When I'm on the `/pie/new` page:
    * I can fill a form to create my own new pie
      * So that I can checkout or save that pie

### Viewing Pies

* As a logged in _or_ logged out user, I want to be able to view a selection of pies and its associated toppings
  * When I'm on the `/menu/pie` page:
    * I can view all specialty pie's.
      * So that I can checkout or save that pie
* As a logged in user, I want to be able to view a selection of pies and its associated toppings
  * When I'm on any page I can access my cart or `/customer/profile/:id page:
    * I can view my Pies I've posted

### Updating Pies

* As a logged in user, I want to be able to edit my Pies by clicking an Edit button associated with the Pie anywhere that Pie appears.
  * When I'm on any page I can click on my cart:
    * I can click "Edit" to make permanent changes to my Pie I have posted.
      * So that I can fix any errors I make in my Pie.

### Deleting Pies

* As a logged in user, I want to be able to delete my Pie by clicking a Delete button associated with the Pie anywhere that Pie appears.
  * When I'm on any page I will have access to my cart, or `/customer/profile/:id` pages:
    * I can click "Delete" to permanently delete a Pie I have posted.
      
