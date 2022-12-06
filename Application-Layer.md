# Suggested Responsibilities
<html>
<body>
<!--StartFragment-->

Object | Responsibilities
-- | --
User | access users login and purchasing information. Purchase tickets/search events. 
Events | Allows access to current events available. Generates tickets and keeps up with inventory.
Receipt | Send the user an email with proof of purchase. 
Ticket  | Ticket correlates to a specific event and helps connect the event and the receipt. 

<!--EndFragment-->
</body>
</html>

# System Objects


![UML CLASS DIAGRAM drawio](https://user-images.githubusercontent.com/89497253/205966849-bab334de-b3c8-4eaf-9d83-b69f752c5be1.png)



## Event  
This object will contain the attributes:
*  name, date, and EventID, availability
Using Search() within the interface, users will be able to find events.
 The purchase() method will be used to complete the transaction.

## Account  
The Account object will contain attributes:
*  username, password, ticketId(s).
The Login() function will allow the user to input their username and password in order to authenticate themselves and access the system.

## Ticket
The ticket object will contain  the attributes:
* quantity, ticketID, and eventID.
