Details about body/param/query check this [https://stackoverflow.com/questions/25385559/rest-api-best-practices-args-in-query-string-vs-in-request-body](https://stackoverflow.com/questions/25385559/rest-api-best-practices-args-in-query-string-vs-in-request-body)

## Recipe

| Method Name | Endpoint | body/param/query | description | response |
| --- | --- | --- | --- | --- |
| GET | /api?page= | Query: page number | Get all recipe info | Array of recipe JSON objects |
| GET | /api?id= | Query: id | Get recipe by Id | One recipe JSON object |
| GET | /api/search?name= | Query: name | Get recipes by name | Array of recipe JSON objects |
| GET | /api/search?name=&tags= | Query: name(string)tags(array of string) | Get recipes by search | Array of recipe JSON objects |
| POST | /api | Body: recipe object | Post(create) one recipe | 200 |
| PUT | /api | Body: recipe object | Put(update) one recipe | 200 |
| DEL | /api?id= | Query: recipe id | Delete one recipe | 200 |

**Request recipe JSON object** (\*: required)
```
{
  name *
  author * (user id, provided in user JSON object)
  description
  datePosted * (call something like Date())
  serving size
  image
  tags[]
  prepTime
  cookTime
  difficulty
  ingredients[]
  steps[] * (length >= 1)
}
```

**Response recipe JSON object**
```
{
  _id
  name
  author
  description
  datePosted
  serving size
  image
  tags[]
  prepTime
  cookTime
  difficulty
  ingredients[]
  steps[] (length >= 1)
  comments (some id or url or API to Disqus, check with Eric)
}
```

## User

| Method Name | Endpoint | body/param/query | description | response |
| --- | --- | --- | --- | --- |
| GET | /api/user/profile?id= | query:id | Get username by user id | Json object of User name |
| GET | /api/user/:email | Param: email | Get all data of one user by email. If user doesn&#39;t exist, create new user | Json object of user data |
| GET | /api/user/:id | Param: id | Get all data of one user by id. If user doesn&#39;t exist, return 404 | Json object of user data |
| PUT | /api/user/saved?userId={}&amp;recipeId={} | Query: user id and recipe id | Add recipe to saved | 200 |
| DEL | /api/user/saved?userId={}&amp;recipeId={} | Query: user id and recipe id | Delete recipe from saved list | 200 |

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