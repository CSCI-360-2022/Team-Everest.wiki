## UC1: login
<html>
<body>
<!--StartFragment-->

Use Case Section | Comment
-- | --
Use Case Name | Login
Scope | Allow the user to make an account and login.
Level | User goal: The ability to login.
Primary Actor | A user wishing to login/create an account.
Stakeholders and Interests | A person wishing to use the CofC ticket system.
Preconditions | A user must be logged-in.
Success Guarantee | A user must be logged in and use a valid credit card.
Main Success Scenario | A user must be logged in, navigate to purchase, and use a valid credit card.
Extensions | If a user isn't logged in, the system requests for them to log in. If the credit card is invalid, the request to purchase is denied.
Special Requirements | A purchase event sends a request to verify a purchase within the system.
Technology and Data Variations List | A user inputs the click of a button to verify they wish to purchase. Data includes credit card information (dates, credit card numbers, names, and cvv code).
Frequency of Occurrence | Every instance that a user finds a ticket they wish to purchase.
Miscellaneous | A decision needs to be made on whether or not a user should be able to purchase multiple tickets at once and research needs to be done to decide on whether or not the credit card information saves (with approval).

<!--EndFragment-->
</body>
</html>




## UC2: Purchasing Tickets
<html>
<body>
<!--StartFragment-->

Use Case Section | Comment
-- | --
Use Case Name | Purchasing a Ticket
Scope | A logged-in user purchases a ticket using the CofC ticketing system. 
Level | User goal: Purchasing tickets via the ticketing system. 
Primary Actor | The logged in user wishing to purchase a ticket. 
Stakeholders and Interests | A user trying to purchase a ticket.
Preconditions | The user must be logged in.
Success Guarantee | The user must be logged in and their transaction must be approved. 
Main Success Scenario | The user will login, find the ticket they desire, add it to their cart, purchase the tickets using a valid payment and recieve an email receipt and ticket pdf/qr. 
Extensions | If a user isn't logged in, the system requests for them to log in. If the credit card is invalid, the request to purchase is denied.
Special Requirements | A purchase event sends a request to verify a purchase within the system.
Technology and Data Variations List | A user inputs the click of a button to verify they wish to purchase. Data includes credit card information (dates, credit card numbers, names, and cvv code).
Frequency of Occurrence | Every instance that a user finds a ticket they wish to purchase.
Miscellaneous | A decision needs to be made on whether or not a user should be able to purchase multiple tickets at once and research needs to be done to decide on whether or not the credit card information saves (with approval).

<!--EndFragment-->
</body>
</html>

