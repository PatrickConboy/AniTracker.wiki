### Filtered Search List

This component takes in the list of anime currently in our Firebase database and displays it on the screen. 
* From here we get functionality for the search bar which is just an `<input>` object with an onChange call. 
* Our state has isSearchList and isAnimePage that are either true/false and let React know which page to render.
* onChange handles populating the new filtered list depending on what the user typed in the input box.
* componentDidMount() makes sure to populate our list for displaying on the screen before the webpage renders.
* UNSAFE_componentWillReceiveProps() handles re-rendering the displayed list whenever the user types in the input box.

***
componentDidMount() just makes sure to pass in our anime list from the props to be rendered before rendering initially.

***
UNSAFE_componentWillReceiveProps() is going to update our displayed list of anime after a user types in the search box.

***
handleChange() is going to update our filtered list of anime that is being displayed when the user types in the search box.

***
showAnimePage() is going to change the state to have isAnimePage be true and isSearchList be false. 
* This will tell our React code to render the anime page of the anime that has been clicked on and not the search page.

***
animePage() defines the return object of the individual anime page.
* It's just calling the AnimePage component and passing in the name of the anime that the user clicked on.

***
The return() statement in our render() call is just telling React to render whichever state object is currently set to true, either isSearchList or isAnimePage.