## UC1: login
<html>
<body>
<!--StartFragment-->

Use Case Section | Text
-- | --
Use Case Name | Login
Scope | Allow the user to make an account and login.
Level | User goal: The ability to login.
Primary Actor | The user wishing to login/create an account.
Stakeholders and Interests | A person wishing to use the CofC ticket system.
Preconditions | The user must have a pre-existing account or create an account using a valid email and password.
Success Guarantee | The user must successfully enter their current login credentials. The user must successfully create an account using a valid email and password. 
Main Success Scenario | The user will enter their email/username and enter the correct password then click login. The user will click create an account and enter their email and password then follow the login steps once their account is created. 
Extensions | If the wrong password or email is used, the user will not be granted to login. The application will prompt the user to try again or create an account. 
Special Requirements | The user must have an existing account or create an existing account. Once an account is created the user will receive confirmation via email. 
Technology and Data Variations List | The user will need a valid email to create an account. 
Frequency of Occurrence | Every time the user wishes to use their account to purchase tickets. 
Miscellaneous | Will the college make users create accounts using a @g.cofc.edu email?? 

<!--EndFragment-->
</body>
</html>




## UC2: Purchase
<html>
<body>
<!--StartFragment-->

Use Case Section | Text
-- | --
Use Case Name | Purchasing a Ticket
Scope | A logged-in user purchases a ticket using the CofC ticketing system. 
Level | User goal: Purchasing tickets via the ticketing system. 
Primary Actor | The logged in user wishing to purchase a ticket. 
Stakeholders and Interests | A user trying to purchase a ticket.
Preconditions | The user must be logged in.
Success Guarantee | The user must be logged in and their transaction must be approved. 
Main Success Scenario | The user will login, find the ticket they desire, add it to their cart, purchase the tickets using a valid payment and recieve an email receipt and ticket pdf/QR. 
Extensions | If the user's payment is denied, it will ask for another payment method. The user must be logged in to view any of these options. 
Special Requirements | The payment method has to communicate with the CofC gateway to ensure the payment is successful. 
Technology and Data Variations List | Payment information entered using a keyboard. Payment confirmation sent via email. 
Frequency of Occurrence | This will occur until the user has purchased their desired number of tickets. 
Miscellaneous | The developers are debating the idea of adding alternate payment methods such as PayPal and Quadpay.

<!--EndFragment-->
</body>
</html>




## UC3: Search
<html>
<body>
<!--StartFragment-->

Use Case Section | Text
-- | --
Use Case Name | Search
Scope | Allow users to search events when clicking on the search bar.
Level | User goal: The ability to login.
Primary Actor | The user wishing to login/create an account.
Stakeholders and Interests | mainly the user wishing to use the CofC ticket system.
Preconditions | none
Success Guarantee | The user must successfully enter a query in the search bar and get a list of events. 
Main Success Scenario | The user will enter a keyword into the search bar, the results after the search should be event related to that keyword. 
Extensions | If no related events are available, the user will be notified of this.  (UI SHOULD STILL SHOW SOME AVAILABLE EVENTS)
Special Requirements | 
Technology and Data Variations List | The user will need a valid email to create an account. 
Frequency of Occurrence | **very frequent**, every time the users wish to look up or buy a ticket. 
Miscellaneous | entry mistakes by the users when using the search bar
<!--EndFragment-->
</body>
</html>


## UC4: Receipt I
<html>
<body>
<!--StartFragment-->

Use Case Section | Text
-- | --
Scope | Allow the user to make an account and login.
Level | User goal: The ability to login.
Primary Actor | The user wishing to login/create an account.
Stakeholders and Interests | A person wishing to use the CofC ticket system.
Preconditions | The user must have a pre-existing account or create an account using a valid email and password.
Success Guarantee | The user must successfully enter their current login credentials. The user must successfully create an account using a valid email and password.
Main Success Scenario | The user will enter their email/username and enter the correct password then click login. The user will click create an account and enter their email and password then follow the login steps once their account is created.
Extensions | If the wrong password or email is used, the user will not be granted to login. The application will prompt the user to try again or create an account.
Special Requirements | The user must have an existing account or create an existing account. Once an account is created the user will receive confirmation via email.
Technology and Data Variations List | The user will need a valid email to create an account.
Frequency of Occurrence | Every time the user wishes to use their account to purchase tickets.
Miscellaneous | Will the college make users create accounts using a @g.cofc.edu email??

<!--EndFragment-->
</body>
</html>
<!--EndFragment-->
</body>
</html>