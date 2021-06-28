```
{
  entities: {
    users: {
      5: {
        id: 5,
        first_name: "James", 
        email: "james123@gmail.com"
      },
      6: {
        id: 6,
        first_name: "John", 
        email: "john321@gmail.com"
      },
      7: {
        id: 7, 
        first_name: "Susan",
        email: "susan@yahoo.com"
      }
    },
    products:{
      56:{
        id: 56
        product_name: "rubigs cube",
        product_description: "Very fast solving 3X3 cube",
        seller_id: 101,
        category_id: 5,
        price: 12
      },
      48:{
        id: 48
        product_name: "bikey shoes",
        product_description: "Best running shoes",
        seller_id: 107,
        category_id: 4,
        price: 45
      },
      65:{
        id: 65
        product_name: "jamsung phone",
        product_description: "The fastest 6G phone",
        seller_id: 147,
        category_id: 7,
        price: 1000
      }
    },
    shopping_cart: {
      1: {
        id: 1,
        product_id: 48,
        user_id: 6
        quantity: 1
      },
      2: {
        id: 1,
        product_id: 56,
        user_id: 6
        quantity: 1
      }
    },
    reviews: {
      1:{
        id: 1, 
        product_id: 147,
        rating: 9/10,
        comment: "Amazing and super fast phone with a great battery life",
        user_id: 5
      },
      2:{
        id: 2, 
        product_id: 107,
        rating: 2/10,
        comment: "Soles split apart in 2 weeks. Not a good product",
        user_id: 7
      }
    },
    category: {
      4: {
        id: 4,
        product_id: 48
        category_name: "sports"
      },
      4: {
        id: 4,
        product_id: 56
        category_name: "sports"
      }
    },
    errors:{
      login: ["Incorrect email or password. Please try again."],
      shopping_cart: ["There is no item in the cart!"]
    },
    session: {currentUserId: 5}
  }
}
```

