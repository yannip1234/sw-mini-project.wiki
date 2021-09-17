The purpose of our REST APIs is to have a place that can keep track of a user's shopping list. This involves working with Firebase's Firestore database, where we can send a new or updated shopping list using a POST API and retrieve an existing user's shopping list using a GET API. The JSON file is kept inside the collection "users," which includes a user's email, followed by different items labelled as food1, food2, food3, etc. These documents contain a unique FDC id that can be used to retrieve nutritional information about the specified food. This ensures the most up-to-date shopping list of items with their respective information, and it parses the name, brand name, ingredients, and nutrients from the FDA API, which is called and used after signing in. 

### POST API
```
stored.forEach((key, value) async {
          id = value;
          final response = await http.get(Uri.parse(
              'https://api.nal.usda.gov/fdc/v1/foods/search?query=' +
                  id +
                  '&pageSize=2&api_key=zoLDtB28FubnioDyjhhrgpp2rmkZAnHmf2G3QXVP'));
          Welcome welcome = new Welcome.fromJson(json.decode(response.body));
          WelcomeFoods obj = welcome.foods![0]!;
          _saved.add(obj);
        });
```

### GET API
```
https://api.nal.usda.gov/fdc/v1/foods/search?api_key=DEMO_KEY
```