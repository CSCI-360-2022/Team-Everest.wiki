<html>
<body>
<!--StartFragment--><h2 style="box-sizing: border-box; margin-top: 24px; margin-bottom: 16px; font-size: 1.5em; font-weight: 600; line-height: 1.25; padding-bottom: 0.3em; border-bottom: 1px solid var(--color-border-muted); color: rgb(201, 209, 217); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(13, 17, 23); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">

# Operation login
Operation | login
-- | --
Operation | login(email: String, password: String)
Cross References | Use Cases: login
Preconditions | User has created an account
Postconditions | 1. A check through the database is performed  2. The user is successfully logged in or rejected. 

# Operation purchaseTicket 
Operation | purchaseTicket
-- | --
Operation | purchaseTicket(userID: int, ticketID: int, cardInfo: ??)
Cross References | Use Cases: purchasing a ticket 
Preconditions | User has logged in and found a ticket. The user sends a request to purchase a ticket to the server. 
Postconditions | 1. eventID.availableTickets() was decremented by 1  2. userID.account.purchaseID() sent an email to the user

# Operation searchTickets
Operation | searchTickets
-- | --
Operation | search(props)
Cross References | Use Cases: Search
Preconditions | User is logged in and goes to the search for tickets section on the website. 
Postconditions | search page is updated after event.Find() returns matched items. 

# Operation displayPurchase()
Operation | displayPurchase()
-- | --
Operation | displayPurchase()
Cross References | Use Cases: receipt 
Preconditions | User has successfully purchased tickets.
Postconditions | The shopping cart is cleared  - cart. cleared(), and the user is notified of a successful purchase. 


# Operation delete()
Operation | delete()
-- | --
Cross References | Misuse case: exiting during checkout.
Preconditions | User has selected tickets and is on the checkout page.
PostCondition | the total cost has changed accordingly to the price of the removed item. the following functions are executed product.remove(), db.disconnect()





# Operation addToCart
Operation | addToCart()
-- | --
Cross References | Use case: Purchase a ticket
PreConditions | the event item is not out of stock 
postCondition | an event item is added to the cart, and the quantity variable now incremented by 1. 
<!--EndFragment-->
</body>
</html>