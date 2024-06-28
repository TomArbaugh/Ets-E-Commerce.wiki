Welcome to the EtsyClone wiki!

# MVP List

EtsyClone is a website for users to buy and sell items, read and create reviews, and create a list of their faviorite items to purchase in the future.

## 1. New account creation, log in, log out, and guest/demo login

* Users can sign up, log in, and log out.
* Users can use a demo log in to try the site.
* Users can't use certain features without logging in (like post product, leave a review).

## 2. Products

* Users should be able to view all Products.
* Logged In user should be able to see their own products.
* Logged In users should be able to create a Product.
* Logged In users should be able to update their Product(s).
* Logged In users should be able to delete their Product(s).

## 3. Reviews

* Users should be able to view all reviews on a Product.
* Logged in users who purchased product being reviewed should be able to create a review for a Product.
* Logged in users should be able to update their review for a Product.
* Logged in users should be able to delete their review from a Product.

## 4. Shopping Cart

* Users should be able to view all products added to their cart.
* Users should be able to add products to their shopping cart.
* Users should be able to remove products from their shopping cart.

## 5. Orders
* Logged in users should be able to preform a "transaction" to complete their purchase and move item to Orders
* Logged in users(shopper) should be able to view their past orders and cancel the order if the order has not been approved by seller yet.
* Logged in users(seller and shopper) should be able to review products they have sold and approve or cancel orders

## 6. Bonus Search

* Users should be able to search for Products.
* Users should be able to view the results of their search.

## 7. Bonus Favorites
* Logged in users should be able to view all of their favorite products.
* Logged in users should be able to favorite products.
* Logged in users should be able to delete products from their favorites.


![image](https://github.com/TomArbaugh/EtsyClone/tree/main/images#:~:text=..-,EstyClone%2Dschema.png,-changed%2Dschema)

Table users {
  id integer [primary key]
  firstName varchar [not null]
  lastName varchar [not null]
  username varchar [not null, unique]
  hashedPassword varchar [not null]
  email varchar [not null, unique]
}

Table products {
  id integer [primary key]
  owner_id integer [ref: > users.id]//many-to-one
  name varchar [not null]
  category varchar [not null]
  description text [not null]
  price decimal
  stock integer
}

Table product_images {
  id integer [primary key]
  product_id integer [ref: > products.id]//many-to-one
  url varchar
}

Table reviews {
  id integer [primary key]
  product_id integer [ref: > products.id]//many-to-one
  user_id integer [ref: > users.id]//many-to-one
  review varchar
  stars integer
}

Table shopping_cart_items {
  id integer [primary key]
  user_id integer [ref: > users.id]//many-to-many
  product_id integer [ref: > products.id]//many-to-many
  quantity integer 
}



Table orders {
  id integer [primary key]
  purchaser_id integer [ref: > users.id]//many-to-one
  total decimal
  discount decimal
  status varchar
}

Table order_items {
  id integer [primary key]
  order_id integer [ref: > orders.id]//many-to-one
  product_id integer [ref: > products.id]//many-to-one
  quantity integer 
}

# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, first name, last name and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### User that is not logged in
* As an unregistered and unauthorized user I am able to view products listed for sale, and add them to my shopping cart


### Log in - User 1 : Shopper (not listing products)

* As a registered and user that is not listing products, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the log-up form.
      * So that I can seamlessly access the site's functionality, e.g. purchase products that are listed for sale
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Log in - User 2 : Seller and Shopper (listing products)

* As a registered user and a user that listing products, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the log-up form.
      * So that I can seamlessly access the site's functionality,
        * purchase products that are listed for sale
        * also having the functionality to add, update, delete products for sale
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.
    * This demo user will be a Seller and a Shopper user profile

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to the home page, displaying products for sale.
      * So that I can easily log out to keep my information secure.

## Products

### Create Product for sale

* As a logged in user, I want to be able to list a new item for sale.
  * When I'm on the `/new-product` page:
    * I can create and submit a new product.
      * So that I can list items for sale that other users can purchase.

### Viewing Products for sale

* As a logged in _or_ logged out user, I want to be able to view a list of most recently listed products.
  * When I'm on the `/products` page:
    * I can view the ten most recently listed products.
      * So that I can add products to my shopping cart or my favorites list to save for later purchasing.

* As a logged in _or_ logged out user, I want to be able to view a specific product listing
  * When I'm on the `/products/:id` page:
    * I can view the product detail page
      * So that I can review a full description of the product including the product's price, images, inventory quantity and reviews

### Updating a Product listing

* As a logged in user who has listed products for sale, I want to be able to edit any product listing's I have created via the Edit button associated with the product
  * When I'm on the `/products`, `/products/:productId`, or `/users/:userId/products` pages:
    * I can click "Edit" to make permanent changes to the products listing I have posted.
      * So that I can fix any errors I make in my product listing.

### Deleting a Product listing

* As a logged in user, I want to be able to delete any product listing's I have created by clicking a Delete button associated with the product listing anywhere that listing appears.
  * When I'm on the `/products`, `/products/:productId`, or `/users/:userId/products` pages:
    * I can click "Delete" to permanently delete a product listing I have posted.
      * So that when I realize I am tired of selling products, I can easily remove them.

## Reviews

### Create Reviews for existing product

* As a logged in user who has purchased the product, I want to be able to leave a review.
  * When I'm on the `/products/:productId/reviews` page:
    * I can create and submit a new review.
      * So that I can list a review for the product that I have purchased.

### Viewing Reviews for a product

* As a logged in _or_ logged out user, I want to be able to view a list of reviews of products.
  * When I'm on the `/products/:productId/reviews` page:
    * I can view the ten most recently listed reviews for that specific product.

### Updating Reviews for a product
* As a logged in user who has purchased the product, I want to be able to update my review.
  * When I'm on the `/reviews/:reviewId` page:
    * I can click "Edit" to make permanent changes to the review I have commented.
      * So that I can change my review.

### Deleting Reviews for a product
* As a logged in user who has purchased the product, I want to be able to delete my review.
  * When I'm on the `/reviews/:reviewId` page:
     * I can click "Delete" to permanently delete the review I have commented.
      * So that when I regret what I said.


## Orders

### Create Orders
* As a logged in user, I want to be able to create an order based on the products currently in my shopping cart.
  * When I'm on the `/orders` page:
    * I can click "Checkout" to create my order and remove selected items form my shopping cart.
      * So I can notify the seller of my intent to purchase.

### View Orders
* As a looged in user, I want to be able to view my past orders and their current statuses ("pending", "accepted", "fulfilled").
  * When I'm on the `/orders/:userId` page:
    * I can see all the products in my order history.
      * So that I can gauge the extent of my buyer's remorse.

### Delete Pending Orders
* As a looged in user, I want to be able to cancel an order if its status is still "pending."
  * When I'm on the `/orders/:orderId` page:
    * If the status is "pending," I can click "Cancel Order" to prevent my latest order from processing.
      * So that I am still able to pay rent this month.


## Shopping Cart

### Add to Shopping Cart
* As a user (logged in or not), I want to be able to add products to my Shopping Cart.
  * When I'm on the `/products/:productId` page:
    * I can click "Add to Cart" to place the current product in my cart.
      * So that I can bundle my purchases into a single transaction.

### View Shopping Cart
* As a user (logged in or not), I want to be able to view all the products that are currently in my Shopping Cart.
  * When I'm on the `/cartItems` page:
    * I can view the details of all the products in my cart.
      * So I can evaluate whether I actually want to purchase them or not.

### Remove from Shopping Cart
* As a user (logged in or not), I want to be able to remove any or all products from my cart.
 * When I'm on the `/cartItems/:cartItemId` page:
  * I can click "Remove Item" to delete an item from my cart.
    * So I can change my mind and not purchase the product.


## Favorites Bonus

### Add and remove Product to Favorites list

* As a logged in user, I want to be able to add any product listed by another user to my personal favorites list
  * When I'm on the `/products`, `/products/:id`, `/users/:id/favorites` pages:
    * I can click and unclick the corresponding heart icon on the product listing
      * So that I can add and remove that specific product to my favorites list