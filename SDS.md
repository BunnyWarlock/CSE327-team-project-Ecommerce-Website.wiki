## Use Case Title: Natural disaster System  

 Actors/Users: Buyers, Customers, System Admin.  

Scenario/Description:  

➢In a situation of natural disaster there will an option for systems admins to open up a new portal where the sellers can automatically post emergency good that are needed and the delivery will be free. User/Customers can order up to 300 items of the same products and can pay later with the payment being due on their account.  

Pre-condition:  

➢User must have an account.  

➢Admin must have to open this portal manually.  

➢This option will be available only in the case of emergency.  

Post-condition:  

➢Before completely receiving the delivery, user cannot order again from the same seller if user has already made an order or 300 items. (To avoid self-stocking)  

Exception:  

➢If seller cannot provide for the order, he must contact the user via website portal.  

## Use Case Title: Review  

Actors/Users: Buyers, Customers.  

Scenario/Description:  

➢
After purchasing or using a product from the seller, the user can put up a detailed paragraphed review of 150 words on the website. Under that particular product. The user will have to explain in detail the reasoning behind it’s good/bad review. The seller can see the review and automatically receive a notification of a review being out there. The seller can directly reply as well if he/she wants to. Reviews are accessible to other customers as well so they can make their purchasing decision based on that.  

Pre-condition:  

➢
User must have an account.  

➢
User must have to purchase the product before.  

➢
The product being reviewed cannot be discontinued one.  

Post-condition:  

➢
If seller want to communicate with the user, the user has to reply.  

Exception:  

➢
If server is offline stay on the same page  

MN  

## Use case Title: Shopping Cart  

Actors/Users: Customers and Cart System  

Scenarios/Descriptions:  

As a Customer:  

●
They will login to the system.  

●
They will have a virtual cart to add or remove products.  

●
They can view the cart after adding products.  

●
They will checkout and proceed to payment.  

●
They will make payments.  

●
They will get a confirmation email.  

As a Cart System:  

●
The system will take the total price and present it for the buyer.  

●
The system will supervise the payment method whether it’s online or offline.  

●
The system will send confirmation mail to the customers.  

Pre-condition:  

●
The customer will need an account first.  

●
There needs to be products to purchase.  

●
Items need to be added to access carts.  

Post-condition:  

●
Items can be seen in the cart with details and total price.  

●
Can do a successful purchase.  

●
Get an email.  

Exceptions:  

●
The cart would confirm order if the payment method was not chosen.  

●
Failed online transactions would be notified.  

●
Failed to add items would be notified.  

●
Checkout would be not possible if no items are added, it will notify.  

## Use case title: Buy/Sell System  

Actors/users: Buyer, Seller, System  

Scenario/Description:  

As a Buyer:  

●
They will login to the site.  

●
They will search for their desired products.  

●
They might add or remove the products in the cart.  

●
The system provides them with a total details/price of the added goods.  

●
They will proceed to payments after evaluating the cart.  

●
The system will send them a confirmation email with order details.  

As a Seller:  

●
They will upload/remove products from their profile.  

●
They will add details and prices to the products.  

●
They can edit details and prices.  

●
They can sponsor their products.  

●
The system will send them emails for the number of orders.  

As a System:  

●
It will manage products, orders, payments, buyers and sellers.  

●
It will let sponsor items to be advertised more.  

●
It will access placed orders by buyers.  

Pre-condition:  

●
Buyers should have a buyer account.  

●
Sellers should have a seller profile.  

●
There should be products to search and buy.  

Post-condition:  

●
Buyers get to buy their desired goods.  

●
Sellers get to sell their products successfully.  

●
To create an interacting platform to buy and sell.  

Exceptions:  

●
If products are out of stock, both buyers and sellers would be notified.  

●
Failed transactions would be notified to buyers.  

●
Failed sales posts will be notified to sellers.  

●
Disconnection would save the items in the cart.  

FY  

## Use Case Title:Participate in Lottery  

Actors/Users  

Buyer
Scenario/Description:  


The buyer enters the lottery page.  


A buyer can use coins or their free spin, to spin the wheel.  


They get a random Item/Gift from the tier they land on. The probability of landing on each tier is weighted. But the Item/Gift in each tier has equal probability.  


The system validates the prize they received.  


The system sends them an email notification.  


The system gives them the option to share their win.  

Pre-condition:  


The seller has set up the lottery.  

Post-condition:  


The buyer gets their prize.  

Exception:  


The buyer is shown the message, “No lottery is happening right now” if no lottery is set up by the seller.  


If the server disconnects during the spin, then flush out the data from that spin and return the coins to the buyer’s store wallet.  

## Use Case Title:Create the Lottery  

Actors/Users:  

Seller  

Scenario/Description:  


The seller enters the lottery creation page.  
  

The seller enters how many tiers there are going to be and sets their probability  


The seller is then going to put the items/gifts in each tier.  


The seller will select the starting and ending date of the lottery.  


The seller will get the option to store the lottery they configured to use in future lottery events.  

Pre - Condition:  
An email notification will be sent to all store clerks about the upcoming lottery.  



Post-condition:  


The system will handle showing the lottery in the selected dates.  

Exception:   
 

If the server disconnects during the creation process, then flush out the data from the form.  

## Use Case Title: Participate in Auction:  

Actors/Users  

Buyer  

Scenario/Description:  


The buyer enters the auction page and scrolls through all the listings.  


The buyer will be prompted to sign a waiver stating they cannot remove a bid, 5 minutes after placing it.  


The buyer can place their bid on an item they like.  

 The buyer will be asked to provide a payment method and shipping address when making a bid.  

 If they win the auction, payment will be taken immediately.  


The system will send a confirmation email of the bid.  


The system will send an email if someone else outbids them.  


The system will send an email if the auction ends, and if they won or not.  

Pre-condition:  


The seller has set up the auction.  

Post-condition:  


The buyer gets their item if they win the bid.  


Buyers will have the option to keep their profile hidden as the winner of the auction.  

Exception:  


If the server disconnects during the bidding, then flush out the data from that bid and revert any changes.  

## Use Case Title: Create the Auction  

Actors/Users:  

Seller  

Scenario/Description:  


The seller enters the auction creation page.  


The seller will add the item to be auctioned.  


The seller will add the starting bid and a time limit if they want.  


The seller will post the auction.  

Pre-condition:  


The seller has set up the auction.  

Post-condition:  


The seller will get email notification of every new bids.  

Exception:  


If the server disconnects during the creation, then flush out the data from that auction and revert any changes.  

## Use Case Title: Coin System  

Actors/Users  
  
Buyer   

Scenario/Description:  


The seller will set a rate between the coins offered and the selling price of an item.  


The buyer, while surfing through the items, will see how many coins they get if they buy that item.  


The buyer buys an item.  


The product gets delivered as told by the delivery service.  


The buyer will get the coins, associated with the purchased item, in their store wallet.  
 

The buyer can use these coins to apply for discounts and spin in the lottery.  


The buyer can buy coins directly through an online payment.  


If payment is verified, the system will add the coins to the buyer’s store wallet.  

Pre-condition:  


The buyer has made an account.  

Post-condition:  


The buyer will get a confirmation email of the coins added.  

Exception:  


If the server disconnects during the payment, then flush out the data from that payment and revert any changes.  

## Use Case Name: Manage Wishlist  

Actor: User  

Scenario:  

1.
User logs into their account on the website.  

2.
System shows all products to the User.  

3.
User adds a product to their wishlist:  

(a)
User clicks on the "Add to Wishlist" button next to a product they want to buy in the future..  

(b)
System adds the product to the user's wishlist and updates the wishlist display.  

4. User removes a product from their wishlist:  

(a) User clicks on the "Remove" button in their wishlist that they don’t want
to buy in the future.
(b) System removes the product from the wishlist and updates the wishlist
display.  

5. User adds a product to the Shopping cart from their Wishlist:  

(a)
User clicks on the “Add to Cart” button next to a product of the wishlist.  

(b)
System adds the product to the User's Shopping Cart.  

6. User may repeat steps 3,4 and 5.  

Exception:  
 
1. If the user is not logged in, he cannot access the wishlist page. In this case,
the system should prompt the user to log in his user account or create a user
account. 

2. If there are technical issues or errors in adding or removing products from the
wishlist, the system should display an error message.  

Precondition: 

1. User must need an account to add products on his wishlist and must be
logged into his account on the website.  

Postcondition:  

1. User's wishlist is updated according to his actions(adding or removing
products to wishlist or adding products to the shopping cart).  

## Use Case Name: Return Product  

Actor: User  

Scenario:  

1.
User logs into their account on the website.
2.
User clicks the “Return Product” button and opens the "Return Product" page.
3.
System will give the user a form(in “Return Page) to fill up for making a request to return a product.
4.
User inserts the product details, order details and receiving item details in the form.
5.
User writes the comments about returning the product in a comment section of the form.
6.  

User clicks a button: “Send Return Product Request”.  

Exception: If the user doesn’t fill up all the details, the system will show a message.  

7.
System confirms the return request and provides the user with instructions on how to proceed.  

8.
User prepares the product for returning by following the provided instructions.  

9.
User ships the product back to the designated return address or returns it to a physical store(based on the chosen return method).
10. Once the returned product is received by the company, the system
will update the return status.  

Exception:
1. If the user is not logged in, he cannot access the return product page.  
The system should prompt the user to log in his user account or
create a user account.  

2. If the product is not eligible for return(e.g. user is trying to return the
product after two days since receiving), the system should notify the user
and prevent him from proceeding with the return request.  

Precondition:  

1. User must need an account and must be logged into his account on the
website.  

2. The user must have previously received the product they want to
return.  

Postcondition:
1. The user's return request is submitted and recorded in the system.  

2. System has approved the request and the user is provided with
instructions on how to return the product, including any return addresses.  

3. The company has received product and the system updates the return
status accordingly.
T



## Sequence Diagram
![image](https://github.com/BunnyWarlock/Best-E-Commerce-Website/assets/140580759/2e2e905e-cbd3-453e-89ff-ed15721ea5c7)  
![image](https://github.com/BunnyWarlock/Best-E-Commerce-Website/assets/140580759/ebbd0c14-dfae-4e20-b69c-e54dbc752ea9)  
![image](https://github.com/BunnyWarlock/Best-E-Commerce-Website/assets/140580759/a3caf6db-959c-4dc1-af83-f802c52d4581)  
![image](https://github.com/BunnyWarlock/Best-E-Commerce-Website/assets/140580759/bd5b2f7c-1d34-44a8-b0c5-b8c2349ac219)


## Use Case Diagram
![image](https://github.com/BunnyWarlock/Best-E-Commerce-Website/assets/140580759/0304b4ae-b318-41f1-bdf0-1ea73001d3c8)  


## Class Diagram
![image](https://github.com/BunnyWarlock/Best-E-Commerce-Website/assets/140580759/f6c0b5db-0f64-4057-a0a7-f31dcb15900a)
 
[SDS .pdf](https://github.com/BunnyWarlock/Best-E-Commerce-Website/files/12746230/SDS.pdf)

