<a name="top"></a>
# Recipeify api v1.0.0

Recipeify - Your intelligent and personalized recipe one-stop-shop, allowing you to find your next cooked meal quicker

 - [explore\explore.js](#explore\explore.js)
   - [Explore](#Explore)
 - [recommend.js](#recommend.js)
   - [Personal](#Personal)
   - [Popular](#Popular)
 - [search.js](#search.js)
   - [Recipes](#Recipes)
   - [Ids](#Ids)
 - [users\users.js](#users\users.js)
   - [Get Preferences](#GetPreferences)
   - [Edit Preferences](#EditPreferences)
   - [Get Recipes](#GetRecipes)
   - [Get Recipes Ids](#GetRecipesIds)
   - [Add Recipes](#AddRecipes)
   - [Remove Recipes](#RemoveRecipes)
   - [Recipes Viewed](#RecipesViewed)
   - [Recently Viewed](#RecentlyViewed)

___


# <a name='explore\explore.js'></a> explore\explore.js

## <a name='Explore'></a> Explore
[Back to top](#top)

<p>Explore returns boxes with recipes ideas based on the time of day, time of year and more.</p>

```
POST /
```

### Parameters - `request Payload`

| Name     | Type       | Description                           |
|----------|------------|---------------------------------------|
| dateString | `String` | <p>value of Date().toString()</p> |
| size | `Int` | <p>number of boxes.</p> |
| amount | `Int` | <p>number of recipes in a box.</p> |

### Examples
Example usage:

```json
https://recipeify.com/api/explore
```

### Success response

#### Success response - `Success 200`

| Name     | Type       | Description                           |
|----------|------------|---------------------------------------|
| explore | `Object[]` | <p>List of recipes boxes.</p> |
| mealByTime | `Object[]` | <p>Json of recipes for the next meal of the day.</p> |
| personal | `Object[]` | <p>Json of recipes, recommended personally for the user.</p> |
| popoular | `Object[]` | <p>Json of recipes, recommended by trending recipes.</p> |

### Success response example

#### Success response example - `Success-Response:`

```json
HTTP/1.1 200 OK
{explore: [{type: "seasonal ingredient", name: "mackerel",…}, {type: "try making", name: "pasta",…},…]
 mealByTime: {name: "Good night! here are some night snack recipes",…}
 personal: [{id: "tasty-5752", title: "3-Hour Pizza Recipe by Tasty",…},…]
 popular: [{id: "tasty-5752", title: "3-Hour Pizza Recipe by Tasty",…},…]
}
```

### Error response

#### Error response - `Error 4xx`

| Name     | Type       | Description                           |
|----------|------------|---------------------------------------|
| HTTP/1.1 |  | <p>400 Bad Request</p> |

# <a name='recommend.js'></a> recommend.js

## <a name='Personal'></a> Personal
[Back to top](#top)

<p>Request for personal recommendation page</p> <p>Authentication needed</p>

```
POST /personal
```

### Parameters - `Parameter`

| Name     | Type       | Description                           |
|----------|------------|---------------------------------------|
| count | `Int` | <p>number of recipes.</p> |

### Examples
Example usage:

```json
https://recipeify.com/api/recommend/personal
```

### Success response example

#### Success response example - `Success-Response:`

```json
HTTP/1.1 200 OK
{id: "tasty-5752", title: "3-Hour Pizza Recipe by Tasty",…}
```

### Error response

#### Error response - `Error 4xx`

| Name     | Type       | Description                           |
|----------|------------|---------------------------------------|
| HTTP/1.1 |  | <p>403 forbidden</p> |

## <a name='Popular'></a> Popular
[Back to top](#top)

<p>Request for popular recommendation page - returns trending recipes.</p>

```
POST /popular
```

### Parameters - `Parameter`

| Name     | Type       | Description                           |
|----------|------------|---------------------------------------|
| count | `Int` | <p>number of recipes.</p> |

### Examples
Example usage:

```json
https://recipeify.com/api/recommend/popular
```

### Success response example

#### Success response example - `Success-Response:`

```json
HTTP/1.1 200 OK
{id: "tasty-5752", title: "3-Hour Pizza Recipe by Tasty",…}
```

# <a name='search.js'></a> search.js

## <a name='Recipes'></a> Recipes
[Back to top](#top)

<p>Search for recipes.</p>

```
POST /recipes
```

### Parameters - `request Payload`

| Name     | Type       | Description                           |
|----------|------------|---------------------------------------|
| freeText | `String` | <p>Free text search.</p> |
| includeTerms | `Object[]` | <p>Terms to include in the search.</p> |
| excludeTerms | `Object[]` | <p>Terms to exclude in the search.</p> |
| diet | `Object[]` | <p>Dietary preferences.</p> |
| cuisine | `Object[]` | <p>Cuisine type search.</p> |
| dishType | `Object[]` | <p>Dish type search.</p> |
| fromCookTime | `Int` | <p>Minimal cooking time.</p> |
| toCookTime | `Int` | <p>Maximal cooking time.</p> |
| size | `Int` | <p>Number of recipes.</p> |

### Examples
Example usage:

```json
https://recipeify.com/api/search/recipes
```

### Success response example

#### Success response example - `Success-Response:`

```json
HTTP/1.1 200 OK
{total: {value: 1398, relation: "eq"},
 items: [{id: "bonappetit-57afb95df1c801a1038bd392", title: "Squashducken",…},…]
}
```

### Error response

#### Error response - `Error 4xx`

| Name     | Type       | Description                           |
|----------|------------|---------------------------------------|
| HTTP/1.1 |  | <p>400 Bad Request</p> |

## <a name='Ids'></a> Ids
[Back to top](#top)

<p>Search for recipes by ids.</p>

```
POST /ids
```

### Parameters - `request Payload`

| Name     | Type       | Description                           |
|----------|------------|---------------------------------------|
| ids | `Object[]` | <p>List of ids to search.</p> |

### Examples
Example usage:

```json
https://recipeify.com/api/search/ids
```

### Success response example

#### Success response example - `Success-Response:`

```json
HTTP/1.1 200 OK
{items: {...}}
```

### Error response

#### Error response - `Error 4xx`

| Name     | Type       | Description                           |
|----------|------------|---------------------------------------|
| HTTP/1.1 |  | <p>400 Bad Request</p> |

# <a name='users.js'></a> users.js

## <a name='GetPreferences'></a> Get Preferences
[Back to top](#top)

<p>Request for users preferences.</p> <p>Authentication needed</p>

```
GET /preferences
```

### Examples
Example usage:

```json
https://recipeify.com/api/users/preferences
```

### Success response

#### Success response - `Success 200`

| Name     | Type       | Description                           |
|----------|------------|---------------------------------------|
| excludeTerms | `Object[]` | <p>List of terms to exclude from recipes.</p> |
| diet | `Object[]` | <p>List of dietary preferences.</p> |


## <a name='EditPreferences'></a> Edit Preferences
[Back to top](#top)

<p>Edit the users preferences.</p> <p>Authentication needed</p>

```
POST /preferences
```

### Parameters - `request Payload`

| Name     | Type       | Description                           |
|----------|------------|---------------------------------------|
| excludeTerms | `Object[]` | <p>List of terms to exclude from recipes.</p> |
| diet | `Object[]` | <p>List of dietary preferences.</p> |

### Examples
Example usage:

```json
https://recipeify.com/api/users/preferences
```

### Success response

#### Success response - `Success 200`

| Name     | Type       | Description                           |
|----------|------------|---------------------------------------|
| excludeTerms | `Object[]` | <p>List of terms to exclude from recipes.</p> |
| diet | `Object[]` | <p>List of dietary preferences.</p> |

### Success response example

#### Success response example - `Success-Response: Upon success, the previous information about the user is sent back: `

```json
HTTP/1.1 200 OK
{"excludeTerms":[],"diet":["healthy"],"recipes":[],"_id":"auth0|***************","__v":0}
```

### Error response

#### Error response - `Error 4xx`

| Name     | Type       | Description                           |
|----------|------------|---------------------------------------|
| HTTP/1.1 |  | <p>400 Bad Request</p> |


## <a name='GetRecipes'></a> Get Recipes
[Back to top](#top)

<p>Get users saved recipes.</p> <p>Authentication needed</p>

```
GET /get_recipes
```

### Examples
Example usage:

```json
https://recipeify.com/api/users/get_recipes
```

### Success response

#### Success response - `Success 200`

| Name     | Type       | Description                           |
|----------|------------|---------------------------------------|
| items | `Object[]` | <p>List of saved recipes.</p> |

### Success response example

#### Success response example - `Success-Response: `

```json
HTTP/1.1 200 OK
{items: [{id: "budgetbytes-13214", title: "Broccoli Fettuccine Alfredo",…}]}
```

## <a name='GetRecipesIds'></a> Get Recipes Ids
[Back to top](#top)

<p>Get users saved recipes.</p> <p>Authentication needed</p>

```
GET /get_recipes_ids
```

### Examples
Example usage:

```json
https://recipeify.com/api/users/get_recipes_ids
```

### Success response

#### Success response - `Success 200`

| Name     | Type       | Description                           |
|----------|------------|---------------------------------------|
| recipes | `Object[]` | <p>List of saved recipes.</p> |

### Success response example

#### Success response example - `Success-Response: `

```json
HTTP/1.1 200 OK
{"recipes":{"recipes":["budgetbytes-13214","epicurious-564e203865f5621c7a182195","epicurious-54a4233e6529d92b2c009929"],"_id":"auth0|**************"}}
```


## <a name='AddRecipes'></a> Add Recipes
[Back to top](#top)

<p>Add recipes to users saved recipes.</p> <p>Authentication needed</p>

```
POST /add_recipes
```

### Parameters - `request Payload`

| Name     | Type       | Description                           |
|----------|------------|---------------------------------------|
| recipes | `Object[]` | <p>List of recipes to add.</p> <p>{recipes: [&quot;bbcgoodfood-6571451&quot;]}</p> |

### Examples
Example usage:

```json
https://recipeify.com/api/users/add_recipes
```

### Success response example

#### Success response example - `Success-Response: `

```json
HTTP/1.1 200 OK
```

### Error response

#### Error response - `Error 4xx`

| Name     | Type       | Description                           |
|----------|------------|---------------------------------------|
| HTTP/1.1 |  | <p>400 Bad Request</p> |


## <a name='RemoveRecipes'></a> Remove Recipes
[Back to top](#top)

<p>Remove recipes from users saved recipes.</p> <p>Authentication needed</p>

```
POST /remove_recipes
```

### Parameters - `request Payload`

| Name     | Type       | Description                           |
|----------|------------|---------------------------------------|
| recipes | `Object[]` | <p>List of recipes to remove.</p> <p>{recipes: [&quot;bbcgoodfood-6571451&quot;]}</p> |

### Examples
Example usage:

```json
https://recipeify.com/api/users/remove_recipes
```

### Success response example

#### Success response example - `Success-Response: `

```json
HTTP/1.1 200 OK
```

### Error response

#### Error response - `Error 4xx`

| Name     | Type       | Description                           |
|----------|------------|---------------------------------------|
| HTTP/1.1 |  | <p>400 Bad Request</p> |

## <a name='RecipesViewed'></a> Recipes Viewed
[Back to top](#top)

<p>Add recipes to recently viewed list.</p> <p>Authentication needed</p>

```
POST /recipes_viewed
```

### Parameters - `request Payload`

| Name     | Type       | Description                           |
|----------|------------|---------------------------------------|
| recipes | `Object[]` | <p>List of recipes to add.</p> <p>{recipes: [&quot;bbcgoodfood-6571451&quot;]}</p> |

### Examples
Example usage:

```json
https://recipeify.com/api/users/recipes_viewed
```

### Success response example

#### Success response example - `Success-Response: `

```json
HTTP/1.1 200 OK
```

### Error response

#### Error response - `Error 4xx`

| Name     | Type       | Description                           |
|----------|------------|---------------------------------------|
| HTTP/1.1 |  | <p>400 Bad Request</p> |

## <a name='RecentlyViewed'></a> Recently Viewed
[Back to top](#top)

<p>Add recipes to recently viewed list.</p> <p>Authentication needed</p>

```
POST /recently_viewed
```

### Parameters - `request Payload`

| Name     | Type       | Description                           |
|----------|------------|---------------------------------------|
| count | `Int` | <p>number of recipes.</p> |

### Examples
Example usage:

```json
https://recipeify.com/api/users/recently_viewed
```

### Success response example

#### Success response example - `Success-Response: `

```json
HTTP/1.1 200 OK
{recipes: ["bbcgoodfood-6571451"]}
```
