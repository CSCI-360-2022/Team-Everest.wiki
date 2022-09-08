## UC1: login
Main Success Scenario: the user enters the correct login credentials.
Precondition: user has account.  If precondition not met, then -> UC3.
Alternate scenarios: 
1.1: if the user enters correct username but wrong password, then user must be notified that the password is wrong.

1.2: if the user enters invalid username, then user must be notified that the username is invalid and suggested into making an account.

1.3: user forgot password, there should be a “forgot password” the user can press anytime, but if user fails to provide the correct password, then our system should remind the user to reset their password using other types of authentications.


## UC2: ticket search
precondition: user has logged in. If precondition is not met, then -> UC1.
main success scenario : the primary actor clicks on the search-bar and is able to view different events and add events to their cart.
alternate scenarios: 
2.1 if actor tries to search a non-existing coming event, then the system should notified there are no result from their search.

2.2 if pr


