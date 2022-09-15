## UC1: login
### Scope: 
Allow the user to make an account and login
### Level: 
User goal
### Primary Actor: 
User trying to login
### Stakeholders and interests:
* User logging in: wants a fast and secure login.
* Developer: wants the user to have a unique login, and keep their information secure. 
* College of Charleston: wants the login to be fast, secure, and simple to attract more users.  

### Preconditions: 
The user wants to create an account to purchase tickets from CofC.
### Success Guarantee: 
User account is created


## UC2: ticket search

## Use Case UC2: ticket search
**Scope:** Ticket Application for COFC
**Primary Actor**: Client
**Stakeholders and Interests:**
- Customer wants to easily find the event and buy a ticket with no effort.
- Company: wants to post events with no bugs and the seat selection map to be accurate. 

**Preconditions:** 
<html>
<body>
<!--StartFragment-->

Use Case Section | Comment
-- | --
Use Case Name | Purchasing A Ticket
Scope | A logged-in user purchase a ticket on the system.
Level | User-goal - the ability to purchase a ticket.
Primary Actor | A user wishing to purchase a ticket.
Stakeholders and Interests | A person wishing to purchase a ticket from the system.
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

