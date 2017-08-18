Use case 1 (User to User): User follows another user.
1. Log in as Alice (alice/alice). 
2. Search for Northeastern by putting 'Northeastern' and 'Boston' into the search bar on the nav bar. (Alternatively, click it on Alice's list of visited places if it's there.)
3. Click the first result, Northeastern University.
4. On this place page, you will see that a user named 'test' has written a review, giving Northeastern 1/5 and saying 'Go BU' in the bottom right panel. Click on his name (test, a blue hyperlink) to visit his profile.
5. On test's profile, you will see a circular button on the right side that you can use to follow/unfollow him. It will demonstrate it's current state.
6. Return to Alice's profile, (click 'Profile' in the top right) to see the status updated, whether you followed or unfollowed 'test'.

Use case 2 (user to domain object): User marks a place as visited.
1. Log in as Alice (alice/alice).
2. Search for Northeastern by putting 'Northeastern' and 'Boston' into the search bar on the nav bar. (Alternatively, click it on Alice's list of visited places if it's there.)
3. Click the first result, Northeastern University.
4. On this place page, you will see a 'visited' button in the top right, representing the current state of whether or not Alice has visited NEU. Click it, and it will represent its current state.
6. Return to Alice's profile, (click 'Profile' in the top right) to see the status updated, whether you visited or unvisited the location. If you visited the location, you will see it added to Alice's list of visited places in the bottom left. 

User case 3 (object to object): User writes a review for a place. Another user sees it.
1. Log in as Alice (alice/alice).
2. Search for Northeastern by putting 'Northeastern' and 'Boston' into the search bar on the nav bar. (Alternatively, click it on Alice's list of visited places if it's there.)
3. Click the first result, Northeastern University.
4. On the place page, you will see a 'write review' button in the top right, represented by a pencil in a circle. Click it.
5. A modal will pop up where you can give NEU a rating and a review. Fill it out and press submit.
6. The review will now appear in the bottom right of the page. 
7. Log out of Alice's account (top right, 'Logout' button in nav)
8. Log into the test account (test/test)
9. Repeat step 2,3 to get to NEU page
10. Logged in as test, you will see Alice's review in the Bottom right, as the review is associated to the location. You can use it to get to Alice's profile too!

User case 4 (search): User searches for a new place.
The other test cases were actually already doing this! When you search on the application, you are always searching across Google's Place API. When you click a place, a local record is created, unless one already exists in which case it is simply returned. 
1. Log in as Alice (alice/alice).
2. Search for 'food' in 'Boston' using the search in the nav bar, or on the home page. You'll see a large list of results pop up. Click something different, that hasn't been clicked before probably. (You can confirm that this place did not exist by logging into the admin account (Admin/admin) prior, clicking the 'Admin' button in the nav and seeing which places exist in the db already). 
3. You'll be brought to a new place page for that result. If you mark it as visited, and write a review, you can then log into another account like in test case 3 to get back to that same place page!

