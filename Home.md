Welcome to the Movie-App wiki!

Most of us can relate to kicking back on the couch and enjoying a movie with friends and family. In this project, I will build an app to allow users to discover the most popular movies playing.

# Stage 1:  
## Main Discovery Screen, A Details View, and Settings
### User Experience
I’ll build the core experience of movies app.

* Upon launch, present the user with an grid arrangement of movie posters.
* Allow your user to change sort order via a setting:
* The sort order can be by most popular, or by top rated
* Allow the user to tap on a movie poster and transition to a details screen with additional information such as:
original title
movie poster image thumbnail
A plot synopsis (called overview in the api)
user rating (called vote_average in the api)
release date

***
# Stage 2:
## Error Handling
* Handle errors gracefully
## Offline Support
* Add Context Providers for Android
* Add Core Data for iOS
## Support Multiple Screens
* Add support for iPad
* Add support for Android Tablets

***

# Stage 3:
## Play trailers, Read Reviews, Favourites
### User Experience
* I’ll add more information to movie details view:
* I’ll allow users to view and play trailers ( either in the youtube app or a web browser).
* I'll allow users to read reviews of a selected movie.
* I’ll also allow users to mark a movie as a favourite in the details view by tapping a button(star). This is for a local movies collection that I will maintain and does not require an API request.
* I’ll modify the existing sorting criteria for the main view to include an additional pivot to show their favourites collection.
