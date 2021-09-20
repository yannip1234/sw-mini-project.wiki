The USDA API allowed us to query the US Department of Agriculture’s vast database of foods and its nutritional value. Although not perfect (who needs protein shakes when tap water has 209g?!), it serves as a quick and easy way to get a general overview of many foods. 

### Base URL
```
https://api.nal.usda.gov/fdc/v1/foods/search?api_key=DEMO_KEY
```
### Search by ingredient
``` 
POST {"query": "Cheddar cheese"}
```
### Search by barcode
```
GET ?query=BARCODE_ID
```