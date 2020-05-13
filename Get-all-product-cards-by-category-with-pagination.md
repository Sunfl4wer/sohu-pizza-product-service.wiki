# API
`/pizza/productcards?category={category}&size={size}&page={page}`
* Method: GET
# Response
* The pagination response body consists of:
```javascript
{
    "code": HTTP status code,
    "data": the return payload,
    "meta": {
        "pagination": {
            "size": ,
            "currentPage": ,
            "offset": ,
            "previousOffset": ,
            "nextOffset": ,
            "pageCount": ,
            "totalCount": 
        },
        "sortedBy":
    },
    "links": hateoas links that reference to related relations of the request
}
````
* The exception response body consists of:
```javascript
{
    "errors": {
        "timestamp": time stamp,
        "status": HTTP status,
        "code": HTTP status code,
        "message": The error message provided by the service,
        "reason": The reason for error provided by the service,
        "where": The part of the request that caused the error,
        "when": Provide instructions to make the faulty part valid
    }
}
````
# Contract
* Category must be a valid value in the predefined categories
    1. PIZZA
    2. SIDE_DISH
    3. DRINK
    4. DESSERT
* _size_ must be > 0, an integer value, if provided 0, _size_ will be set to the default value of 5
* _page_ must be > 0, an integer value, if provided 0, _page_ will be set to the default value of 1
## Success response
* Return HTTP 200 (OK)
* Set the Content-Type, request in the header
* JSON body
    * Code: 200
    * Data with type List<ProductCard>
    * Meta with info about pagination and sorting
    * Links with relations for the current page: "First Page", "Previous Page", "Current  Page", "Next Page", "Last Page"
### Example
* Request
`/pizza/productcards?category=PIZZA&size=2&page=1`
    * Method: GET
* Response
````javascript
{
    "code": 200,
    "data": [
        {
            "id": "5eb532edc9cb6804f57f902d",
            "name": "Fruits de Mer",
            "imageURL": "/images/Pizza/fruits_de_mer.jpg",
            "description": "Enjoy the fresh oceanic taste of shrimp and octopus dressed with pesto sauce on a pizza. Dear all seafood lovers, this pizza is made for you!",
            "pricing": {
                "size": [
                    "SMALL",
                    "MEDIUM"
                ],
                "price": [
                    199000,
                    299000
                ],
                "selected": 1
            },
            "additionalOption": {
                "option": [
                    "NONE",
                    "EXTRA_CHEESE",
                    "DOUBLE_CHEESE"
                ],
                "price": [
                    0,
                    30000,
                    40000
                ],
                "selected": 0
            },
            "category": "PIZZA"
        },
        {
            "id": "5eb532edc9cb6804f57f902e",
            "name": "Classic Margherita",
            "imageURL": "/images/Pizza/classic_margherita.jpg",
            "description": "An Italian classic combination of tomato, mozzarella cheese and fresh basil.",
            "pricing": {
                "size": [
                    "SMALL",
                    "MEDIUM",
                    "LARGE"
                ],
                "price": [
                    69000,
                    119000,
                    199000
                ],
                "selected": 1
            },
            "additionalOption": {
                "option": [
                    "NONE"
                ],
                "price": [
                    0
                ],
                "selected": 0
            },
            "category": "PIZZA"
        }
    ],
    "meta": {
        "pagination": {
            "size": 2,
            "currentPage": 1,
            "offset": 0,
            "previousOffset": null,
            "nextOffset": 2,
            "pageCount": 12,
            "totalCount": 23
        },
        "sortedBy": null
    },
    "links": [
        {
            "href": "http://sohu-pizza-product-service.herokuapp.com/pizza/productcards?size=2&page=1",
            "relation": "First page",
            "method": "GET"
        },
            {
            "href": null,
            "relation": "Previous page",
            "method": "GET"
        },
        {
            "href": "http://sohu-pizza-product-service.herokuapp.com/pizza/productcards?size=2&page=1",
            "relation": "Current page",
            "method": "GET"
        },
        {
            "href": "http://sohu-pizza-product-service.herokuapp.com/pizza/productcards?size=2&page=2",
            "relation": "Next page",
            "method": "GET"
        },
        {
            "href": "http://sohu-pizza-product-service.herokuapp.com/pizza/productcards?size=2&page=12",
            "relation": "Last page",
            "method": "GET"
        }
    ]
}
````
## Exception response
1. Out of bound page index
* Return HTTP 200 (OK)
* Set the Content-Type, request in the header
* JSON body
    * Code: 200
    * Data with type List<ProductCard>
    * Meta with info about pagination and sorting
    * Links with relations for the current page: "First Page", "Previous Page", "Current  Page", "Next Page", "Last Page"
### Example
* Request
`/pizza/productcards?category=PIZZA&size=2&page=30`
    * Method: GET
* Response
````javascript
{
    "code": 200,
    "data": [],
    "meta": {
        "pagination": {
            "size": 2,
            "currentPage": null,
            "offset": 58,
            "previousOffset": 56,
            "nextOffset": null,
            "pageCount": 12,
            "totalCount": 23
        },
        "sortedBy": null
    },
    "links": {
        "links": [
            {
                "href": "http://sohu-pizza-product-service.herokuapp.com/pizza/productcards?size=2&page=1",
                "relation": "First page",
                "method": "GET"
            },
            {
                "href": null,
                "relation": "Next page",
                "method": "GET"
            },
            {
                "href": "http://sohu-pizza-product-service.herokuapp.com/pizza/productcards?size=2&page=30",
                "relation": "Current page",
                "method": "GET"
            },
            {
                "href": null,
                "relation": "Next page",
                "method": "GET"
            },
            {
                "href": "http://sohu-pizza-product-service.herokuapp.com/pizza/productcards?size=2&page=12",
                "relation": "Last page",
                "method": "GET"
            }
        ]
    }
}
````
2. Bad input parameter values
* Return HTTP 400 (BAD_REQUEST)
* Set the Content-Type, request in the header
* Return response body with type application/json
* First class fields: “errors”
### Example
* Request
`/pizza/productcards?category=MEAT&size=df&page=1`
    * Method: GET
* Response
````javascript
{
    "errors": {
        "timestamp": "2020-05-10T16:44:37.548",
        "status": "BAD_REQUEST",
        "code": 400,
        "message": "Bad request format",
        "reason": "Bad input params.",
        "where": {
            "category": "MEAT",
            "size": "df",
            "page": "30"
        },
        "when": {
            "category": "Must be one of the valid category [PIZZA, SIDE_DISH, DRINK, DESSERT]",
            "size": [
                "Must be integer",
                "Must consist only of numeric character [0,1,2,3,4,5,6,7,8,9]",
                "Must be > 0 and < 100"
            ],
            "page": [
                "Must be integer",
                "Must consist only of numeric character [0,1,2,3,4,5,6,7,8,9]",
                "Must be > 0"
            ]
        }
    }
}
````