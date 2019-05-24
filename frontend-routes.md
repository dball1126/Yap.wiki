## Frontend Routes
Our components are organized as follows:
---------
Root/App
----------
    NAVBAR

        LeftNav - Write a review
        RightNav - Log in, Sign up, Profile page
        Search
----------
    MAIN

        Categories
        Popular businesses
        Recent reviews
        Recent Activity
------------
    FOOTER
--------------
        CREDITS

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.

Frontend Routes
----- --------------- ----- ---------------------------
|Path               |	Component         | Details |
 ------------------- --------------------- ---------
 
| /	                     | Homepage	      | homepage |

| /login                 |SessionForm     | Form for log in |

| /signup                | SessionForm    |	Form for sign up |

| /users/:userId         | UserShow       | User's profile |

| /reviews/new           |ReviewForm      | Create review form |

| /reviews/:reviewId     |ReviewShow      | Review view |

| /reviews/:reviewId/edit|ReviewForm      | Edit review form |

| /businesses            | BusinessIndex  | All businesses view | 

| /businesses/:businessId| businessShow   | businessView |
------- ---------- ------------ --------- ----- ------ -------