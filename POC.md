I'm currently getting the following error, which our Professor has said he will be covering in class on Monday. 

`XMLHttpRequest cannot load https://maps.googleapis.com/maps/api/place/textsearch/json?query=test&key=AIzaSyDTKeMGhvu0jabXMmqlQK1_kue5NIrgXbk. No 'Access-Control-Allow-Origin' header is present on the requested resource. Origin 'http://localhost:3000' is therefore not allowed access.` 

My understanding is that my requests must be made from the backend server in order to get around this issue. Google does have a Javascript version of their web service that I attempted to use, however I couldn't implement our same 'promise' structure using it, as it intends to interact with an existing 'map' and thus has a single callback, not following an MVC structure. 

I have checked in the work that I have complete for this assignment, which was creating my skeletons of the controllers and pages needed to make the POC, and will complete them once we go over this topic in class on Monday.