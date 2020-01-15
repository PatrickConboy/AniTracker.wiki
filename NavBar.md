### NavBar Documentation

The NavBar uses React Router to create the different routes for each page of the website (Home, Search, Anime List).
* The route is what displays in the web address when you visit a page. `www.anitracker.com/searchpage`
* `<NavLink>` defines the text the user sees and what route it links to.
* `<Route>` tells React what the path is and what component to render for that path.
* `<Switch>` is necessary to make `<Route>` work for some reason. Can probably read up on this somewhere.
* Further documentation on React Router: [Click Me](https://reacttraining.com/react-router/web/guides/quick-start)