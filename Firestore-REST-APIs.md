The purpose of our REST APIs is to have a place that can keep track of a user's shopping list. This involves working with Firebase's Firestore database, where we can send a new or updated shopping list using a POST API (lines 303-336 in main.dart) and retrieve an existing user's shopping list using a GET API (lines 351-382 and 419-450 in main.dart). The JSON file is kept inside the collection "users," which includes a user's email, followed by different items labelled as food1, food2, food3, etc. These documents contain a unique FDC id that can be used to retrieve nutritional information about the specified food. This ensures the most up-to-date shopping list of items with their respective information, and it parses the name, brand name, ingredients, and nutrients from the FDA API, which is called and used after signing in. Written below is pseudocode of our REST APIs. 

### POST API
```
Initialize label for document
Check if shopping list is empty in app
Iterate through JSON file of shopping list from app
POST fdcId in collection "users" docs "_currentUser!.email"
Update label for next potential document
Sign out
Clear _saved
```

### GET API
```
Check if shopping list exists in database
GET querySnapshot.docs from collection "users"
Identify user through email
Iterate through JSON file of shopping list from database
GET ?query=FDC_ID from each document
Identify specific food and its nutritional information
Add to _saved 
```