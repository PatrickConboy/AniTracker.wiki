### Search Page

The componentDidMount() method allows us to load things before the webpage actually renders. 
* In this case, we use it to make a query to Firebase and get the list of anime we currently have in our database.
* This has to be fetched before rendering or it won't show up properly.
* Once the data is fetched, we use this.setState to populate our list of anime to be displayed in render()


***

In render(), we are simply rendering a FilteredSearchList component that is being imported to Search Page.
* FilteredSearchList handles all the actual backbone of displaying the anime list, updating it, the search bar that we can type in, and making the anime clickable links.