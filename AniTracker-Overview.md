### [NavBar](https://github.com/PatrickConboy/AniTracker/wiki/NavBar)
The NavBar makes use of React Router and Switch to create clickable links to the various paths of our website. This is pretty straightforward when you read the code for NavBar. Nothing else is going on here.

***

### [Home Page](https://github.com/PatrickConboy/AniTracker/wiki/Home-Page)
The home page is just there to serve as a static welcome to the website. Later on, there may be functionality for creating an account and logging in put on the home page. This is considered low priority over the other basic functionalities of the website.

***

### [Search Page](https://github.com/PatrickConboy/AniTracker/wiki/Search-Page)
The search page allows our user to search the database of anime on the website. This React component makes use of Filtered Search List, outlined below, to handle the filtering and rendering of the search bar input and the list itself. 

Search Page simply creates a list of anime in state and then populates this list by querying our Firebase Firestore for all the anime currently in the database. It only pulls the names though. Search Page then renders a Filtered Search List object and passes in that list of anime names.

***

### [Filtered Search List](https://github.com/PatrickConboy/AniTracker/wiki/Filtered-Search-List)
Filtered Search List takes in a list of anime names from the Search Page through it's props. It then creates a state with a "filtered" list, isSearchList set to true, isAnimePage set to false, and animeName set to an empty string.

The Filtered list gives us a separate list of the anime names passed in so we can filter this one without messing with the original list. This way, you can type something in the search bar, get the filtered list displayed, and then erase what you typed in the search bar to have the original list displayed again. If we altered the original list we would be stuck with the filtered list and not able to display the full list of anime again.

isSearchList and isAnimePage allow us to display two different React components depending on which variable is set to True. This is used so that when we click on one of the names of an anime in the search list, it will set isAnimePage to true and isSearchList to false and display the individual page for that anime. 

animeName is simply used as a way to pass the name of the anime that was clicked on to the Anime Page React component when we set isAnimePage to true.

***

### [Anime Page](https://github.com/PatrickConboy/AniTracker/wiki/Anime-Page)
The anime page component is very simple. It takes in the name of the anime passed to it from either Anime List Page or Search Page and then queries Firestore to get all the information on that anime. All of this info is then displayed on the screen for the user to see. 

There are two buttons here, add to list and remove from list.
Add to list will push the name of that anime to Firebase and add it to the list of anime the user has added to their list.
Remove from list will do the opposite.

Later iterations will provide the option to track the number of episodes watched and the status of the show (watching, plan to watch, etc.).

***

### [Anime List Page](https://github.com/PatrickConboy/AniTracker/wiki/Anime-List-Page)
The Anime List Page allows the user to see their personal list of anime that they've added to the list. This allows them to track what shows they are watching, plan to watch, have dropped, etc..

For now, this list just shows the list of shows the user has on their list.

Later iterations will display the number of episodes watched, a rating of the show that the user can set, and the status of the show. These are all set on the anime page, not on this page.

If they click on the name of one of the anime in the list they will be taken to that individual anime's page via the Anime Page React component. The name of the anime is passed to the Anime Page component when this happens.

