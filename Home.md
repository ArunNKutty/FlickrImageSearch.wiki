Welcome to the FlickrImageSearch wiki!

Welcome to the FlickrImageSearch wiki!

This app uses Flickr's API to get images which uses "flickr.photos.search" tag from Flickr to get images based on text searched

Architecture Followed :+1: 

* This app uses an Activity as a Main Controller and uses Navigation Manager to navigate between fragments . Hence there is
one main activity called as ImageSearchMainActivity and rest all are fragments . ImageSearchFragment takes care of listing of search results and taking input from the user . ImageDetailFragment shows detail image 
* For API calls , I have used Retrofit 2 in combination with AsyncTaskLoader so that caching and activity orientation changes are handled properly . 


Remaining :+1: 

Test case is pending as I had time bound myself for 3 hrs .
Animations (Shared element transitions)
Colors are default ones


