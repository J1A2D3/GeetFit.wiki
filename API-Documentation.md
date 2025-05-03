Purpose: Document the Web APIs and your own cloud functions used by the app, including endpoints, request methods, and data formats.
API Endpoints: List of API endpoints with descriptions of their purpose.
Request and Response Formats: Details of the expected request and response formats, including headers, parameters, and body content. If JSON is used, then provide the JSON schema.
Authentication: Description of any authentication mechanisms used (e.g. API keys and how they are managed).

# API Documentation
## Calorie Ninja
Calorie Ninja is the API we went with for our calorie counting feature.  This API intakes one or multiple foods and returns a Json with all of the nutrition data on said food. To access the API the entry point is ``` https://api.calorieninjas.com/v1/nutrition ``` and it uses a parameter ```query=[food_item]```. The header includes ```X-Api-Key``` which is where the API key is given to the API.  the schema for a multi food Json is as follows:
``` {
  "items": [
    {
      "sugar_g": 13.3,
      "fiber_g": 4,
      "serving_size_g": 283.495,
      "sodium_mg": 8,
      "name": "onion",
      "potassium_mg": 99,
      "fat_saturated_g": 0.1,
      "fat_total_g": 0.5,
      "calories": 126.7,
      "cholesterol_mg": 0,
      "protein_g": 3.9,
      "carbohydrates_total_g": 28.6
    },
    {
      "sugar_g": 2.6,
      "fiber_g": 1.2,
      "serving_size_g": 100,
      "sodium_mg": 4,
      "name": "tomato",
      "potassium_mg": 23,
      "fat_saturated_g": 0,
      "fat_total_g": 0.2,
      "calories": 18.2,
      "cholesterol_mg": 0,
      "protein_g": 0.9,
      "carbohydrates_total_g": 3.9
    }
  ]
}
```

## ZenQuotes
The zen quotes API is used on the daily goals screen of our app.  This API requires no key and uses the following call: ```https://zenquotes.io/api/random```.  The response of the API call is a Json formatted as such:
```
[
  {
    "q": "",
    "a": "",
    "h": ""
  }
]
```
q being the quote (string), a being the author (string) and h being a formatted version of the quote (string).