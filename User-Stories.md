## Shop Management

## Setup Shop - Shop preferences:
As a seller I should be able to set my shop preferences so that I can customize my shop.

### Acceptance criteria:
Setting up shop is two step process. Step 1 would allow setting up shop preferences. In step 1 sellet can 
- Shop language:  Seller should be able to set shop's language. This is a drop down with list of languages. This will set shop's default language.
- Shop country:   Seller should be able to select shop's country. This is a drop down list of countries. 
- Shop currency:  Seller should be able to select currency for their shop. This is a drop down list of different currencies.

## Setup Shop - Name:
As a seller I should be able to name my shop so that buyers can identify my shop by name. 
### Acceptance criteria: 
Setting up shop is two step process. This is step 2 of setting up shop. 
- Name can be between 4-20 characters.
- Name should be without any special characters, spaces or accented letters.   

## Stock shop - List products:
As a seller I should be able to see all my listings/products so that I can manage my inventory . 

### Acceptance criteria:
- When a seller has only one listing, the seller will be shown a message "Great job on your first listing!". 
- Seller should be able to add more listings by clicking button at the bottom of the page. 
- The "add more" button takes the seller to the page showing all current listings of that seller. And a grid with plus icon to add more listings. 
- This page will list products in a grid. 
- First grid block will show "Add Listing" button/link
- Other cards will show existing items. Single card will show product thumbnail and option to copy or delete. 

## Stock Shop - Add Item
As a seller I should be able to add more items so that I can grow my shop. 

### Acceptance criteria: 
- Seller should be able to add details to each item. Seller can save the draft and make final changes later. 
This page will have different sections. 
- Photos:
  - First photo should be a thumbnail or preview photo. Seller can add more than one photo to each item. Seller should be able to change the order of photos by clicking left or right arrow at the end of photos grid. 
  - Each photo should have a delete button and add alt text to images features. 
  - Seller should be able to adjust thumbnail by clicking plus or minus button on it. 
- Listing details:
  - Seller should be able to set title of the item. This should be a required filed. 
  - Seller can set who made it? what is it> and when did you make it detail? It should be dropdown list. 
  - Seller should be able to add material, primary color, secondary color for the item. These field should also be drop down lists. 
  - Seller should be able to add length and set it's unit from a drop down list. 
  - Seller should be able to add width and set it's unit from a drop down list. 
  - Seller can set yes or no values for recycled. 
  - Seller should be able to set yes or no for sealable. 
  - Seller should be able to set theme for it's item. This should also be a drop down list. 
  - Seller should be able to set renewal options. This should be a radio button with options Automatic or Manual. This should be a required field. 
  - Seller should be able to set type of the item. This should be a radio button with options physical or digital. This should be a required field. 
  - Seller should be able to set description of the item. Description is a required field. 
  - Seller should be able to add tags to item. 
  - Seller should be able to specify materials used in it's product. 
- Inventory and pricing:
  - Seller should be able to set price of each item. This is a required field.
  - Seller should be able to set Quantity of each item. This is a required field. 

## Update shop - preferences:
As a seller I should be able to update my shop's preferences. 
#### Acceptance criteria
Seller should be able to update shop language, country and currency. The interface is same as setup shop preferences page. 

## Update shop - Name:
As a seller I should be able to update my shop's name. 
#### Acceptance criteria
Seller should be able to update shop's name. The interface and steps for this would be same as setup shop name story. 

## Update shop - Item details:
As a seller I should be able to update any item in my shop. 
#### Acceptance criteria
Seller should be able to update detail of item. The interface would be same as stock shop add item story. 

## delete item: 
As a seller I should be able to delete an item so that I can remove items from listing. 
#### Acceptance criteria: 
- On listing page there should be a delete link/button on each item. 
- Seller should be able to delete item from listing. 

## Comments/Reviews
### READ reviews
* As a logged in user, I want to see the product reviews to determine whether I want to buy the product.
    * When I'm on the home page, I click on a product of interest:
        * I then get redirected to the product details page
        * On the product detail page, I see info about the product. When I scroll down I see :
            * Total reviews ( eg: 98 reviews )
            * Review for this item
            * Review for this shop
            * Each review card has a star rating, the review info, profile photo, date created and a rating of helpfulness.

### Create reviews
* As a logged in user, when I go to profile dropdown and click on Purchase and Reviews, I will be redirected to purchases page where I can see all of my purchases and the items ready for me to write a review.
   * For example: One purchases ready for review 
   * Scroll down I'll see "Review this item" where I can leave star rating ranges from 1 to 5, and a "Buy this again" button.
   * When I click on the star rating, there's a modal popup form to Leave a review. Textbox requires at least 5 words. Add a photo is optional
*After filling in the review form and click Post Your Review and get redirected to either home page or the product page 

### Update reviews
* As a logged in user, when I go to profile dropdown and click on Purchase and Reviews, I will be redirected to purchases page where I can see all of my purchases and reviews.
  
   * Scroll down I'll see Update Your Review Button
   * When I click on Update Your Review Button, the same modal "leave a review" form should pop up with pre-populated fields where I can edit my reviews.
* After I update my review and click Update, I should be redirected to either home page or product page.


### Delete reviews
* As a logged in user, when I go to profile dropdown and click on Purchase and Reviews, I will be redirected to purchases page where I can see all of my purchases and reviews.
  
   * Scroll down I'll see Delete Your Review Button
   * When I click on Delete Your Review Button, I should be redirected to either home page or product page. The review should no longer exists

## Shopping Cart

### As a customer, the shopping cart should be a location that I can see the items that I wish to purchase and make changes to those items.

- If I see an item on Eatsy that I wish to purchase, when I press the button to add it to my cart, my cart should update with at least one of the selected item.

- From my shopping cart, if I decide that I no longer want an item, I should be able to remove individual items from the cart. 

- Also from the shopping cart, if I decide that I want more of an item, I should have the ability to update the quantity of items I wish to purchase. 

## Search

The search bar should be easily accessible from any page. Looking at listings may strike inspiration or inspire the customer to add another item to the cart.

Search results should show images and items similar to listing all items. 

- If the user is in a specific location or wants to support industry from a specific location, they should be able to filter items that fit those contraints. 

- If the user is seeking a specific price range due to budget constraints (or lack thereof), they should be able to enter that in

- If the user wants to find the cheapest or most expensive listing for an item, they should be able to sort results according to price

- If the user wants to find the highest-rated items, they should be able to sort by average rating of items

- If the user is looking for the latest items created (trend chasing) they should be able to sort by recency of items listed.