### Testing Overview
For testing we are using Jest and Enzyme.
* Jest comes with the `create-react-app` package.
* Just follow this guide for initial Enzyme setup and to learn how to write some basic tests: https://blog.logrocket.com/getting-started-with-enzyme-for-react-a106b58fc53b/
* **NOTE:** in this guide where it says `npm i — save-dev enzyme enzyme-adapter-react-16` you should instead use `npm i --save-dev enzyme enzyme-adapter-react-16` 


***
### Rendering and Snapshot Tests
All of our components are being tested for proper rendering and also being compared to snapshots.
* Using ReactDom.render() and shallow rendering from Enzyme we can test if the page is rendering correctly without failure.
* Using renderer from `react-test-renderer` we are able to create a snapshot of our component.
* We save these snapshots in Anitracker/src/tests/_snapshots_
* Every time our tests run, they render the component and compare it to the snapshot we have saved. 


***
### React Functionality Tests
Currently working on getting testing for React functionality, such as testing clickable objects and whether the clicks work as intended.
