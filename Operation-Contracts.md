<html>
<body>
<!--StartFragment--><h2 style="box-sizing: border-box; margin-top: 24px; margin-bottom: 16px; font-size: 1.5em; font-weight: 600; line-height: 1.25; padding-bottom: 0.3em; border-bottom: 1px solid var(--color-border-muted); color: rgb(201, 209, 217); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(13, 17, 23); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">

# Operation login
Operation | login
-- | --
Cross References | Use Cases: login
Preconditions | User has created an account
Postconditions | * If the correct credentials are entered, the user will be taken to the homepage. * if the incorrect credentials are entered, the user will be notified and prompted to login again.

# Operation purchaseTicket 
Operation | purchaseTicket
-- | --
Cross References | Use Cases: purchasing a ticket 
Preconditions | User has logged in and found a ticket.
Postconditions | The user will be prompted to purchase their ticket(s). Upon a successful purchase, the user will receive an email verification of the purchase. The ticket stock will be updated. The user will still be able to browse for more tickets. 

# Operation searchTickets
Operation | searchTickets
-- | --
Cross References | Use Cases: search
Preconditions | User is logged in and goes to the search for tickets section on the website. 
Postconditions | The user will access the search bar to look for the tickets they desire. The user can also just browse the currently available tickets. If there are no tickets from the search provided, the website will notify the user. If they find their tickets they can move on to the purchaseTicket operation. 

# Operation sendReceipt
Operation | sendReceipt
-- | --
Cross References | Use Cases: receipt 
Preconditions | User has successfully purchased tickets 
Postconditions | After purchasing tickets the user will be sent an email verifying the purchase. This email will be sent to the address associated with their account. The email contents will include proof of purchase, and possibly a pdf or scannable ticket. 

<!--EndFragment-->
</body>
</html>