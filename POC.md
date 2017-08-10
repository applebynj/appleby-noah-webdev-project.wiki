**Update (8/10)**
With the help of the video that the professor posted the other day, I was able to get past my cross origin issue described below this morning. I will be finishing project 3 tonight after work now that I have gotten past this issue. My search is working, and I just need to finish implementing the front end for the 'profile' page (for which the back end service call already exists).

Here is the functioning search page: https://appleby-noah-webdev.herokuapp.com/project/index.html

If you enter a detailed search term (such as `pizza+near+Boston`), you will see the search results populate via the Google Places API below the search bar. Currently, you need to put + between all the words instead of spaces, I will fix that tonight by replacing escape characters as well. 
***

I'm currently facing the following error when trying to make calls to my web service (Google Places), which our Professor has said he will be covering in class on Monday (on [Piazza](https://piazza.com/class/j2963bd8jpz51j?cid=885)). 

`XMLHttpRequest cannot load https://maps.googleapis.com/maps/api/place/textsearch/json?query=test&key=AIzaSyDTKeMGhvu0jabXMmqlQK1_kue5NIrgXbk. No 'Access-Control-Allow-Origin' header is present on the requested resource. Origin 'http://localhost:3000' is therefore not allowed access.` 

My understanding is that my requests must be made from the backend server in order to get around this issue. Google does have a Javascript version of their web service that I attempted to use, however I couldn't implement our same 'promise' structure using it, as it intends to interact with an existing 'map' and thus has a single callback, not following an MVC structure. 

I have checked in the work that I have complete for this assignment, which was creating my skeletons of the controllers and pages needed to make the POC, and will complete them once we go over this topic in class on Monday. I have both http and javascript versions of my requests written, and have implemented them across controllers for both a search page and a 'profile' page for places. Currently, the data is just thrown in as I was trying to see the request values to build the page out, dumping the JSON right on there via `{{model.place}}` for example.

Finally, I did attempt to move these calls to the backend, but will require some other API I believe to make the http calls. I'm going to experiment with this ahead of class this weekend.