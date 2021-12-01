Details about body/param/query check this [https://stackoverflow.com/questions/25385559/rest-api-best-practices-args-in-query-string-vs-in-request-body](https://stackoverflow.com/questions/25385559/rest-api-best-practices-args-in-query-string-vs-in-request-body)

## Recipe

| Method Name | Endpoint | body/param/query | description | response |
| --- | --- | --- | --- | --- |
| GET | /api?id= | Query: id(string) | Get recipe by Id | One recipe JSON object |
| GET | /api?ids= | Query: ids(string of comma separated ids) | Get recipes by Id | Array of recipe JSON objects |
| GET | /api?name=&tags=&page= | Query: name(optional, string), tags(optional, array of string), page(optional, int) | Get recipes by search | Array of recipe JSON objects |
| GET | /api?counts&name=&tags=&page= | Query: counts(none), name(optional, string), tags(optional, array of string), page(optional, int) | Get number of pages of results | Int number of results and pages |
| POST | /api | Body: recipe object | Post(create) one recipe | One recipe JSON object |
| PUT | /api | Body: recipe object | Put(update) one recipe | 200 |
| DEL | /api?id= | Query: recipe id | Delete one recipe | 200 |

**Request to create new recipe JSON object** (\*: required)
```
{
  name *
  author * (user id, provided in user JSON object)
  description
  datePosted * (call something like Date())
  servingSize
  image
  tags[string]
  cookTime
  difficulty
  ingredients{ingredientString: quantityString, ingredientString: quantityString}
  steps[string] * (length >= 1)
}
```

**Request to update a recipe JSON object** (\*: required)  
If an optional field is not provided, back end won't update in database
```
{
  id *
  name
  description
  datePosted * (call a new Date())
  servingSize
  image
  tags[string]
  cookTime
  difficulty
  ingredients{ingredientString: quantityString, ingredientString: quantityString}
  steps[string] 
}
```

**Response recipe JSON object**
```
{
  _id
  name
  author (string of username)
  description
  datePosted
  servingSize
  image
  tags[string]
  cookTime
  difficulty
  ingredients{ingredientString: quantityString, ingredientString: quantityString}
  steps[string] (length >= 1)
  comments[string] (check data type with Eric)
}
```

**Usage**

```
let newRecipe = {}

const query = "<key1>=<value1>&<key2>=<value2>
// ie "name=cookie&tag=halloween"

const url='http://127.0.0.1:3030/api?'+query;
let response = await fetch(url, {
    method: 'GET', // *GET, POST, PUT, DELETE, etc.
    // body: JSON.stringify(newRecipe)
    // Note that body is only needed for POST/PUT, to insert new
    // information into the database. Omit for GET
})
.then((response) => response.json())
.then((data) => {
    console.log("Search Results:");
    console.log(data);
    return data
})
.catch((err) => {
    console.log('Error searching for recipes');
    reject(err);
});
```

## User

| Method Name | Endpoint | body/param/query | description | response |
| --- | --- | --- | --- | --- |
| GET | /api/user?id= | param: id | Get username by user id. If user doesn't exist, return 404 | Json object of user data |
| POST | /api/user?email= | query: email, body: user profile Json object | Get all data of one user by email. If user doesn&#39;t exist, create new user | Json object of user data |
| PUT | /api/user/saved?userId={}&amp;recipeId={} | Query: user id and recipe id | Add recipe to saved | Updated user Json object |
| DEL | /api/user/saved?userId={}&amp;recipeId={} | Query: user id and recipe id | Delete recipe from saved list | Updated user Json object|

**Request user JSON object**
(Everything from Google API)  
```
{
  username
  email
  imageURL
}
```

**Response user JSON object**
```
{
  _id
  username
  email
  imageURL
  savedRecipe[] (array of recipe id)
  myRecipe[] (array of recipe id)
}
```

## Comment
More research necessary to determine how this would work. 