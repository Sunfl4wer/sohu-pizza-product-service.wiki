# Data representation of product for response
There are two response format for product, one for PIZZA category and another for the other categories.
1. PIZZA category
````javascript
{
    "id": "5eb532edc9cb6804f57f902d",
    "name": "Fruits de Mer",
    "imageURL": "/images/Pizza/fruits_de_mer.jpg",
    "description": "Enjoy the fresh oceanic taste of shrimp and octopus dressed with pesto sauce on a pizza. Dear all seafood lovers, this pizza is made for you!",
    "ingredients": "Shrimp, octopus, pesto sauce, mozzarella, white flour, dried yeast, kosher salt, black pepper, water, extra virgin olive oil and fresh basil leaves.",
    "servingSize": "Small: 3 people     Medium: 4 people",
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
}
````
2. Other categories
````javascript
{
    "id": "5eb532edc9cb6804f57f9041",
    "name": "Caramel Apple Pie",
    "imageURL": "/images/Dessert/caramel_apple_pie.jpg",
    "description": "Freshly garden picked apple diced and caramelized brown sugar make the best apple pie.",
    "ingredients": "Apple, brown sugar caramel, cream cheese, vanilla extract, ground cinnamon, egg, granulated sugar, butter, kosher salt.",
    "pricing": 60000,
    "category": "DESSERT"
}
````