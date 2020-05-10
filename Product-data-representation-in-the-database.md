# Product data representation in the database
There are 4 categories: PIZZA, SIDE_DISH, DRINK, DESSERT. The product with the category of PIZZA will have all the fields of a product while the products belong to other categories won't have _servingSize_.
1. PIZZA category
````javascript
{
    "name": "Fruits de Mer",
    "imageURL" : "/images/Pizza/fruits_de_mer.jpg",
    "description": "Enjoy the fresh oceanic taste of shrimp and octopus dressed with pesto sauce on a pizza. Dear all seafood lovers, this pizza is made for you!",
    "ingredients" : "Shrimp, octopus, pesto sauce, mozzarella, white flour, dried yeast, kosher salt, black pepper, water, extra virgin olive oil and fresh basil leaves.",
    "servingSize" : "Small: 3 people     Medium: 4 people",
    "pricing": 
    {
		"size" : ["SMALL","MEDIUM"],
		"price" : [199000,299000],
		"selected" : 1
    },
    "additionalOption": 
    {
    	"option" : ["NONE","EXTRA_CHEESE","DOUBLE_CHEESE"],
    	"price" : [0,30000,40000],
    	"selected" : 0
	},
    "category": "PIZZA"
}
````
2. Non-PIZZA category
````javascript
{
    "name": "Fries",
    "imageURL" : "/images/SideDish/fries.jpg",
    "description": "Crispy out side while remain soft inside. Salted fries goes best with everything.",
    "ingredients" : "Potato, kosher salt.",
    "pricing": 
    {
		"size" : ["ONE_SIZE"],
		"price" : [40000],
		"selected" : 1
    },
    "additionalOption": 
    {
    	"option" : ["NONE"],
    	"price" : [0],
    	"selected" : 0
	},
    "category": "SIDE_DISH"
}
````