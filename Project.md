### Overview of Problem

It amazes me how quickly I'm able to fall into a weekly routine in a city with as many opportunities as Boston. Whether it be the restaurant I go to for dinner, the space I choose to study in, or the activity I do to have some fun on the weekend, I find myself repeating the same things a _lot_. My exercise of choice is running, and when I go for runs in Boston, I rarely run the same path twice as I like to keep things interesting- that's the type of thinking that I'd like to apply to my visiting of places.

### Project Plan

I plan to create a web-app that helps users discover and share new places to spend their time at. This app will allow the user to search for new places in their city, and keep track of where they've been. Aside from searching, users will also be able to find new places by interacting with other user profiles. Through browsing places, users will be able to create a to-do list of sorts, from which they can check off places as they're visited. On their profiles, users will be encouraged to share their favorite places with other users. 

In order to accomplish this, I will be using a location API. I will begin by exploring the [Google Places API](https://developers.google.com/places/) which seems to have enough information to populate basic 'place' pages, and interacts well with a few other of their APIs that I could expand this project with. For example, I could add maps and photos to the pages to make them more useful to a user. I also looked at APIs such as Foursquare's to account for more 'user-driven' data, but tentatively went with Google's for the sake of simplicity.
***

### Potential Domain Objects

The domain objects for this application would include places that the users can search for, reviews that they can leave for places, and lists that they can create of places. There would probably be different list types, where some lists are automatically generated based on a users usage of the application, and others are created by them to express their tastes in places.
1. Place {name, location, phone, description, type, url}
2. Review {place, user(author), text}
3. List {title, description, places, user(owner), type}

### Potential Human Users

Not including anonymous/admin users, I'll probably only need to create one basic user for the scope of my project. Here are a few more though- they could come in time as I expand on my idea.
1. A regular 'customer' user. Someone who is using the application to find new places and share them with their friends.
2. A place 'owner'. Someone who owns one of the places and is able to administrate the page for that place, respond to user reviews, and see trends of (anonymous) user activity.
3. A 'convention guest'. A subset of a customer user, where the app could be used at a place such as a convention, university, or amusement park to give them a tailored experience. Search would be limited to a specific area, and the content would be served more directly to the user. This concept could be expanded to towns, if a town or city would want to run such a service.

### Goals

Customer
- Find a new place to visit.
- View a friend's favorite places.
- Mark a place as visited.

Owner
- Change some of their place's information.
- Respond to a user review, clarify or rectify an issue.
- View their recent number of visits.

Convention Guest
- Make the most out of their visit, find the top activities.
- See a schedule of when certain places are active, plan their day.
- Get up to date, official information provided by the event (not crowd sourced).

### User-User Relationships

Customer
- Add another customer as a friend
- View a friend's top places

Owner
- Respond to a customer's review
- View a customer's public profile

Convention Guest
- Add another convention guest to your 'group'
- Contact a convention employee with questions or concerns

### User-DO Relationships

Customer
- Add a place to their to-visit list
- Write a review for a place

Owner
- Edit a place's description
- Respond to a review

Convention Guest
- Add a place to their itinerary
- Mark a place as visited

### DO-DO Relationships

Place
- is visited by many users
- is owned by a user

Review
- is written by a user
- is written for a place

List
- has many places
- is created by a user
