# AniTracker Documentation

## Setup Environment

1. Clone repository locally.
2. Navigate to repository in console/terminal.
3. Run the command `npm install` to install all dependencies from package.json.
4. To run Jest tests, you can run the command `npm test` to run tests once or `npm test jest:watch` to have tests continually run anytime you save your code.
5. To run the website locally, simply run the command: `npm start`.


## Documentation of individual tools

### React
- To create a new React app/project, navigate to where you want the project folder, then run: `npx create-react-app app-name-here`
- To run react app using npm (must be in AniTracker folder, then run command): `npm start`
1. When running `npm start` you can edit your code, save it, and watch the changes in real-time in your browser.
- To test your React app just run the command: `npm test`
1. While running `npm test` you can change your code and the tests will run every time you save.
### Jest
- *If you used create-react-app, Jest will already be included as the base testing library! You don't need to do anything else to setup Jest!* 
- [Jest Installation Documentation](http://parseobjects.com/how-to-install-jest/)
- [Jest Usage Documentation](https://jestjs.io/)
- [Full Documentation on Jest Tools](https://flaviocopes.com/jest/)
### Enzyme
- Just follow this guide for initial Enzyme setup and to learn how to write some basic tests: https://blog.logrocket.com/getting-started-with-enzyme-for-react-a106b58fc53b/
- **NOTE:** in this guide where it says `npm i — save-dev enzyme enzyme-adapter-react-16` you should instead use `npm i --save-dev enzyme enzyme-adapter-react-16`
### Firebase
- Setting up your firebase.js file should look like the following code snippet...
- `import firebase from "firebase"`
- `const config = {credentials for Firebase database go here};`
- `firebase.initializeApp(config)`
- `export default firebase`
- Then, in the file that you want to access Firebase you can use `import firebase from './firebase' 
- Then create a database instance with `const db = firebase.firestore()`
- Now you can use whatever commands you want on the db variable.
- Read up further on this topic [HERE](https://firebase.google.com/docs/database/web/start)

## Documentation of Development Practices
- This project is following mostly agile practices.
- Using user stories to track what should be developed. These are found in the projects tab of the AniTracker GitHub page.
- User stories are prioritized using the MoSCoW method. 
1. [M] is Must have. These are required for basic website functionality.
2. [S] is Should have. You should have it, but the website can run basic functionality without it.
3. [C] is Could have. You could implement these if you have time. Good to add in after all M and S are done.
4. [W] is Want to have. These aren't essential at all and should be done last. 
- Using test-driven development.
- Using weekly iterations. Some iterations might be for two weeks.





