
##Post tutorial: Issues and solutions (summarised)

**(i) : issue**

**(s) : solution**

####Twitter API
1. (i) Actual Twitter API key given in the tutorial is in the codebase: 
  * (s) Generate Twitter API key & secret and set environment variables in local env and heroku for OmniAuth-Twitter Authentication

####Product
1. (i) When product is out of stock, 'Add to Cart' button is still displayed
  * (s) Display 'Sold out' text instead
2. (i) Product stock does not change when order items are submitted
  * (s) Dynamic product stock update with user order process 
      * Product stock decreases when user
        * Adds product item to cart 
        * Increases the item quantity in the cart
      * Product stock increases when user
        * Decrease the cart item quantity
        * Delete the cart item
        * Empty the cart
      * (i) ProductsHelper#print_stock affected
        * (s) Update print_stock helper method to only display either 'In stock' or 'Out of Stock'. I.e. remove 'Insufficient Stock'

####Order
1. (i) User still can view order show page and order edit page for submitted orders
   * (s) Redirect to Confirm Order page for such cases

2. Order show page
   * (i) When user who is not logged in view the order, it errors out because it is trying to access 'current_user' object which does not exists:

       ```
<%= f.select :address_id, current_user.addresses.collect { |a| [a.to_s, a.id] } %>
       ```
   * (i) When logged in user who does not have shipping address tries to view an order, it errors out because it is trying to access the user's addresses object which is nil
   * (i) The submit button is still displayed in the order show page when user is not logged in. Order should only be submitted if user is logged in.
     * (s) Replace 'Shipping To' section and 'Submit' button with 'Checkout Cart' link 
     * (s) Update checkout cart process:
        * When user clicks on 'Checkout Cart' link, go to edit_order_path where user will enter/select shipping address and submit the order.
        * Make user login before proceed: Display login page link if user is not logged in
        * Display 'Add new shipping address' link if user has no shipping address
        * Display shipping address selection and 'Proceed' button only if user has shipping address

3. Edit order page
  * (i) User can enter any value to update update the cart item quantity. I.e. user can order more than the product stock inventory and user can also still enter value when product is out of stock
     * (s) Dynamic product stock update with user order process [refer to **Product pt 2**]
     * (s) If user update with value more than product stock and current quantity combined, re-render edit page with error
  * (i) No product stock and current quantity displayed for the item
     * (s) Add labels for product stock and current quantity
  * (i) 'Show' link is redundant and 'Back' link goes to order_items_path
     * (s) Remove 'Show' link and make 'Back' link goes to order show page

4. New order whenever user logs in
  * (i) If there is no 'order_id' in the session, a new order is always created for user whenever user logs in. I.e. previous pending orders in the database are never reloaded back (lost in space)
     * (s) Always load user's pending order (if any) upon user login. The logic is very complex, below is a brief description of the solution
          * If user has an order currently in session and then proceed to log in, combine the session order items into user's pending order (if any). Set session's order_id to user's pending order.  Destroy previous session order object.
            * (i) The logic changes for this solution causes a new issue. When user clicks on 'Empty Cart', the entire order is destroyed. This results in a possible scenario where the new order that is created in the session after the 'Empty cart' action is not associated with the current logged in user. I.e. there is a user currently logged in and there is a cart (hence an 'order_id' in the session) but the cart is not associated with the user.
               * (s) When user clicks on 'Empty Cart', only remove all the order items. Do not destroy the order object. 

####Sidebar
1. (i) No access to 'My Cart' link
      * (s) Add 'My Cart' link to top sidebar
         * (i) Clicking 'My Cart' link will cause error when there is no order in session. Rails is trying to request the order_path and requires the id.
           * (s) In 'application.html.erb', check if 'order_id' exists in the session. If yes, redirect to show order page. If no, redirect to empty orders page
           * (s) For empty orders page, create a collection route under orders resources. Add Orders#empty action


####Others
1. Update views for Order Confirmation page
2. Create a Ruby task (i.e. job) that expires orders [KIV]


