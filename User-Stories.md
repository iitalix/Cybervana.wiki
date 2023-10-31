## Users

### Sign Up

 * As an unregistered/unauthorized user, I want to be able to sign up for the website via a sign-up modal.
   * When I'm on the `/signup` page:
     * I would like to be able to enter my email, first name, last name, username, and password on a sign-up form.
     * I would like the website to log me in upon successful completion of the sign-up form.
   * When I enter invalid data on the sign-up form:
     * I would like the website to inform me of the invalid data, and re-populate the form with my valid entries (with the exception of my password).

### Login

 * As a registered/unauthorized user, I want to be able to log in to the website via a log-in modal.
   * When I'm on the `login` form:
     * I would like the website to inform me of invalid data, and re-populate the form with my valid entries (with the exception of my password).

### Demo User
 * As an unregistered/unauthorized user, I would like a button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
   * When I'm on either the `/signup` or `/login` pages:
     * I can click on a Demo User button to log me in and allow me access as a normal user, and navigate the site and it's features without entering credentials.

## 1. Vehicle Post

### Create Vehicle Posts
 * As a logged in user, I want to be able to create a vehicle post at the click of a button.
   * I can upload a photo and details of my vehicle

### Viewing Vehicle Posts
 *  As a logged in or logged out user, I want to be able to view a selection of all available vehicles.

 * As a logged in or logged out user, I want to be able to view a specific vehicle post and it's associated reviews.
   * When I'm on the `posts/:id` page:
     * I can view the content of the vehicle post and it's associated reviews and Average Star Rating

### Updating Vehicle Posts
 * As a logged in user, I want to be able to edit my vehicle posts by clicking an Edit button associated with the post anywhere that post appears.
   * When I'm on the `/posts/:id`, or `/users/:id/posts` pages:
     * I can click the `Edit` button to make permanent changes to a vehicle post I created.

### Delete Vehicle Posts
 * As a logged in user, I want to be able to delete my vehicle posts by clicking a `Delete` button associated with the post anywhere that post appears.
   * When I'm on the `/posts/:id`, or `/users/:id/posts pages:
     * I can click `Delete` to permanently delete a vehicle post I created
 
## 2. Reviews

### Create Reviews
 * As a logged in user, I want to be able to post a review of a vehicle I have driven.
   * When I'm on the `/posts` page:
     * I should be able to click on the "Write a review" button.
     * I can write and submit a new review on a vehicle post.

### Viewing Reviews
 * As a logged in or logged out user, I want to be able to view a selection of the most recent reviews on a vehicle.
   * When I'm on the `/posts/:id` page:
     * I can view the most recent reviews on a vehicle.

### Updating Reviews
 * As a logged in user, I want to be able to edit my reviews by clicking an `Edit review` button associated with the review.
   * When I'm on the `/post/:id` page:
     * I can click `Edit` to make permanent changes to reviews I posted.

### Deleting Reviews
 * As a logged in user, I want to click a `Delete` button to delete my review associated with a vehicle.
   * When I'm on the `/post/:id` page:
     * I can click `Delete` to permanently delete a review I have posted

## 3. Shopping Cart

### Add To Cart
 * As a logged in user, I want to add vehicles to my Shopping Cart.
   * When I'm on the `/post/:id` page:
     * I want to click an `Add To Cart` button to add the vehicle to my Shopping Cart.

### View My Cart
 * As a logged in user, I want to view the vehicles in my Shopping Cart.
   * When I'm on the `/users/:id/cart` page:
     * I want to see all the vehicles I added to my Shopping Cart.

### Delete From Cart
  * As a logged in user, I want to remove vehicles from my Shopping Cart.
   * When I'm on the `/users/:id/cart` page:
     * I want to click a `Delete` button to remove the vehicle from my Shopping Cart.

### Perform Transaction
  * As a logged in user, I want to complete a transaction from my Shopping Cart.
   * When I'm on the `/users/:id/cart` page:
     * I want to click a `Confirm Purchase` button to purchase vehicles from my Shopping Cart.