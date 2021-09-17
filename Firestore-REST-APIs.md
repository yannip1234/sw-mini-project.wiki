# Documentation of REST APIs

The purpose of our REST APIs is to have a place that can keep track of a user's shopping list. This involves working with Firebase's Firestore database, where we can send a new or updated shopping list using a POST API and retrieve an existing user's shopping list using a GET API. The JSON file is kept inside the collection "users," which includes a user's email, followed by different items labelled as food1, food2, food3, etc. These documents contain the FDC id that can be used to retrieve nutritional information about the specified food. This ensures the most up-to-date shopping list with items with their respective information, and it parses the name, brand name, ingredients, and nutrients from the FDA API's JSON file, which is called and used after signing in. 

### POST API
```
https://api.nal.usda.gov/fdc/v1/foods/search?api_key=DEMO_KEY
```

### GET API
```
https://api.nal.usda.gov/fdc/v1/foods/search?api_key=DEMO_KEY
```