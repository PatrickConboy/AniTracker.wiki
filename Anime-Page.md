### Anime Page

This page takes in an anime name and uses that to query our database for all the info on that anime.
* Once querying is done in componentDidMount() the page is rendered with all the info from the database on that particular anime.

Can push things to Firebase firestore using .set() like so...
* `const db = await firebase.firestore()`
    * `await db.collection("personalList").doc(this.state.animeName).set({`
      * `name: this.state.animeName`
    * `})`
    * `.catch(function(error) {`
      * `console.error("Error writing document: ", error)`
    * `})`