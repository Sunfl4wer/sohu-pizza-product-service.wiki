# API
`/pizza/products/{id}`
* Method: GET
# Contract
## Success response
* Return HTTP 200 (OK)
* Set the Content-Type, request in the header
* JSON body
    * Code: 200
    * Data with type Product
    * Links with "self" relation
### Example
````javascript
{
    "code": 200,
    "data": {
        "id": "5eb532edc9cb6804f57f9041",
        "name": "Caramel Apple Pie",
        "imageURL": "/images/Dessert/caramel_apple_pie.jpg",
        "description": "Freshly garden picked apple diced and caramelized brown sugar make the best apple pie.",
        "ingredients": "Apple, brown sugar caramel, cream cheese, vanilla extract, ground cinnamon, egg, granulated sugar, butter, kosher salt.",
        "pricing": 60000,
        "category": "DESSERT"
    },
    "links": [
        {
            "href": "http://sohu-pizza-product-service.herokuapp.com/pizza/products/5eb532edc9cb6804f57f9041",
            "relation": "Self",
            "method": "GET"
        }
    ]
}
````
## Exception response
1. Wrong Id format
* Return HTTP 400 (BAD_REQUEST)
* Set the Content-Type, request in the header
* Return error response body
````javascript
{
    "errors": {
        "timestamp": "2020-05-10T16:53:08.551",
        "status": "BAD_REQUEST",
        "code": 400,
        "message": "Bad request format",
        "reason": "Bad path variable.",
        "where": {
            "id": "5eb532edc9cb6804f57f9"
        },
        "when": {
            "id": "Must be a valid ObjectId hexademical String"
        }
    }
}
````